# Real-Time Cryptocurrency Market Telemetry & Pipeline Health Analytics

An end-to-end data engineering and analytics pipeline that ingests live cryptocurrency market data from the Binance public REST API into PostgreSQL 17, transforms raw payloads into a fact constellation (galaxy schema), validates data integrity through automated SQL data quality assertions, and feeds a multi-page Power BI reporting dashboard orchestrated via Apache Airflow in Docker.

---

## Tech Stack & Tools

- **Programming Language:** Python 3.12 (`requests`, `psycopg2-binary`)
- **Database & Warehousing:** PostgreSQL 17 (`staging` database, `main` fact constellation / galaxy schema)
- **Containerization & Orchestration:** Docker (WSL2) and Apache Airflow (`binance_ingest_dag` at `*/2 * * * *`, `binance_transform_dq_reports_dag` at `*/10 * * * *`), plus `pipeline_runner.py`
- **Database Administration:** DBeaver
- **Business Intelligence & Visualization:** Power BI Desktop (DAX measures, star/galaxy relationships, and multi-page reporting)
- **Version Control:** Git and GitHub

---

## How Data Is Fetched & Processed

The pipeline combines scheduled ingestion and transformation DAGs in Apache Airflow with sequential SQL/Python execution:

### 1. API Ingestion (`binance_ingest.py` / `binance_ingest_dag`)
- Runs on a `*/2 * * * *` schedule in Airflow, connecting to the Binance Spot REST API across 10 USDT trading pairs: `BTCUSDT`, `ETHUSDT`, `BNBUSDT`, `SOLUSDT`, `XRPUSDT`, `ADAUSDT`, `DOGEUSDT`, `AVAXUSDT`, `DOTUSDT`, and `LINKUSDT`.
- Pulls four market data feeds per symbol on each cycle:
  - **24-Hour Ticker Statistics:** Rolling 24-hour price change, high, low, and volume metrics.
  - **1-Minute Klines (Candlesticks):** Up to 1,000 closed 1-minute OHLCV candles per run.
  - **Aggregate Trades:** Executed trade records (capped at 10 pages per run to stay within API rate limits and resume smoothly on the next cycle).
  - **Book Ticker Quotes:** Real-time best bid and best ask prices and quantities.
- Assigns a unique UUID to every ingestion batch, writes structured logs to `logs/binance_ingest.log`, and commits each symbol transactionally to PostgreSQL staging tables.

### 2. Fact Constellation Transformation (`sql/transform.sql`)
- Cleans, deduplicates, and loads raw staging records into a **fact constellation (galaxy schema)** inside the `main` schema of PostgreSQL 17, where multiple fact tables share conformed dimensions such as `dim_symbol`:
  - `dim_symbol` (conformed dimension of tracked trading pairs)
  - `fact_candle_1m` (1-minute historical and live OHLCV candles)
  - `fact_trade` (granular aggregate trade executions)
  - `fact_quote` (best bid/ask spread snapshots)
  - `fact_ticker_snapshot` (24-hour rolling market summaries)

### 3. Automated Data Quality Checks (`sql/dq_checks.sql`)
- Runs five SQL assertions after transformation and logs/halts on failing conditions:
  1. Row count verification across all dimension and fact tables.
  2. Null and primary key integrity checks.
  3. Price and volume sanity checks.
  4. Duplicate record detection.
  5. Candle freshness check comparing the latest `open_time` in `main.fact_candle_1m` against current UTC time (`<= 15` minutes threshold).

### 4. Reporting Layer & Power BI Refresh (`sql/refresh_reports.sql` / `binance_transform_dq_reports_dag`)
- Scheduled every 10 minutes (`*/10 * * * *`) in Airflow to transform staging data, run DQ assertions, log alerts to `main.pipeline_alerts`, and refresh analytical reporting tables (`rpt_q01`–`rpt_q10`).
- Power BI Desktop (`crypto_pipeline_dashboard.pbix`) connects to PostgreSQL 17 (`main` schema) across five report pages: **Market Overview**, **Momentum and Volatility**, **Order Flow and Liquidity**, **Pipeline Health**, and **Symbol Detail**, with cross-filter direction on `main rpt_q08` set to **Single** to prevent cyclic reference errors.

---

## Project Structure

```text
binance-realtime-data-pipeline/
├── dags/
│   ├── binance_ingest_dag.py
│   └── binance_transform_dq_reports_dag.py
├── sql/
│   ├── transform.sql
│   ├── dq_checks.sql
│   └── refresh_reports.sql
├── screenshot/
├── binance_ingest.py
├── db.py
├── pipeline_runner.py
├── docker-compose.yml
├── crypto_pipeline_dashboard.pbix
├── .gitignore
└── README.md