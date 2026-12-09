# 🏏 Big Bash League (BBL) Analytics with dbt on Snowflake

An end-to-end analytics engineering project built natively inside **Snowflake Workspaces** using **dbt Projects on Snowflake**—with no external orchestrator or dbt Cloud required.

This project transforms raw, unstandardized ball-by-ball T20 cricket scoring data (localized for Australia's **Big Bash League**) into a tested **Batting Leaderboard** refreshed nightly via a Snowflake Task.

![pipeline](img/pipeline.svg)

---

## 🏗️ Data Pipeline & Architecture

```text
LEAGUE_DB.RAW (Source Tables)          LEAGUE_DB.DEV / PROD (dbt Models)
├── TEAMS             ──────────────►  stg_teams ──────┐
├── PLAYERS           ──────────────►  stg_players ────┼──► dim_players (Table) ──┐
│   └── seeds/player_roles.csv ────────────────────────┘                           ├──► batting_leaderboard (Table)
├── MATCHES           ──────────────►  stg_matches ────┐                           │
└── BALLS             ──────────────►  stg_balls ──────┴──► fct_balls (Incremental)┘
```

### Key Features Demonstrated
* **ELT Inside Snowflake:** Runs dbt directly inside a Snowflake Workspace using `LEAGUE_WH` (`XSMALL`) and schemas `RAW`, `DEV`, and `PROD`.
* **Staging Layer (`views`):** Standardizes messy raw data (e.g., `'runs'`, `'Runs '`, `' RUNS'`, `'Wide'`) and trims whitespace/casing on player role codes (`'WK '`, `' Ar'`).
* **Seeds (`CSV`):** Maps cleaned role codes (`bat`, `WK`, `Ar`, `BOWL`) to human-readable role names via `player_roles.csv`.
* **Incremental Fact Table:** `fct_balls` uses `materialized='incremental'` and `unique_key='ball_id'` so Snowflake executes an automated `MERGE` for newly played matches rather than rebuilding historical deliveries.
* **Data Quality Testing:** Uses dbt’s 4 built-in generic tests (`unique`, `not_null`, `accepted_values`, `relationships`) plus a custom singular SQL test—requiring zero external packages (compatible with Snowflake Free Trial accounts).
* **Production Deployment & Scheduling:** Deployed as a native `DBT PROJECT` object (`LEAGUE_DB.PROD.CRICKET_DBT`) and scheduled nightly via a Snowflake `TASK` in `Australia/Melbourne` time.

---

## 📂 Repository Structure

```text
cricket_dbt/
├── dbt_project.yml                  # Materialization rules (staging=view, marts=table) & paths
├── profiles.yml                     # Target configs for dev (LEAGUE_DB.DEV) and prod (LEAGUE_DB.PROD)
├── seeds/
│   └── player_roles.csv             # Role code lookup table
├── models/
│   ├── staging/
│   │   ├── sources.yml              # Source definitions & freshness/tests for LEAGUE_DB.RAW
│   │   ├── stg_balls.sql            # Cleans ball outcomes, runs, extras, and timestamps
│   │   ├── stg_matches.sql          # Standardizes match dates, teams, and Australian venues
│   │   ├── stg_players.sql          # Trims and normalizes player role codes
│   │   └── stg_teams.sql            # BBL franchises (Melbourne Stars, Sydney Sixers, etc.)
│   └── marts/
│       ├── dim_players.sql          # Player dimension joined with teams and role seed
│       ├── fct_balls.sql            # Incremental ball-by-ball fact table
│       └── batting_leaderboard.sql  # Final aggregation: matches, runs, balls, strike rate, 4s, 6s, dismissals
└── tests/
    └── ...                          # Singular SQL test validating business rules
```
![dbt Lineage DAG](img/DAG_Cricket.png)
---

## 🚀 How to Run & Reproduce

### 1. Set Up Snowflake & Load Raw BBL Data
Run the setup SQL script in a Snowflake Worksheet (`ACCOUNTADMIN` for task grant, `SYSADMIN` for objects):
* Creates `LEAGUE_WH` and `LEAGUE_DB` (`RAW`, `DEV`, `PROD`).
* Loads **8 BBL teams**, **88 players**, **28 round-robin matches**, and **6,720 ball-by-ball deliveries**.

### 2. Build & Test in Development (`dev`)
Open the project in your **Snowflake Workspace**, select the `dev` profile, and run:
```bash
dbt seed --target dev
dbt build --target dev
```
*(Or via SQL: `EXECUTE DBT PROJECT FROM WORKSPACE "USER\$"."PUBLIC"."dbt-on-snowflake" project_root='/cricket_dbt' args='build --target dev';`)*

### 3. Test Incremental Loading (`+240 rows`)
1. Run `01_new_match_incremental.sql` to simulate **Match 29 (The Final: Melbourne Stars vs. Sydney Sixers in Melbourne)**, inserting **240 new balls** into `LEAGUE_DB.RAW.BALLS`.
2. Execute `dbt run --target dev`.
3. Verify `LEAGUE_DB.DEV.FCT_BALLS` grows from **6,720** to **6,960** rows and check `INFORMATION_SCHEMA.QUERY_HISTORY` to confirm Snowflake executed a `MERGE` of only the 240 new rows.

### 4. Deploy to Production & Schedule Nightly Refresh
1. In the Snowflake Workspace, click **Connect → Deploy Project** and deploy to `LEAGUE_DB.PROD.CRICKET_DBT`.
2. Initialize production tables:
   ```sql
   EXECUTE DBT PROJECT LEAGUE_DB.PROD.CRICKET_DBT ARGS = 'seed --target prod';
   EXECUTE DBT PROJECT LEAGUE_DB.PROD.CRICKET_DBT ARGS = 'build --target prod';
   ```
3. Schedule and activate the nightly leaderboard refresh (11:30 PM `Australia/Melbourne`):
   ```sql
   CREATE OR REPLACE TASK LEAGUE_DB.PROD.NIGHTLY_LEADERBOARD
     WAREHOUSE = LEAGUE_WH
     SCHEDULE = 'USING CRON 30 23 * * * Australia/Melbourne'
   AS
     EXECUTE DBT PROJECT LEAGUE_DB.PROD.CRICKET_DBT ARGS = 'build --target prod';

   ALTER TASK LEAGUE_DB.PROD.NIGHTLY_LEADERBOARD RESUME;
   ```

---

## 🙌 Acknowledgments
Adapted from Deepti Agrawal's tutorial: [*Build a dbt Project from Zero Inside Snowflake: Step-by-Step*](https://www.youtube.com/watch?v=U6aLYDri1Qs) (`deept-agl/dbt-on-snowflake`).
