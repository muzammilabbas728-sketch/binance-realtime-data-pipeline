# Real-Time Cryptocurrency Market Telemetry & Pipeline Health Analytics

An end-to-end data engineering and analytics pipeline that ingests live cryptocurrency market data from the Binance public REST API into PostgreSQL 17, transforms raw payloads into a fact constellation (galaxy schema), validates data integrity through automated SQL data quality assertions, and feeds a multi-page Power BI reporting dashboard.

---

## Tech Stack & Tools

- **Programming Language:** Python 3.12 (`requests`, `psycopg2-binary`)
- **Database & Warehousing:** PostgreSQL 17 (`staging` database, `main` fact constellation / galaxy schema)
- **Database Administration:** DBeaver
- **Business Intelligence & Visualization:** Power BI Desktop (DAX measures and multi-page reporting)
- **Orchestration (Local Runner):** Custom Python pipeline orchestrator (`pipeline_runner.py`)
- **Version Control:** Git and GitHub

*(Note: Containerization with Docker and scheduled orchestration with Apache Airflow are planned as the next phase of this repository.)*

---

## How Data Is Fetched & Processed

The pipeline runs as a four-stage sequential workflow controlled by `pipeline_runner.py`:

### 1. API Ingestion (`binance_ingest.py`)
- Connects to the Binance Spot REST API across 10 USDT trading pairs: `BTCUSDT`, `ETHUSDT`, `BNBUSDT`, `SOLUSDT`, `XRPUSDT`, `ADAUSDT`, `DOGEUSDT`, `AVAXUSDT`, `DOTUSDT`, and `LINKUSDT`.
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
- Runs five SQL assertions after transformation and halts the pipeline immediately if any check returns failing rows:
  1. Row count verification across all dimension and fact tables.
  2. Null and primary key integrity checks.
  3. Price and volume sanity checks.
  4. Duplicate record detection.
  5. Candle freshness check comparing the latest `open_time` in `main.fact_candle_1m` against current UTC time (`<= 15` minutes threshold).

### 4. Reporting Layer & Power BI Refresh (`sql/refresh_reports.sql`)
- Refreshes analytical reporting views and summary tables once all five data quality checks pass.
- Power BI Desktop connects directly to PostgreSQL 17 to update five report pages: **Market Overview**, **Momentum and Volatility**, **Order Flow and Liquidity**, **Pipeline Health**, and **Symbol Detail**.

---

## Project Structure

```text
binance-realtime-data-pipeline/
├── binance_ingest.py          # Binance REST API ingestion script
├── db.py                      # PostgreSQL connection configuration
├── pipeline_runner.py         # End-to-end sequential pipeline runner
├── sql/
│   ├── transform.sql          # Staging-to-galaxy-schema SQL transformations
│   ├── dq_checks.sql          # Automated SQL data quality assertions
│   └── refresh_reports.sql    # Reporting view and summary refreshes
├── screenshot/                # Power BI dashboard page exports
├── .gitignore                 # Excludes local dumps, logs, cache, and .pbix binaries
└── README.md                  # Project documentation