# snowflake_airflow_orchestration_template
repo for orchestration template

# Architecture
yfinance API
     │
     ▼
┌─────────────────────────────────────────────────────┐
│  Apache Airflow (Docker)                            │
│                                                     │
│  DAG 1: stock_daily_ingestion (6 PM ET Mon–Fri)     │
│    check_connection → bootstrap → get_watermarks    │
│    → fetch_new_data → validate → load → update_wm   │
│             │                                       │
│             └──triggers──▶                         │
│  DAG 2: stock_dbt_transformations                   │
│    staging → intermediate → marts → dbt test        │
│             │                                       │
│             └──triggers──▶                         │
│  DAG 3: stock_data_quality                          │
│    row_count_check → null_check → anomaly_check     │
│    → slack_alert                                    │
└─────────────────────────────────────────────────────┘
     │
     ▼
Snowflake STOCK_ANALYTICS
  RAW     → STOCK_PRICES_RAW, INGESTION_WATERMARK
  STAGING → stg_stock_prices
  INTERMEDIATE → int_daily_returns
  MARTS   → fct_stock_performance

# Project Folder Structure
.
├── dags/
│   ├── dag_01_stock_ingestion.py      ← Week 1 (complete)
│   ├── dag_02_dbt_transformations.py  ← Week 2 stub
│   └── dag_03_data_quality.py         ← Week 3 stub
├── scripts/
│   ├── snowflake_init.sql             ← Run once in Snowflake
│   └── setup_connections.sh           ← Register Airflow connections
├── tests/
│   └── test_dag_01_ingestion.py
├── dbt/                               ← Symlink or copy from Project 1
├── docker-compose.yml
├── .env.example
├── Makefile
└── README.md