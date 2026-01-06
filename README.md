## How to Setup

### 1. Prerequisite

Create the database

```sql
CREATE DATABASE jaffle_shop;
```

Create and activate venv (optional but recommended)

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

### 2. Ingest with dlt

Initialize dlt project (run once, from repo root)

```bash
dlt init
```

Fill **.dlt/secrets.toml**

```toml
[destination.postgres.credentials]
host = "localhost"
port = 5432
database = "jaffle_shop"
username = "postgres"
password = "YOUR_PASSWORD"
```

Run ingestion

```bash
cd ingestion
python jaffle_shop_pipeline.py
```

---

### 3. Transform with dbt

Initialize dbt project (run once)

```bash
dbt init jaffle_shop
```

When prompted, fill:

* **adapter**: postgres
* **host**: localhost
* **port**: 5432
* **user**: postgres
* **password**: YOUR_PASSWORD
* **dbname**: jaffle_shop
* **schema**: public

This writes:

```
~/.dbt/profiles.yml
```

Test connection

```bash
dbt debug
```

Test models

```bash
dbt test
```

Run models

```bash
dbt run
```
