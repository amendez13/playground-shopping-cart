# Supervision Data Flows

Status: proposed design detail for [ADR 0007](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/decisions/0007-self-managed-supervision-time-series-storage.md), companion to [Supervision Storage Redesign](supervision-storage-redesign.md). Figures are worst-case estimates from the [data budget page](supervision-data-budget.html); SQL, metric names, and configuration are illustrative and must be verified against the selected product versions.

This document describes how the four supervision data flows work end to end:

1. **Scalar parameters:** collected values, from the resource provider (RP) to TimescaleDB, aggregates, and the archive.
2. **Spectrum:** 400-point power traces, along the same path.
3. **Alerting KPIs:** the small set of key performance indicators (KPIs) that reaches Prometheus and Alertmanager.
4. **Disaster recovery:** backups and write-ahead log (WAL) archiving of both databases to AWS S3.

![Supervision data path and budget](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/diagrams/drawio/supervision-data-path-budget.png)

## 1. Common context

### 1.1 Deployment

- Everything runs on-premises at two sites, except AWS S3.
- The Supervisor runs as several pods on its own Kubernetes compute nodes.
- The operational PostgreSQL and TimescaleDB run on separate machines in the same site as the Supervisor, each with a streaming replica in the same site for high availability. Every flow between them is a short LAN hop (about 0.1–0.5 ms).
- AWS S3 holds the archive and the disaster-recovery copies, reached over the WAN link to AWS. A bucket in a separate AWS account holds the disaster-recovery copies.

### 1.2 What each user service provides

| Data | Contents | Collected |
|---|---|---|
| 10 numeric parameters | SNR, C/N₀, center frequency, EIRP, carrier bandwidth, link availability, latency, jitter, bit error rate, Eᵦ/N₀ (64-bit doubles) | by profile: every 10 s, 60 s, or 300 s |
| 5 boolean statuses | interference or jamming, SLA statuses 1–4 | by profile |
| Spectrum trace | resolution bandwidth, start frequency, end frequency, 400 power samples (dBm) | every 300 s |

The budget uses the planning maximum of 10 parameters in each of the three profiles. Which parameter belongs to which profile is open.

### 1.3 Where the configuration comes from

When a user service starts, the Service System sends `UserServiceRegistered` over AMQP. The Supervisor stores, in the operational PostgreSQL, the user service id, the RP, the endpoint, the connection profile name, and the parameter list with units and collection intervals, versioned by `revision`. Every flow below reads this registration; none of it comes from the RP.

### 1.4 Worst-case figures

| Flow | Rate | Kept compressed per day | Hot (30 days) | Archive per year |
|---|---|---|---|---|
| Scalar parameters | 3,000 polls/s, 30,000 values/s | ~5–16 GB | ~0.16–0.47 TB | ~1.9–3.8 TB |
| Spectrum | 83 traces/s | ~8–10 GB | ~0.23–0.29 TB | ~2.8–3.5 TB |
| Aggregates | ~190 rows/s (refresh) | ~0.5–0.9 GB | ~14–27 GB | — |
| Alerting KPIs | ≤ 125,000 series, ~2,100 samples/s | in Prometheus, 2–7 days | — | — |
| Disaster recovery | ~1.3–2.2 MB/s to AWS S3 | ~40–45 GB of WAL | — | — |

## 2. Flow 1: scalar parameters

### 2.1 Steps

```text
scheduler ──► collection worker ──► RP (HTTPS) ──► processing ──► ingest writer ──► TimescaleDB
                                                                                    │
                     compression (after 12 h) ◄──────────────────────────────────────┤
                     continuous aggregates (5 min, 1 h) ◄────────────────────────────┤
                     archive exporter (daily, Parquet) ──► AWS S3 ◄──────────────────┘
```

**1. Schedule.** The scheduler, inside each Supervisor pod, works on the user services that pod owns. For each profile tick it creates one batched run per RP in the operational PostgreSQL work queue, covering all that RP's user services due at that tick. Collection workers claim runs with leases. One row per poll would cost about 9,000 queue writes per second; batching per RP brings that down to about 37 per second with 100 RPs (3 writes per run × 100 RPs × 0.123 ticks per second). Per-user-service freshness must not be written here on every poll, which would add about 3,000 writes per second: it comes from the latest sample in TimescaleDB, or is updated once per batched run.

**2. Poll.** For each user service in the run, a worker sends one HTTPS request to the registered endpoint for all the parameters of that profile, using the RP's connection profile for credentials. The budget assumes exactly one request per poll.

- Requests are idempotent reads, so a timeout or connection error is retried a bounded number of times with backoff.
- Each RP has its own rate limit, connection pool, and circuit breaker, so one slow RP cannot exhaust workers for the others.
- A poll that still fails records the failure and leaves the values missing; the next tick polls again. There is no backfill unless the RP API offers history.

**3. Process.** For each response the Supervisor:

- checks that each value is a finite number and in range (availability 0–100, bit error rate 0–1, frequencies, bandwidth, latency, and jitter not negative);
- maps each parameter to its slot (`v01`–`v10`, `b01`–`b05`) through the catalogue revision;
- sets one quality bit per slot. A missing or invalid value is stored as `NULL` with its bit cleared, never as `0` or `false`;
- keeps the RP's observation time as `collected_at`; it never substitutes the time the response arrived.

**4. Write.** The ingest writer buffers rows and writes a batch every one to two seconds, or sooner when it reaches a size limit, with binary `COPY`. To stay idempotent, it copies into a temporary staging table and inserts from there, skipping rows whose key already exists:

```sql
-- Illustrative. One transaction per batch.
COPY supervision_sample_stage FROM STDIN (FORMAT binary);
INSERT INTO supervision_sample SELECT * FROM supervision_sample_stage
  ON CONFLICT (user_service_id, profile_seconds, collected_at) DO NOTHING;
```

Only after the batch commits does the worker mark its run complete in the operational PostgreSQL. The two databases are separate instances, so no transaction covers both; if the Supervisor fails in between, the run is repeated and the repeated rows are skipped.

**5. Compress.** Data lives in 6-hour chunks. A compression policy converts each chunk to columnar form 12 hours after it closes, segmented by user service and profile and ordered by time. Each slot column then compresses on its own, about 2–6 bytes per value. Compression is lossless: every raw value stays available for the whole hot retention (section 2.2 explains what changes and what it costs).

**6. Aggregate.** Two continuous aggregates hold the minimum, maximum, and average of each slot:

- 5 minutes, for the 10 s and 60 s profiles;
- 1 hour, for all profiles.

A refresh policy updates them every few minutes for the recent window. Their retention can be longer than the raw data's.

**Real-time aggregation is on** (`timescaledb.materialized_only = false`) for both aggregates, so dashboards over 7 or 30 days include the latest minutes. A query reads the stored buckets and computes the tail since the last refresh from the raw table on the fly. The tail is at most the refresh interval plus its lag, a few minutes of recent, uncompressed data for one user service, so the extra cost is small. Recent TimescaleDB versions create aggregates with real-time aggregation off by default, so it must be set explicitly (verify against the selected version).

```sql
-- Illustrative.
CREATE MATERIALIZED VIEW sample_5min
WITH (timescaledb.continuous, timescaledb.materialized_only = false) AS
SELECT time_bucket('5 minutes', collected_at) AS bucket, user_service_id, profile_seconds,
       min(v01) AS v01_min, avg(v01) AS v01_avg, max(v01) AS v01_max  -- … v02–v10
FROM supervision_sample
WHERE profile_seconds IN (10, 60)
GROUP BY bucket, user_service_id, profile_seconds;

SELECT add_continuous_aggregate_policy('sample_5min',
       start_offset => INTERVAL '1 day', end_offset => INTERVAL '5 minutes',
       schedule_interval => INTERVAL '5 minutes');
```

Late values and corrections are tracked as invalidated ranges and recomputed by the next refresh that covers them.

**7. Read.** The Supervision Data API chooses the source from the **time span** the chart covers, not from the age of the data, so a chart stays near 1,000–2,000 points per series:

| Chart time span | Raw 10 s points per parameter | Source returned |
|---|---|---|
| up to 6 h | up to 2,160 | raw `supervision_sample` values |
| up to 7 days | up to 60,480 | 5-minute aggregate (min, average, max): ~2,016 points |
| up to hot retention (30 days) | up to 259,200 | 1-hour aggregate: ~720 points |

Raw values are available for the whole hot retention: zooming into any 6-hour window, even one from 25 days ago, returns the raw 10-second values from compressed chunks. The aggregates exist only because a screen cannot usefully draw tens of thousands of points per line; min and max keep spikes visible. Data older than the hot retention exists only in the Parquet archive and is not served to charts.

**8. Archive.** Once a day, the archive exporter (a Kubernetes CronJob) exports the previous day to Parquet in AWS S3, partitioned by date and profile. It checks row counts and checksums and records a manifest in the operational PostgreSQL. A chunk is dropped from TimescaleDB after hot retention (30 days proposed) only if its export is verified. Exporting the day after it ends, rather than just before deletion, means the archive is never more than a day behind.

### 2.2 Compression: what changes and what it costs

**No loss of detail.** TimescaleDB compression is lossless. After 12 hours a chunk is rewritten into columnar form: for each user service and profile, the values of each slot over a period are packed together in batches of up to 1,000 rows and encoded compactly. Every 10-second value is kept exactly.

```text
0–12 h old     row format, fast to write           every 10 s value
12 h–30 days   compressed columns, ~10–30× smaller every 10 s value, unchanged
> 30 days      Parquet in AWS S3                   every 10 s value, not served to charts
```

**Reading compressed data.** Queries do not change: the API sends the same SQL whatever the data's age, and TimescaleDB decompresses only the batches it needs. Batches are grouped by user service and profile, so a chart for US-1001 decompresses only US-1001's data.

**The trade-off.** Compression costs little for chart reads and a lot for changes and some query shapes:

| Operation on data older than 12 h | Uncompressed | Compressed | Relevance here |
|---|---|---|---|
| Chart read: one user service, a time range | fast | about the same, often faster: less I/O, a little more CPU to decompress | the main read; fine |
| Single-row lookup: one value at one instant | very fast (index) | slower: the whole batch of up to 1,000 rows is decompressed | rare |
| Query across many user services ("every service where latency > 100 ms yesterday", all services of one RP) | index-assisted | much slower: many segments are decompressed, and value columns have no normal index | reporting and analysis: use aggregates or a summary table instead |
| Late insert (value arriving after 12 h) | fast | slower: the batch is decompressed, changed, and recompressed | depends on RP behaviour |
| Update or delete (corrections, revisions, removals) | fast | slowest, for the same reason | measurement revisions must be rare or applied in batches off-peak |
| Duplicate check on the unique key | index lookup | needs decompression | only late retries |
| Schema change | unrestricted | restricted: adding columns works; changing or dropping them is limited | design the slots up front |
| Compression job | — | CPU and I/O every 6 hours to rewrite each closed chunk (~10–15 GB in), with brief locking | provision and schedule it |

**Why 12 hours.** The boundary keeps the expensive cases on uncompressed data: live charts refreshing every 15–30 s and "latest value" reads touch only recent chunks, and retries, late values, and corrections almost always happen within hours. After 12 hours the data is effectively read-only and read one user service at a time, which is what compression suits. If late data turns out to be common, the boundary can move to 24 or 48 hours, at a cost of about 26–30 GB of extra uncompressed disk per additional 12 hours.

### 2.3 Data model

One wide row per poll: the 10 values of a profile arrive together and are stored together.

```sql
-- Illustrative only: TimescaleDB 2.x syntax; verify against the selected version.
CREATE TABLE supervision_sample (
    collected_at        timestamptz NOT NULL,
    user_service_id     integer     NOT NULL,
    profile_seconds     smallint    NOT NULL,          -- 10, 60 or 300
    catalogue_revision  integer     NOT NULL,          -- maps slots to parameter ids
    quality             integer     NOT NULL,          -- one validity bit per slot
    v01 double precision, v02 double precision, v03 double precision, v04 double precision,
    v05 double precision, v06 double precision, v07 double precision, v08 double precision,
    v09 double precision, v10 double precision,
    b01 boolean, b02 boolean, b03 boolean, b04 boolean, b05 boolean,
    UNIQUE (user_service_id, profile_seconds, collected_at)
);
SELECT create_hypertable('supervision_sample', by_range('collected_at', INTERVAL '6 hours'));
ALTER TABLE supervision_sample SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'user_service_id, profile_seconds',
    timescaledb.compress_orderby   = 'collected_at DESC');
SELECT add_compression_policy('supervision_sample', INTERVAL '12 hours');
```

A narrow layout (one row per value) would need 30,000 rows per second and about 210 GB per day before compression, against about 3,000 rows per second and 40–47 GB per day for wide rows.

### 2.4 Budget

| Stage | Worst case |
|---|---|
| Polls to RPs | 3,000 requests/s (2,500 at 10 s, 417 at 60 s, 83 at 300 s) |
| Inbound JSON | ~1.8 MB/s (60 B per value) |
| Rows written | 3,000/s, ~0.45–0.54 MB/s, ~39–47 GB/day |
| Compressed | ~5–16 GB/day |
| Aggregates | ~4.5 GB/day written, ~0.5–0.9 GB/day compressed |
| Archive (Parquet) | ~5–10 GB/day |

### 2.5 Open points

- Which parameters belong to which profile, and the names of the four SLA statuses.
- Late-data tolerance, and how often RPs send corrections or revisions for values older than 12 hours (both are slow on compressed data).
- Retention of the aggregates.

## 3. Flow 2: spectrum

### 3.1 Steps

**1. Schedule and poll.** Every 300 s, each user service's spectrum is collected through the same scheduler, workers, rate limits, and circuit breakers as the scalar parameters. The budget counts it as a separate request (83 per second); if the RP returns spectrum together with the 300 s profile, that request disappears.

**2. Process.** The Supervisor checks that:

- the trace has 400 samples, all finite;
- the start frequency is below the end frequency, and the resolution bandwidth is positive;
- the observation time comes from the RP.

How the 400 samples map to frequencies (bin centers or edges) must be confirmed with the RPs; the design assumes evenly spaced samples from start to end.

**3. Write.** One row per trace, through the same buffered, idempotent `COPY` path and the same write order as the scalar values.

```sql
-- Illustrative only.
CREATE TABLE spectrum_trace (
    collected_at             timestamptz      NOT NULL,
    user_service_id          integer          NOT NULL,
    resolution_bandwidth_hz  double precision NOT NULL,
    start_frequency_hz       double precision NOT NULL,
    end_frequency_hz         double precision NOT NULL,
    power_dbm                real[]           NOT NULL,   -- 400 samples
    UNIQUE (user_service_id, collected_at)
);
SELECT create_hypertable('spectrum_trace', by_range('collected_at', INTERVAL '1 day'));
-- compression segmented by user_service_id, after 12 hours; same retention as samples
```

Power is stored as 32-bit floats, which keep about seven significant digits. Storing hundredths of a dBm as 16-bit integers would halve the size if 0.01 dB resolution is enough.

**4. Compress, retain, archive.** As for the scalar values: compressed after 12 hours, kept for the hot retention, exported daily to Parquet (a list of floats per trace) in AWS S3, dropped only after a verified export. Spectrum is mostly noise, so it compresses only about 1.2–1.5×.

**5. Read.** A spectrum view reads the latest trace for a user service. A waterfall over 6 hours reads 72 traces, about 115 KB. Spectrum has no continuous aggregate.

### 3.2 Budget

| Stage | Worst case |
|---|---|
| Traces | 83/s, 7.2 million/day |
| Inbound JSON | ~0.28 MB/s |
| Rows written | ~1.7 KB each, ~12 GB/day |
| Compressed | ~8–10 GB/day |
| Archive (Parquet) | ~8–10 GB/day |

### 3.3 Open points

- Whether a trace belongs to each user service (assumed) or to a carrier shared by several, which would reduce the volume.
- Frequency of each sample (centers or edges), and whether 16-bit storage is acceptable.

## 4. Flow 3: alerting KPIs

Prometheus is not a history store in this design. It receives a bounded set of KPIs only so that Alertmanager can alert on them.

### 4.1 Steps

**1. Calculate.** After processing, each Supervisor pod updates, in memory, at most five KPIs per user service it owns, for example:

- the four SLA statuses and the interference or jamming status, from the latest values;
- data freshness: seconds since the last valid value;
- threshold state for user-defined thresholds (UC-14): 0 normal, 1 warning, 2 critical. The Supervisor evaluates the thresholds itself.

**2. Expose.** Each pod serves its own user services on a private `GET /metrics/kpi` endpoint, separate from the technical `/metrics`. It is reachable only by Prometheus (NetworkPolicy) and never routed publicly.

```text
# Illustrative names.
supervision_sla_ok{user_service_id="US-1001",rp_id="RP-A",sla="1"} 1
supervision_interference_detected{user_service_id="US-1001",rp_id="RP-A"} 0
supervision_data_age_seconds{user_service_id="US-1001",rp_id="RP-A",profile="10s"} 12
supervision_threshold_state{user_service_id="US-1001",rp_id="RP-A",threshold="snr-low"} 0
```

Labels are limited to the user service, the RP, and a small fixed set (`sla`, `profile`, `threshold`). Pod and instance labels are dropped in the alert rules, so that an alert continues when ownership of a user service moves to another pod.

**3. Scrape.** Prometheus discovers the Supervisor pods and scrapes `/metrics/kpi` every 60 s, with gzip. Without compression a full scrape across all pods is about 15 MB. Prometheus keeps the series for 2–7 days, for alert evaluation only. When a user service ends, its series disappear, Prometheus marks them stale, and their alerts resolve.

**4. Evaluate.** A few generic, version-controlled rules (`PrometheusRule`) cover every user service, because the thresholds are already evaluated inside the Supervisor:

```yaml
# Illustrative.
groups:
  - name: supervision
    rules:
      - alert: SupervisionSlaBreached
        expr: max by (user_service_id, rp_id, sla) (supervision_sla_ok) == 0
        for: 5m
        labels: { severity: critical }
      - alert: SupervisionThresholdCritical
        expr: max by (user_service_id, rp_id, threshold) (supervision_threshold_state) >= 2
        for: 5m
        labels: { severity: critical }
      - alert: SupervisionDataStale
        expr: max by (user_service_id, rp_id, profile) (supervision_data_age_seconds) > 900
        for: 5m
        labels: { severity: warning }
```

Missing or stale data raises a data-availability alert; it is never treated as a healthy or zero value.

**5. Route.** Alertmanager groups alerts by RP and severity, so an RP outage produces one notification instead of thousands, and an RP-level alert can inhibit the per-user-service alerts it explains. Routing, receivers, silences, and on-call escalation are platform configuration.

### 4.2 Budget

| Item | Worst case |
|---|---|
| Series | ≤ 125,000 (25,000 user services × 5 KPIs) |
| Samples | ~2,100/s at a 60 s scrape |
| Scrape size | ~15 MB uncompressed, ~1.5 MB with gzip |
| Prometheus retention | 2–7 days |

For comparison, the rejected design put every value in Prometheus: 750,000 series and 30,000 samples per second, with days of history.

### 4.3 Open points

- The final KPI list and names.
- Alert thresholds for freshness, and how user-defined thresholds (UC-14) are stored and versioned.
- Receivers and routing.

## 5. Flow 4: disaster recovery

The archive keeps old data; disaster recovery restores the databases. They are separate: the Parquet archive is not a backup, and backups do not replace the archive.

### 5.1 What is protected

| Database | Size (worst case) | Protection |
|---|---|---|
| TimescaleDB | ~0.43–0.81 TB hot | streaming replica in the site; pgBackRest to AWS S3 |
| Operational PostgreSQL | small (registrations, catalogue, queue, outbox) | streaming replica in the site; pgBackRest to AWS S3 |

The two databases use separate pgBackRest configurations (stanzas) in the same disaster-recovery bucket.

### 5.2 Steps

**1. Continuous WAL archiving.** Each primary archives every completed WAL segment to AWS S3 with pgBackRest, asynchronously and compressed. `archive_timeout = 60s` forces a segment at least every minute, so a lost site loses at most about a minute of data.

**2. Backups.**

| Backup | When | Volume | Rate to AWS |
|---|---|---|---|
| Full | weekly, 4-hour window | ~0.43–0.81 TB | ~30–56 MB/s (240–450 Mbit/s) |
| Incremental | daily, 1-hour window | ~13–26 GB (changes since the previous backup) | ~4–7 MB/s |
| WAL | continuous | ~40–45 GB/day | ~0.45–0.5 MB/s |

Retention: two full backups and 14 days of WAL (proposed), which allows point-in-time recovery to any moment in the last two weeks.

**3. Protect the copies.** The bucket is in a separate AWS account, with versioning and object lock, so a compromised or mistaken deletion on site cannot remove the backups. pgBackRest encrypts the repository; S3 server-side encryption is enabled. Credentials come from a Kubernetes Secret.

**4. Restore.** Three scenarios:

| Scenario | Recovery | Data loss | Time |
|---|---|---|---|
| Primary database fails | promote the in-site replica | none to seconds | minutes |
| Corruption or a wrong change | point-in-time restore from AWS S3 to a new instance | to the chosen moment | ~1–2 h for 0.8 TB at 1 Gbit/s, plus WAL replay |
| Site lost | restore from AWS S3 at the second site | ≤ about 1 minute | as above, plus provisioning at the second site |

Restoring from AWS S3 incurs AWS data-transfer-out charges, and its speed is set by the WAN link.

**5. Test.** A scheduled restore drill (for example monthly) restores the latest backup to a scratch instance, replays WAL to a recent point, and checks row counts against the operational records. An untested backup does not count as protection.

### 5.3 Budget

| Item | Worst case |
|---|---|
| WAL generated by TimescaleDB | ~1.1–1.3 MB/s, ~98–111 GB/day |
| WAL stored in AWS S3 (compressed) | ~39–45 GB/day, ~0.55–0.62 TB for 14 days |
| Full backups (two kept) | ~0.85–1.6 TB |
| Average to AWS S3 | ~1.3–2.2 MB/s |
| Peak to AWS S3 | ~30–56 MB/s during the weekly full |

### 5.4 Open points

- Recovery point and recovery time objectives.
- WAN bandwidth to AWS: below about 500 Mbit/s, or shared, the weekly full needs a longer window, or fewer full backups and more incrementals.
- AWS region and account, and the role of the second site (Supervisor instances, standby database, or restore target only).
- The PostgreSQL operator or tooling used to run the replicas and failover on Kubernetes or on the database machines.

## 6. How the flows fit together

| | Scalar | Spectrum | Alerting KPIs | Disaster recovery |
|---|---|---|---|---|
| Source | RP polls | RP polls | processed values | database WAL and files |
| Store | TimescaleDB | TimescaleDB | Prometheus (days) | AWS S3 |
| Long-term copy | Parquet in AWS S3 | Parquet in AWS S3 | none | backups and WAL in AWS S3 |
| Read by | Supervision Data API | Supervision Data API | Alertmanager | restore only |
| Link | site LAN, archive over WAN | site LAN, archive over WAN | site LAN | WAN to AWS |
