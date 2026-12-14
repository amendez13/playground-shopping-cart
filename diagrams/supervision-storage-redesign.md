# Supervision Storage Redesign: Self-Managed Time-Series Storage

Status: proposed on 2026-12-10 in [ADR 0007](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/decisions/0007-self-managed-supervision-time-series-storage.md). When accepted, it supersedes [ADR 0006](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/decisions/0006-supervision-history-in-prometheus-and-thanos.md) and amends [ADR 0004](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/decisions/0004-expose-business-metrics-through-prometheus.md). Figures are worst-case estimates to confirm with a load test.

## 1. Why the design changes

ADR 0006 made Prometheus and Thanos the store for supervision history: the Supervisor exposed every collected value on `/metrics/business`, and Prometheus scraped it. That does not hold at the planned scale. Up to 25,000 user services, each with up to 30 parameters collected as often as every 10 seconds, plus spectrum data, is a business data store, not platform telemetry, and the platform's Prometheus will not take it.

The Supervisor therefore stores supervision history itself, in a time-series database with an S3 archive and disaster recovery. Prometheus keeps one role: a small, bounded set of business key performance indicators (KPIs) is still exported to it, only so that Alertmanager can alert on them.

Step-by-step detail of each flow: [Supervision Data Flows](supervision-data-flows.md).

## 2. Decisions

1. **History store.** Supervision history, both scalar parameters and spectrum traces, lives in TimescaleDB, a PostgreSQL extension for time-series data, in its own database owned by the Supervisor.
2. **Spectrum.** Each spectrum trace (resolution bandwidth, start and end frequency, 400 power values in dBm, every 300 s) is one row in TimescaleDB. At this size it does not need separate object storage.
3. **Hot and cold tiers.** TimescaleDB keeps recent data for charts (hot retention, 30 days proposed), compressed after 12 hours, with continuous aggregates for long chart ranges. Older data is exported daily to S3 as Parquet (archive) before it is dropped.
4. **Disaster recovery.** Physical backups and continuous write-ahead log (WAL) archiving to a separate S3 bucket with pgBackRest. The Parquet archive is not a backup.
5. **Alerting only in Prometheus.** The Supervisor exposes at most about five KPIs per user service on a private `/metrics/kpi` endpoint. Prometheus scrapes them for alert rules evaluated into Alertmanager; it keeps them only for days and is never a history source.
6. **Reads.** The Supervision Data API reads charts from TimescaleDB (raw values or aggregates by range). Thanos Query is no longer used, and `/metrics/business` is removed.
7. **Deployment.** Everything runs on-premises at two sites, except S3. The Supervisor runs on its own Kubernetes compute nodes; the operational PostgreSQL and TimescaleDB run on separate machines in the same site as the Supervisor, so every flow between them is a short LAN hop (the budget still assumes one hop per flow). S3 is AWS S3: archive and disaster-recovery copies leave the site over the WAN link to AWS.

## 3. Architecture

![Supervision storage architecture](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/diagrams/drawio/supervision-storage-architecture.png)

Source: [supervision-storage-architecture.drawio](supervision-storage-architecture.drawio)

| Component | Responsibility |
|---|---|
| Registration consumer | Consumes user service started, updated, and ended events; upserts by revision in the operational PostgreSQL; acknowledges after commit. |
| Scheduler + collection workers | Run the 10 s, 60 s, and 300 s profiles; poll RPs in batched runs per RP and tick. |
| Processing | Validates, normalizes, and assigns quality to each value. |
| Ingest writer | Writes batched sample and spectrum rows to TimescaleDB with `COPY`. |
| KPI calculator + exporter | Computes the alerting KPIs, including threshold state, and exposes them on `/metrics/kpi`. |
| Supervision Data API | Serves the micro frontend: visibility from the Service System, catalogue and status from the operational PostgreSQL, series from TimescaleDB. |
| Operational PostgreSQL | User services, parameter catalogue, work queue, leases, outbox. Unchanged role. |
| TimescaleDB | Samples, spectrum traces, continuous aggregates, hot retention. |
| Archive exporter | Daily Kubernetes CronJob: compressed chunks to Parquet in S3, verified before the retention policy drops them. |
| AWS S3 | Archive bucket (Parquet) and disaster-recovery bucket (backups and WAL), reached over the WAN link to AWS. |
| Prometheus + Alertmanager | Scrape `/metrics/kpi`, evaluate version-controlled alert rules, route notifications. |

## 4. Supervision parameters

Each user service has the parameters below plus a spectrum trace. The list follows the TMF628 indicator profile used earlier in this project, with the status indicators confirmed as booleans and four SLA statuses instead of one. Which parameters belong to the 10 s, 60 s, and 300 s profiles is still open.

| Parameter | Meaning | Type | Unit |
|---|---|---|---|
| `signalToNoiseRatio` | Signal-to-noise ratio (SNR) | double | dB |
| `carrierToNoiseDensity` | Carrier-to-noise density ratio (C/N₀) | double | dB-Hz |
| `centerFrequency` | Carrier center frequency | double | Hz |
| `carrierEirp` | Carrier effective isotropic radiated power (EIRP) | double | dBW |
| `carrierBandwidth` | Occupied carrier bandwidth | double | Hz |
| `linkAvailability` | Link availability over the observation period | double | % (0–100) |
| `latency` | Link latency | double | ms |
| `jitter` | Link latency variation | double | ms |
| `bitErrorRate` | Bit error rate (BER) | double | dimensionless (0–1) |
| `energyPerBitToNoisePowerSpectralDensity` | Eᵦ/N₀ | double | dB |
| `interferenceJammingStatus` | Interference or jamming detected | boolean | — |
| SLA status 1–4 (names to be confirmed) | Service-level agreement (SLA) assessments | boolean | — |
| Spectrum trace | Resolution bandwidth, start and end frequency (double, Hz), 400 power samples | double + float array | Hz, dBm |

Numeric values are 64-bit doubles: the bit error rate can be as small as about 10⁻¹² and needs the range. The budget below uses the planning maximum of 10 parameters per profile (30 per user service); the confirmed list has 15 scalar parameters, 5 of them booleans that cost almost nothing once compressed.

## 5. Data path and budget

![Supervision data path and budget](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/diagrams/drawio/supervision-data-path-budget.png)

Source: [supervision-data-path-budget.drawio](supervision-data-path-budget.drawio)

### 5.1 Load (worst case)

25,000 user services, each with all 3 collection profiles full at 10 parameters.

| Profile | Polls/s | Values/s |
|---|---|---|
| 10 s | 2,500 | 25,000 |
| 60 s | 417 | 4,167 |
| 300 s | 83 | 833 |
| **Total** | **3,000** | **30,000** |

That is 2.59 billion values and 259 million polls per day. Inbound JSON is about 2 MB/s (15 Mbit/s), assuming about 60 bytes per value. The 3,000 polls/s assume one HTTP request per poll, returning all the parameters of that profile.

Spectrum adds 25,000 traces every 300 s: about 83 traces/s and 7.2 million traces per day, about 0.3 MB/s of JSON, and up to 83 more requests per second if it is fetched separately.

### 5.2 Scalar storage

| Item | Estimate |
|---|---|
| Rows written | ~3,000/s (wide rows, one per poll) |
| Before compression (table + index) | ~150–180 B/row → ~40–47 GB/day |
| After compression | ~2–6 B/value → ~5–15 GB/day |
| Hot data, 30 days | ~0.15–0.45 TB, plus ~10–25 GB uncompressed (last 12 h) |
| Continuous aggregates (5 min, 1 h) | ~0.5–1 GB/day compressed |
| Archive (Parquet) | ~2–4 B/value → ~5–10 GB/day → ~2–4 TB/year |

A narrow layout (one row per value) would mean 30,000 rows/s and ~210 GB/day before compression for the same compressed size, so the wide layout is preferred.

### 5.3 Spectrum storage

Each trace has a resolution bandwidth, a start frequency, an end frequency, and 400 power samples in dBm, collected every 300 s. The budget assumes one trace per user service (worst case); if a trace belongs to a carrier shared by several user services, the volume falls accordingly.

| Item | Estimate |
|---|---|
| Trace size | 400 × 4 B (32-bit float) = 1.6 KB of power values, plus ~70 B of time, ids, and frequencies |
| Rows written | ~83/s (7.2 million/day) |
| Raw | ~11.5 GB/day |
| Before compression (table + index) | ~1.7 KB/row → ~12 GB/day |
| After compression | noise compresses only ~1.2–1.5× → ~8–10 GB/day |
| Hot data, 30 days | ~0.25–0.3 TB |
| Archive (Parquet) | ~8–10 GB/day → ~3–3.6 TB/year |

A 32-bit float keeps about seven significant digits, more than any dBm measurement needs. Storing centi-dBm as 16-bit integers would halve the size (~4–5 GB/day compressed) if 0.01 dB resolution is acceptable.

### 5.4 Totals (worst case)

| | Scalar | Spectrum | Continuous aggregates | Total |
|---|---|---|---|---|
| Written per day, before compression | ~39–47 GB | ~12 GB | ~4.5 GB | **~56–64 GB** |
| Kept per day, compressed | ~5–16 GB | ~8–10 GB | ~0.5–0.9 GB | **~13–26 GB** |
| Hot, 30 days | ~0.16–0.47 TB | ~0.23–0.29 TB | ~14–27 GB | **~0.43–0.81 TB**, including ~26–30 GB not yet compressed |
| Archive per year | ~1.9–3.8 TB | ~2.8–3.5 TB | — | **~4.7–7.3 TB** |

The [data budget page](supervision-data-budget.html) computes these figures from editable assumptions and shows each formula.

### 5.5 Alerting KPIs

| Item | Estimate |
|---|---|
| KPIs per user service | ≤ 5 |
| Series on `/metrics/kpi` | ≤ 125,000 |
| Scrape interval | 60 s → ~2,100 samples/s |
| Prometheus retention | 2–7 days (alerting only) |

This is about a fifth of the series and a fourteenth of the samples per second of the rejected design, and it carries no history obligation.

### 5.6 Network traffic between components (worst case: one hop per flow)

| Path | Link | Average | Peak or burst |
|---|---|---|---|
| Resource providers → Supervisor | provider network | ~2.1 MB/s JSON | plus HTTP headers |
| Supervisor → TimescaleDB (binary `COPY`) | site LAN | ~0.85 MB/s | batched every few seconds |
| Supervisor ↔ operational PostgreSQL | site LAN | ~10–50 KB/s | small |
| TimescaleDB → streaming replica | site LAN | ~1.1–1.3 MB/s | follows the write rate |
| TimescaleDB → Supervisor (chart reads) | site LAN | ~0.2 MB/s at 30 chart loads/min | ~0.3 MB per chart load |
| Supervisor → browsers | site LAN / users | ~0.4 MB/s | |
| Prometheus → Supervisor (KPI scrape) | site LAN | ~0.25 MB/s | ~15 MB per scrape uncompressed (gzip ~10× smaller) |
| TimescaleDB → AWS S3 (archive) | WAN to AWS | ~0.15–0.23 MB/s | ~3.6–5.6 MB/s during the daily export |
| TimescaleDB → AWS S3 (disaster recovery) | WAN to AWS | ~1.3–2.2 MB/s | ~30–56 MB/s (240–450 Mbit/s) during the weekly full backup |

Within the site, bandwidth and latency are not constraints: a LAN round trip is about 0.1–0.5 ms, and batched `COPY`, batched work-queue runs, and pooled connections are there for database load rather than the network. The WAN link to AWS is the one path to size: it must carry the weekly full backup within its window, and it bounds restore time. The [data budget page](supervision-data-budget.html) shows the formulas.

### 5.7 Worst-case data rates (budget workbook)

The [budget workbook](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/supervision-data-budget.xlsx) computes one worst-case data rate per flow from 25 parameters. Sheet 1 holds the rates, sheet 2 the sizes, and sheet 3 the results. Several parameters fold lower-level assumptions into one value; their derivation is given below and in the workbook's notes.

![Six worst-case data flows with the workbook parameters](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/diagrams/drawio/supervision-six-data-flows.png)

*Source: [supervision-six-data-flows.drawio](supervision-six-data-flows.drawio).* Each yellow box is one flow's formula with the workbook values filled in; the three tables at the bottom repeat the workbook's sheets.

**Rate parameters (sheet 1)**

| Parameter | Value | Derivation |
|---|---|---|
| User services | 25,000 | worst case |
| Polls per user service per minute | 7.2 | 10 s, 60 s, and 300 s profiles: 6 + 1 + 0.2 (0.12 per second); one HTTP request per poll |
| Parameters per poll | 10 | planning maximum per profile |
| Spectrum cadence | 300 s | one trace per user service |
| Operational database writes | 37 /s | 3 writes per run (insert, claim, complete) × 100 RPs × (1/10 + 1/60 + 1/300 + 1/300) ticks per second |
| Chart loads | 30 /min | |
| Open charts | 500 | |
| Chart refresh interval | 20 s | requirement: 15–30 s |
| Hot retention | 30 days | proposed |
| Full backup window | 4 h | weekly full backup |
| Archive export window | 1 h | daily Parquet export |

**Size parameters (sheet 2)**

| Parameter | Value | Derivation |
|---|---|---|
| JSON per scalar value | 60 B | compact entry; a TMF628-style entry is ~200–300 B |
| JSON per spectrum trace | 3,300 B | 400 samples × ~7 B as text + 500 B envelope |
| HTTP headers per response | 400 B | midpoint of 300–500 B |
| Write per scalar row | 189 B | binary `COPY`: field count 2 + 20 length words × 4 + 107 B data |
| Write per spectrum trace | 3,282 B | binary `COPY`: 82 B overhead + 400 × (4 B length + 4 B float) |
| Operational database write | 1,000 B | work-queue row, index, protocol |
| Chart load, as JSON | 617,760 B | (2,160 points × 88 B + 72 traces × 1,650 B) × 2 for JSON |
| Chart refresh, as JSON | 4,000 B | new points since the last refresh × 2 for JSON |
| Stored per scalar value, compressed | 6 B | high end of 2–6 B |
| Stored per spectrum trace, compressed | 1,333 B | 1,600 B ÷ 1.2 |
| Hot data overhead | 1.075 × | continuous aggregates (~27 GB) + last 12 h uncompressed (~30 GB) on ~755 GB |
| Archive per scalar value (Parquet) | 4 B | high end of 2–4 B; spectrum archived at its compressed size |
| WAL to S3 per scalar row | 138 B | 180 B stored row (+ aggregate share) × 1.75 WAL factor ÷ 2.5 pgBackRest compression |
| WAL to S3 per spectrum trace | 1,208 B | 1,726 B stored row × 1.75 ÷ 2.5 |

**Shared quantities**

| Quantity | Formula | Value |
|---|---|---|
| Polls/s | User services × Polls per user service per minute ÷ 60 | 25,000 × 7.2 ÷ 60 = **3,000** |
| Values/s | Polls/s × Parameters per poll | 3,000 × 10 = **30,000** |
| Traces/s | User services ÷ Spectrum cadence | 25,000 ÷ 300 = **83.3** |

**Formulas** (bytes per second; ÷ 1,000,000 for MB/s)

1. **Resource provider → Supervisor: data collection**

   ```text
   Values/s × JSON per scalar value
   + Traces/s × JSON per spectrum trace
   + (Polls/s + Traces/s) × HTTP headers per response
   ```
   = 30,000 × 60 + 83.3 × 3,300 + 3,083.3 × 400 = 1,800,000 + 275,000 + 1,233,333 = **3.308 MB/s**

2. **Supervisor → TimescaleDB: writes**

   ```text
   Polls/s × Write per scalar row
   + Traces/s × Write per spectrum trace
   ```
   = 3,000 × 189 + 83.3 × 3,282 = 567,000 + 273,500 = **0.841 MB/s**

3. **Supervisor → operational PostgreSQL: writes**

   ```text
   Operational database writes × Operational database write
   ```
   = 37 × 1,000 = **0.037 MB/s**

4. **Dashboard display: Supervisor → browsers**

   ```text
   Chart loads per minute ÷ 60 × Chart load as JSON
   + Open charts ÷ Chart refresh interval × Chart refresh as JSON
   ```
   = 30 ÷ 60 × 617,760 + 500 ÷ 20 × 4,000 = 308,880 + 100,000 = **0.409 MB/s**

5. **Data archival: TimescaleDB → AWS S3**

   ```text
   One day of archive = 86,400 × (Values/s × Archive per scalar value
                                  + Traces/s × Stored per spectrum trace, compressed)
   Rate = One day of archive ÷ (Archive export window × 3,600)
   ```
   = 86,400 × (30,000 × 4 + 83.3 × 1,333) ÷ 3,600 = 19.97 GB ÷ 3,600 s = **5.546 MB/s**

6. **Database backup: TimescaleDB → AWS S3**

   ```text
   Hot database = Hot retention × 86,400 × (Values/s × Stored per scalar value, compressed
                                            + Traces/s × Stored per spectrum trace, compressed)
                  × Hot data overhead
   Rate = Hot database ÷ (Full backup window × 3,600)
          + Polls/s × WAL to S3 per scalar row
          + Traces/s × WAL to S3 per spectrum trace
   ```
   Hot database = 30 × 86,400 × (30,000 × 6 + 83.3 × 1,333) × 1.075 = **811 GB**; full backup 811 GB ÷ 14,400 s = 56.32 MB/s; WAL 3,000 × 138 + 83.3 × 1,208 = 0.515 MB/s; total **56.839 MB/s**.

| # | Flow | Worst-case data rate |
|---|---|---|
| 1 | Resource provider → Supervisor: data collection | 3.308 MB/s |
| 2 | Supervisor → TimescaleDB: writes | 0.841 MB/s |
| 3 | Supervisor → operational PostgreSQL: writes | 0.037 MB/s |
| 4 | Dashboard display: Supervisor → browsers | 0.409 MB/s |
| 5 | Data archival: TimescaleDB → AWS S3 | 5.546 MB/s |
| 6 | Database backup: TimescaleDB → AWS S3 | 56.839 MB/s |

If the archive export and the full backup run at the same time, the WAN link to AWS carries both: about 62.4 MB/s. The workbook has no cells for Polls/s, Values/s, and Traces/s: each formula writes them out in full (for example, Polls/s appears as `User services × Polls per user service per minute ÷ 60`), so the cell formulas are longer than above but compute the same values.

## 6. Data model (illustrative)

The wide layout stores one row per poll. Numeric slots `v01`–`v10` and boolean slots `b01`–`b05` map to parameter ids through the catalogue revision, so each slot compresses as its own column.

```sql
-- Illustrative only: TimescaleDB 2.x syntax; verify against the selected version.
CREATE TABLE supervision_sample (
    collected_at        timestamptz NOT NULL,
    user_service_id     integer     NOT NULL,  -- internal surrogate for "US-1001"
    profile_seconds     smallint    NOT NULL,  -- 10, 60 or 300
    catalogue_revision  integer     NOT NULL,  -- maps v01..v10 to parameter ids
    quality             integer     NOT NULL,  -- one validity bit per slot (15)
    v01 double precision, v02 double precision, v03 double precision, v04 double precision,
    v05 double precision, v06 double precision, v07 double precision, v08 double precision,
    v09 double precision, v10 double precision,
    b01 boolean, b02 boolean, b03 boolean, b04 boolean, b05 boolean,  -- jamming + 4 SLA statuses
    UNIQUE (user_service_id, profile_seconds, collected_at)
);

SELECT create_hypertable('supervision_sample', by_range('collected_at', INTERVAL '6 hours'));

ALTER TABLE supervision_sample SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'user_service_id, profile_seconds',
    timescaledb.compress_orderby   = 'collected_at DESC');

SELECT add_compression_policy('supervision_sample', INTERVAL '12 hours');
SELECT add_retention_policy('supervision_sample', INTERVAL '30 days');  -- after archive export

CREATE TABLE spectrum_trace (
    collected_at             timestamptz NOT NULL,
    user_service_id          integer     NOT NULL,
    resolution_bandwidth_hz  double precision NOT NULL,
    start_frequency_hz       double precision NOT NULL,
    end_frequency_hz         double precision NOT NULL,
    power_dbm                real[]      NOT NULL,  -- 400 samples, evenly spaced from start to end
    UNIQUE (user_service_id, collected_at)
);
SELECT create_hypertable('spectrum_trace', by_range('collected_at', INTERVAL '1 day'));
-- same compression (segment by user_service_id), compression policy and retention as above
```

- **Chunks of 6 hours** keep the active uncompressed chunk at roughly 10–12 GB, small enough to stay in memory.
- **The unique key** makes writes idempotent: a retried poll does not duplicate rows.
- **Boolean statuses.** Interference or jamming and the four SLA statuses are boolean columns; a missing value is `NULL` with its quality bit cleared, never `false`.
- **Spectrum** is a second hypertable, one row per trace (below).
- **Continuous aggregates** at 5 minutes and 1 hour hold min, max, and average per slot. A refresh policy updates them every few minutes. **Real-time aggregation is on** (`timescaledb.materialized_only = false`), so dashboards over long spans also include the minutes since the last refresh, computed from the raw table at query time; it must be set explicitly, because recent TimescaleDB versions default it to off.

### 6.1 Spectrum traces compared with supervision parameters

Both go through the same pipeline: collection, batched idempotent `COPY`, compression after 12 hours, hot retention, and the daily Parquet export. The data has a different shape, which changes how it is stored and read.

| | Supervision parameters | Spectrum traces |
|---|---|---|
| Table | `supervision_sample` | `spectrum_trace` |
| One row holds | one poll: up to 10 numeric values (`v01`–`v10`) and 5 booleans (`b01`–`b05`) for one profile | one trace: resolution bandwidth, start and end frequency, and an array of 400 power values |
| Meaning of the values | 15 different parameters, mapped to slots through the catalogue | 400 samples of the same quantity (dBm) along a frequency axis |
| Value type | 64-bit doubles and booleans | 32-bit floats in a `real[]` array, plus three doubles |
| Cadence | three profiles: 10 s, 60 s, 300 s | one: every 300 s |
| Rows per second | ~3,000 | ~83 |
| Row size before compression | ~150–180 B | ~1.7 KB |
| Data per day before compression | ~39–47 GB | ~12 GB |
| Compression | ~10–30×: each slot column is a slowly changing series | only ~1.2–1.5×: the array is compressed as a whole and is mostly noise |
| Compressed per day | ~5–16 GB | ~8–10 GB |
| Unique key | user service, profile, time | user service, time |
| Chunk size | 6 hours | 1 day (fewer, larger rows) |
| Quality | one bit per slot; a missing value is `NULL` | the whole trace is valid or rejected (400 finite samples, start below end) |
| Continuous aggregates | 5-minute and 1-hour min, average, max for long chart spans | none: averaging traces over time is not meaningful for display |
| Typical read | a line chart: a few parameters of one user service over a time span | the latest trace (a frequency plot), or a waterfall of consecutive traces (72 traces ≈ 115 KB for 6 hours) |
| Parquet archive | one column per slot | the frequencies plus a list of 400 floats per trace |

Parameters are many small rows that compression and aggregates make cheap. Spectrum is few large rows that barely compress, so despite 36 times fewer rows it takes about the same compressed volume per day as all the parameters together. Two options reduce it: storing power as 16-bit integers in hundredths of a dBm (about half the size, if 0.01 dB resolution is enough), and storing one trace per carrier shared by several user services rather than per user service, if that is how the RPs measure it.

## 7. Read path

The Supervision Data API picks the source from the **time span** the chart covers, not from the age of the data, so a chart stays near 1,000–2,000 points per series:

| Chart time span | Raw 10 s points per parameter | Source returned |
|---|---|---|
| up to 6 h | up to 2,160 | raw `supervision_sample` values |
| up to 7 days | up to 60,480 | 5-minute aggregate (min, average, max) |
| up to hot retention | up to 259,200 | 1-hour aggregate |
| older than hot retention | — | not served interactively (archive only, open question) |

Raw 10-second values remain available for the whole hot retention: zooming into any 6-hour window, even one from 25 days ago, returns them. The aggregates exist only because a screen cannot usefully draw tens of thousands of points per line; min and max keep spikes visible.

### 7.1 Compression: what changes and what it costs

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

Each query touches one user service, which matches the compression segment, so it reads few compressed batches. A spectrum view reads the latest trace, or for a waterfall over 6 hours, 72 traces (about 115 KB). Chart polling every 15–30 s is light: for example, 500 open charts produce about 25 small queries per second.

## 8. Alerting through Prometheus

- **What is exported.** A bounded KPI set per user service, for example the SLA and interference or jamming statuses, data freshness age, and threshold state. Labels are limited to user service, RP, and KPI.
- **Thresholds stay in the Supervisor.** User-defined thresholds (UC-14) are evaluated by the Supervisor, which exports the result as a threshold-state KPI (for example 0 = normal, 1 = warning, 2 = critical). Alert rules then stay few and generic ("state ≥ 1 for 5 minutes"), instead of one rule per user service and threshold.
- **Rules and routing.** Alert rules are version-controlled `PrometheusRule` resources. Alertmanager groups by RP and severity so that an RP outage produces one notification, not thousands. Routing to receivers is platform configuration.
- **Missing data.** A stale or missing KPI is a data-availability alert, never a healthy or zero value.

## 9. Archive and disaster recovery

| | Archive | Disaster recovery |
|---|---|---|
| Purpose | keep history beyond hot retention | restore the databases after loss |
| Mechanism | daily export of compressed chunks to Parquet; row counts and checksums verified before the retention policy drops the chunk | pgBackRest: weekly full, daily incremental, continuous WAL archive (`archive_timeout` 60 s) |
| Location | AWS S3 archive bucket, date and profile partitions, versioning and object lock, lifecycle to colder storage classes | AWS S3 bucket in a separate AWS account, versioning and object lock; off-site by nature, so it also covers the loss of the site |
| Proposed targets | retention to be decided | recovery point objective (RPO) ≈ 1 minute; recovery time objective (RTO) set by the WAN link: restoring 0.4–0.8 TB takes ~1–2 hours at 1 Gbit/s, plus WAL replay; AWS charges for data transferred out |

Timescale's built-in tiering to S3 is a Timescale Cloud feature; a self-hosted deployment needs the export job above. A streaming replica provides high availability; it is not a backup.

### 9.1 Parquet export

**What Parquet is.** Apache Parquet is an open file format for tabular data, designed for analytics:

- **Columnar.** Values are stored column by column rather than row by row: all `latency` values of a period together, then all `jitter` values. Similar values side by side compress very well.
- **Compressed and encoded per column.** For example delta encoding for timestamps, dictionary encoding for repeated ids and booleans, plus zstd or Snappy compression. This is how the archive reaches about 2–4 bytes per value.
- **Self-describing.** Each file carries its schema (column names and types), so it can be read years later without our database.
- **Built-in statistics.** Each block of rows records the minimum and maximum of every column, so a reader can skip blocks that cannot match a query, such as the wrong time range.
- **Widely readable.** DuckDB, Spark, Trino, AWS Athena, pandas, and Arrow read it directly from S3, with no restore.

**What the export does.** Once a day, a Kubernetes CronJob:

1. Reads the previous day's rows from TimescaleDB (`supervision_sample` and `spectrum_trace`).
2. Writes them as Parquet files to the archive bucket in AWS S3, partitioned by date and profile:
   ```text
   s3://<archive-bucket>/supervision_sample/date=2026-12-09/profile=10/part-0000.parquet
   s3://<archive-bucket>/supervision_sample/date=2026-12-09/profile=60/part-0000.parquet
   s3://<archive-bucket>/spectrum_trace/date=2026-12-09/part-0000.parquet
   ```
   The files keep the table's columns: time, user service, profile, catalogue revision, quality, `v01`–`v10`, and `b01`–`b05`; for spectrum, the frequencies and the 400 power values as a list.
3. Checks that the row counts match the database, and records the files and their checksums in a manifest in the operational PostgreSQL.
4. Only a verified day may later be dropped from TimescaleDB, after the hot retention.

Tools such as DuckDB can read from PostgreSQL and write Parquet to S3 in one command; a small program using pyarrow is the alternative. The choice is open.

**Why Parquet.**

| Option | Why not |
|---|---|
| Keep everything in TimescaleDB | The database grows by about 13–26 GB per day indefinitely. |
| CSV or JSON files | 5–10× larger, untyped, and slow to query. |
| Database dumps (`pg_dump`) | Must be restored into the same kind of database before anything can be read. |
| **Parquet** | Compact, typed, readable from S3 by many tools, independent of the TimescaleDB version. |

**Limitations.**

- Files are write-once: correcting archived data means rewriting that day's files.
- The archive is history, not a restorable database, so disaster recovery (pgBackRest) is still needed.
- Reading the archive interactively needs a query engine such as DuckDB or Athena; whether anyone needs that is an open question.

## 10. Collection changes

- **Batched runs.** The current design materializes every due run into the PostgreSQL work queue. At 3,000 runs/s that is about 9,000 queue writes per second (insert, claim, complete), on top of the sample writes. Runs must be batched, for example one run per RP and profile tick covering many user services, so queue writes drop to about 37 per second with 100 RPs. Per-user-service freshness (last collected time) must not be updated in the operational PostgreSQL on every poll, which would add about 3,000 writes per second; it comes from the latest sample in TimescaleDB, or is updated once per batched run.
- **RP load.** 3,000 requests/s across the RPs needs persistent connections and per-RP rate limits and bulkheads.
- **Write order.** TimescaleDB and the operational PostgreSQL are separate instances, so no transaction spans both. A run writes its samples first (idempotent by the unique key) and then marks the run complete in the operational PostgreSQL. A crash between the two repeats the run; the repeated samples are ignored.

## 11. Alternatives considered

| Option | Why not chosen |
|---|---|
| Prometheus + Thanos (ADR 0006) | The platform will not store 25,000 user services at this rate; Prometheus is not a business data store. |
| VictoriaMetrics or another metrics store | Handles the series count, but is the same category of tool, poor at spectrum, and outside the PostgreSQL skills and rules of this project. |
| ClickHouse | Best compression and native S3 tiering; a strong fallback if hot retention grows to months or spectrum becomes much larger, at the cost of operating a new database. |
| Plain PostgreSQL partitions | Possible, but without columnar compression the 30-day hot scalar set would be ~1.2–1.4 TB instead of ~0.15–0.45 TB, and aggregates would be hand-built. |
| **TimescaleDB** | Chosen: PostgreSQL-compatible, compression, retention and continuous aggregates built in, and a comfortable fit for ~3,000 rows/s. |

Compression and continuous aggregates are under the Timescale License (community edition). Confirm it fits the deployment before acceptance.

## 12. Consequences for existing documents

When ADR 0007 is accepted:

- ADR 0006 is superseded; ADR 0004 is amended to "alerting KPIs only".
- [AGENTS.md](https://github.com/amendez13/ms-tc-pg/blob/main/AGENTS.md), [Supervisor Persistence and PostgreSQL](https://github.com/amendez13/ms-tc-pg/blob/main/docs/architecture/supervisor-persistence.md), and the runtime and observability document change their Prometheus and Thanos history statements.
- In the [HTTP request catalogue](supervision-http-request-catalogue.md), H15 becomes the scrape of `/metrics/kpi` and H16 (Thanos `query_range`) is removed.
- In the [use cases](supervision-use-cases.md), UC-09 becomes "store and archive supervision history", and UC-15 uses the threshold-state KPI.
- The data access architecture, parameter graph sequence, and storyboards replace Prometheus + Thanos with TimescaleDB.

## 13. Open questions

1. Spectrum: does a trace belong to each user service or to a carrier shared by several? Is 32-bit float precision fine, or should power be stored as centi-dBm?
2. Hot retention for charts (30 days proposed) and archive retention.
3. RPO and RTO targets.
4. The names of the four SLA statuses, and which parameters belong to the 10 s, 60 s, and 300 s profiles.
5. Bandwidth of the WAN link to AWS (backup bursts and restore time), the AWS region and account, and whether the second site runs Supervisor instances or a standby.
6. The alerting KPI list.
7. Tolerance for late data: values older than 12 hours land in compressed chunks, which is slower.
8. Does anyone need to query the archive interactively (for example with DuckDB or Athena), or is it for restore and audit only?
9. Timescale License acceptance and the Kubernetes operator or images used to run TimescaleDB.
