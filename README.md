# Animal Watch Data System

A relational data project for a wildlife-travel domain, combining schema design, reproducible synthetic data, analytical SQL, and a Streamlit administration interface.

## What it demonstrates

- Relational modelling across users, trips, itineraries, locations, species, sightings, and reviews
- DDL, constraints, joins, aggregation, reporting queries, and database dumps
- Deterministic Python data generation for larger query workloads
- A small Python application layer that exercises the database through real workflows
- Separation of local credentials from version-controlled source

## Repository map

| Path | Purpose |
| --- | --- |
| `SRC/app.py` | Streamlit interface and database workflows |
| `SRC/setup_db.py` | Command-line database initializer |
| `SRC/generate_bulk_data.py` | Reproducible synthetic-data generator |
| `SQL/` | Assignment queries and reporting exercises |
| `DUMP/` | Exported schema/data artifacts using synthetic `example.com` identities |

## Run locally

Requirements: Python 3.11+ and a local MySQL server.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
streamlit run SRC/app.py
```

Update `.env` with a local MySQL account before starting the application. The database initialization action drops and recreates `wildlifetraveldb`; use it only against a disposable local development instance.

## Data and publication notes

The published dataset is synthetic and uses reserved example email addresses. Local credentials and the original coursework history are intentionally excluded from this clean portfolio release.

## Status

The core schema, data generator, SQL exercises, and interactive database workflows are present. Planned portfolio improvements include an ER diagram, automated integration tests, and containerized startup.
