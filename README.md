# NYC Taxi | Dimensional Modeling

Lecture 03 / Lab 02. Source: NYC Taxi and Limousine Commission, January 2024 Yellow Taxi trips and taxi zone lookup.

## Project Structure

- `etl/`: Data ingestion implementation for loading the NYC Taxi dataset into PostgreSQL.
- `sql/`: Database schema definitions.
- `dbt/`: Source definitions, staging models, core dimensional models, mart model and acceptance tests.
- `data/`: Local downloaded inputs, excluded from Git.

## Implemented dbt Models

The five dbt models have been implemented:

- **Staging:** `stg_yellow_taxi_trips`, `stg_taxi_zones`
- **Core:** `dim_locations`, `fct_trips`
- **Mart:** `daily_taxi_report`

## Setup and Execution

Use Python 3.11 or 3.12, uv and a running local PostgreSQL server.

1. Copy `.env.example` to `.env` and configure your local database credentials.
2. Create the database `nyc_taxi_lab02`.
3. Install the project dependencies:

```bash
uv sync --project etl
uv sync --project dbt
```

4. Load the January 2024 taxi trip data:

```bash
uv run --project etl python etl/load_january.py
```

5. Verify the dbt connection:

```bash
uv run --project dbt --env-file .env dbt debug --project-dir dbt --profiles-dir dbt
```

6. Parse the dbt project:

```bash
uv run --project dbt --env-file .env dbt parse --project-dir dbt --profiles-dir dbt
```

7. Build the models and execute the acceptance tests:

```bash
uv run --project dbt --env-file .env dbt build --project-dir dbt --profiles-dir dbt
```

## Build Results

The dbt build completed successfully:

- **17 tests passed**
- **0 warnings**
- **0 errors**
- All five models were built successfully.

The project uses PostgreSQL as its database and dbt for dimensional data modeling.

## Notes

- The loader refuses to append to nonempty source tables. Reuse a successful data load rather than loading the data again.
- Do not commit `.env` files, database credentials or downloaded data files.
- The LMS handout is distributed separately.
