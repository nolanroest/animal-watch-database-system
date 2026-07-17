<div align="center">

<img src="docs/assets/animal-watch-data-hero.svg" alt="Animal Watch — teal wildlife and relational-data topology banner" width="100%" />

# Animal Watch Data System

**A wildlife-travel data model carried from constrained schema to reproducible data, analytical SQL, and working administration flows.**

![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![SQL](https://img.shields.io/badge/Analytical_SQL-0F766E?style=for-the-badge)

![Status](https://img.shields.io/badge/status-functional_academic_project-22C55E?style=flat-square)
![Schema](https://img.shields.io/badge/tables-12-0EA5E9?style=flat-square)
![Data](https://img.shields.io/badge/public_data-synthetic-8B5CF6?style=flat-square)
![Tests](https://img.shields.io/badge/tests-manual_SQL_workflows-F59E0B?style=flat-square)
![License](https://img.shields.io/badge/license-not_specified-6B7280?style=flat-square)

</div>

## Overview

Animal Watch models wildlife-focused travel across people, organizations, trips, itineraries, destinations, daily schedules, locations, species, habitats, sightings, reviews, and review photos. The repository includes the full schema, controlled seed data, deterministic larger-volume generation, reporting queries, database dumps, and a Streamlit interface that exercises the model through real workflows.

## Domain model

```mermaid
erDiagram
    USER ||--o{ TRIP : plans
    CORPORATE_ACCOUNT ||--o{ TRIP : sponsors
    TRIP ||--|| ITINERARY : has
    ITINERARY ||--o{ ITINERARY_DESTINATION : visits
    ITINERARY ||--o{ ITINERARY_DAILY_SCHEDULE : schedules
    ITINERARY ||--o{ SIGHTING : records
    USER ||--o{ SIGHTING : submits
    LOCATION ||--o{ SIGHTING : hosts
    SPECIES ||--o{ SIGHTING : observed_as
    SPECIES ||--o{ SPECIES_HABITAT : inhabits
    USER ||--o{ REVIEW : writes
    LOCATION ||--o{ REVIEW : receives
    REVIEW ||--o{ REVIEW_PHOTO : includes
```

The diagram reflects the foreign-key relationships in `SRC/ex2.sql`; it intentionally omits columns to keep the portfolio view readable.

## What is implemented

| Layer | Evidence |
| --- | --- |
| Definition | DDL for 12 related tables, keys, constraints, and referential relationships |
| Seed data | curated insert scripts for a small deterministic starting set |
| Volume | Python generator for larger trip, sighting, and review workloads |
| Analysis | joins, subqueries, aggregation, views, above-average comparisons, and reporting exercises |
| Application | Streamlit administration and reporting workflows using parameterized values |
| Reproducibility | CLI setup script, `.env.example`, pinned requirements, and exported dumps |

## Data pipeline

```mermaid
flowchart LR
    Env[Local .env] --> Setup[setup_db.py]
    DDL[SRC/ex2.sql schema] --> Setup
    Seeds[SRC/ex4.sql seed data] --> Setup
    Setup --> DB[(MySQL wildlifetraveldb)]
    Generator[generate_bulk_data.py] -->|deterministic synthetic rows| DB
    Queries[SQL exercises + reports] --> DB
    App[Streamlit app.py] <-->|parameterized workflows| DB
    DB --> Dumps[DUMP export artifacts]
```

## Analytical SQL highlights

The `SQL/` exercises demonstrate more than table creation:

- trip filtering and ordering;
- sightings joined to species, location, itinerary, and user context;
- `NOT EXISTS` queries for locations without observations;
- correlated counts and comparison with average species activity;
- review insertion and selection workflows;
- views for Canadian users and location review statistics;
- aggregation, grouping, and reporting-oriented projections.

## Repository map

```text
.
├── SRC/
│   ├── app.py                 # Streamlit workflows
│   ├── setup_db.py            # Command-line initializer
│   ├── generate_bulk_data.py  # Synthetic workload generator
│   ├── ex2.sql                # Schema
│   └── ex4.sql                # Seed data
├── SQL/
│   ├── ex3.sql                # Review mutations
│   ├── ex5.sql                # Select and reporting queries
│   ├── ex6.sql                # Procedure/query workflows
│   └── ex7.sql                # View behaviour
├── DUMP/                      # Synthetic schema/data exports
├── .env.example
└── requirements.txt
```

## Run locally

### Requirements

- Python 3.11+
- A disposable local MySQL development server

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Update `.env` with a local MySQL account, then start the interface:

```bash
streamlit run SRC/app.py
```

For CLI initialization:

```bash
python SRC/setup_db.py
```

> The initializer drops and recreates `wildlifetraveldb`. Point it only at a disposable local development instance.

## Configuration

The application reads database configuration from environment variables through `python-dotenv`. Keep real usernames and passwords in the ignored `.env`; `.env.example` documents only the required shape.

## Testing and verification

The repository currently uses executable SQL and interactive workflow checks rather than an automated integration suite. A sound verification pass is:

1. initialize a disposable database;
2. confirm every schema and seed statement completes;
3. run the query scripts against known seed data;
4. generate a larger synthetic workload;
5. exercise Streamlit create/read/report flows;
6. confirm foreign-key violations are rejected.

Planned automated coverage should provision an isolated database and assert constraints, deterministic row counts, representative reports, and parameterized application operations.

## Data safety

- Published identities use reserved `example.com` addresses and synthetic records.
- Local database credentials are excluded.
- The public dump is intended for demonstration, not as a source of production or personal data.
- Setup scripts are documented as destructive to prevent accidental use against a valuable database.

## Important decisions

- **Synthetic data over real data:** supports reproducible demonstrations without privacy risk.
- **Foreign keys at the database layer:** relationship integrity does not depend only on the UI.
- **Parameterized application values:** user-provided values are not concatenated directly into operational SQL.
- **Separate query exercises:** analytical evidence remains easy to inspect independently from the app.
- **Portable local stack:** MySQL plus a small Python/Streamlit layer keeps the full path understandable.

## Known limitations

- A MySQL server must already be available; no containerized environment is included.
- Automated integration tests and CI are not yet present.
- The Streamlit interface is an administration/demo surface rather than a polished consumer product.
- The ER diagram documents relationships, not every attribute or cardinality nuance.

## Roadmap

- [ ] Add disposable-container integration tests
- [ ] Add schema migrations and versioning
- [ ] Add CI for Python checks and SQL integration tests
- [ ] Add an approved screenshot using synthetic data
- [ ] Document query plans and indexes for larger workloads
- [ ] Add a read-only analytics dashboard mode

## Project context

This is an academic database project published as a clean portfolio release. It demonstrates Nolan Roest's relational modelling, SQL, Python, and application-boundary work without publishing private credentials or real user data.

<div align="center">

**Good data systems make relationships explicit.**

[Explore Nolan's portfolio](https://github.com/nolanroest)

</div>
