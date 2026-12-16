# Supervision data budget: worst-case formulas

The six formulas of sheet 3 of the budget workbook (`supervision-data-budget.xlsx`), written as math with each cell reference replaced by its parameter name from sheet 1 (rates) or sheet 2 (sizes). Every result is in MB/s (1 MB = 10⁶ B). Each parameter is followed by its unit in brackets. Constants: 60 seconds per minute, 3,600 seconds per hour, 86,400 seconds per day.

## 1. Resource provider → Supervisor: data collection (retrieval only)

$$
\begin{aligned}
\text{Rate}\,{\scriptstyle[\text{MB/s}]} = \dfrac{1}{10^6} \Big[\; & \dfrac{\text{User services}\,{\scriptstyle[\text{services}]} \times \text{Polls per user service per minute}\,{\scriptstyle[\text{polls/min}]}}{60} \times \text{Parameters per poll}\,{\scriptstyle[\text{values}]} \times \text{JSON per scalar value}\,{\scriptstyle[\text{B}]} \\
+\; & \dfrac{\text{User services}\,{\scriptstyle[\text{services}]}}{\text{Spectrum cadence}\,{\scriptstyle[\text{s}]}} \times \text{JSON per spectrum trace}\,{\scriptstyle[\text{B}]} \\
+\; & \left( \dfrac{\text{User services}\,{\scriptstyle[\text{services}]} \times \text{Polls per user service per minute}\,{\scriptstyle[\text{polls/min}]}}{60} + \dfrac{\text{User services}\,{\scriptstyle[\text{services}]}}{\text{Spectrum cadence}\,{\scriptstyle[\text{s}]}} \right) \times \text{HTTP headers per response}\,{\scriptstyle[\text{B}]} \;\Big]
\end{aligned}
$$

Result: **3.308 MB/s**

## 2. Supervisor → TimescaleDB: writes

$$
\begin{aligned}
\text{Rate}\,{\scriptstyle[\text{MB/s}]} = \dfrac{1}{10^6} \Big[\; & \dfrac{\text{User services}\,{\scriptstyle[\text{services}]} \times \text{Polls per user service per minute}\,{\scriptstyle[\text{polls/min}]}}{60} \times \text{Write per scalar row}\,{\scriptstyle[\text{B}]} \\
+\; & \dfrac{\text{User services}\,{\scriptstyle[\text{services}]}}{\text{Spectrum cadence}\,{\scriptstyle[\text{s}]}} \times \text{Write per spectrum trace}\,{\scriptstyle[\text{B}]} \;\Big]
\end{aligned}
$$

Result: **0.841 MB/s**

## 3. Supervisor → operational PostgreSQL: writes

$$
\text{Rate}\,{\scriptstyle[\text{MB/s}]} = \dfrac{\text{Operational database writes}\,{\scriptstyle[\text{writes/s}]} \times \text{Operational database write}\,{\scriptstyle[\text{B}]}}{10^6}
$$

Result: **0.037 MB/s**

## 4. Dashboard display: Supervisor → browsers

$$
\begin{aligned}
\text{Rate}\,{\scriptstyle[\text{MB/s}]} = \dfrac{1}{10^6} \Big[\; & \dfrac{\text{Chart loads}\,{\scriptstyle[\text{loads/min}]}}{60} \times \text{Chart load, as JSON}\,{\scriptstyle[\text{B}]} \\
+\; & \dfrac{\text{Open charts}\,{\scriptstyle[\text{charts}]}}{\text{Chart refresh interval}\,{\scriptstyle[\text{s}]}} \times \text{Chart refresh, as JSON}\,{\scriptstyle[\text{B}]} \;\Big]
\end{aligned}
$$

Result: **0.409 MB/s**

## 5. Data archival: TimescaleDB → AWS S3 (daily Parquet export)

$$
\begin{aligned}
\text{Rate}\,{\scriptstyle[\text{MB/s}]} = {} & \dfrac{1}{10^6} \times \dfrac{86400}{\text{Archive export window}\,{\scriptstyle[\text{h}]} \times 3600} \times \Big[ \\
& \qquad \dfrac{\text{User services}\,{\scriptstyle[\text{services}]} \times \text{Polls per user service per minute}\,{\scriptstyle[\text{polls/min}]}}{60} \times \text{Parameters per poll}\,{\scriptstyle[\text{values}]} \times \text{Archive per scalar value (Parquet)}\,{\scriptstyle[\text{B}]} \\
& \qquad + \dfrac{\text{User services}\,{\scriptstyle[\text{services}]}}{\text{Spectrum cadence}\,{\scriptstyle[\text{s}]}} \times \text{Stored per spectrum trace, compressed}\,{\scriptstyle[\text{B}]} \;\Big]
\end{aligned}
$$

Result: **5.546 MB/s**

## 6. Database backup: TimescaleDB → AWS S3 (weekly full backup + continuous WAL archiving)

$$
\begin{aligned}
\text{Rate}\,{\scriptstyle[\text{MB/s}]} = \dfrac{1}{10^6} \Big[\; & \dfrac{\text{Hot retention}\,{\scriptstyle[\text{days}]} \times 86400 \times \text{Hot data overhead}\,{\scriptstyle[\times]}}{\text{Full backup window}\,{\scriptstyle[\text{h}]} \times 3600} \times \Big( \\
& \qquad \dfrac{\text{User services}\,{\scriptstyle[\text{services}]} \times \text{Polls per user service per minute}\,{\scriptstyle[\text{polls/min}]}}{60} \times \text{Parameters per poll}\,{\scriptstyle[\text{values}]} \times \text{Stored per scalar value, compressed}\,{\scriptstyle[\text{B}]} \\
& \qquad + \dfrac{\text{User services}\,{\scriptstyle[\text{services}]}}{\text{Spectrum cadence}\,{\scriptstyle[\text{s}]}} \times \text{Stored per spectrum trace, compressed}\,{\scriptstyle[\text{B}]} \Big) \\
+\; & \dfrac{\text{User services}\,{\scriptstyle[\text{services}]} \times \text{Polls per user service per minute}\,{\scriptstyle[\text{polls/min}]}}{60} \times \text{WAL to S3 per scalar row}\,{\scriptstyle[\text{B}]} \\
+\; & \dfrac{\text{User services}\,{\scriptstyle[\text{services}]}}{\text{Spectrum cadence}\,{\scriptstyle[\text{s}]}} \times \text{WAL to S3 per spectrum trace}\,{\scriptstyle[\text{B}]} \;\Big]
\end{aligned}
$$

Result: **56.839 MB/s**

## Parameter values

| Rate parameter (sheet 1) | Value | Size parameter (sheet 2) | Value |
|---|---|---|---|
| User services | 25,000 | JSON per scalar value | 60 B |
| Polls per user service per minute | 7.2 | JSON per spectrum trace | 3,300 B |
| Parameters per poll | 10 | HTTP headers per response | 400 B |
| Spectrum cadence | 300 s | Write per scalar row | 189 B |
| Operational database writes | 37 /s | Write per spectrum trace | 3,282 B |
| Chart loads | 30 /min | Operational database write | 1,000 B |
| Open charts | 500 | Chart load, as JSON | 617,760 B |
| Chart refresh interval | 20 s | Chart refresh, as JSON | 4,000 B |
| Hot retention | 30 days | Stored per scalar value, compressed | 6 B |
| Full backup window | 4 h | Stored per spectrum trace, compressed | 1,333 B |
| Archive export window | 1 h | Hot data overhead | 1.075 |
| | | Archive per scalar value (Parquet) | 4 B |
| | | WAL to S3 per scalar row | 138 B |
| | | WAL to S3 per spectrum trace | 1,208 B |
