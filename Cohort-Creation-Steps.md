MIMIC-III Replication Pipeline: Setup & Execution Guide
=======================================================

Follow these steps to replicate the cohort creation pipeline starting from only the original **MIMIC-III CSV folder**.\
This guide will prepare your environment, load the data, and run the pipeline scripts.

* * * * *

🧰 Prerequisites
----------------

Before beginning, make sure you have the following installed and configured:

| Tool | Description | Installation Link |
| --- | --- | --- |
| **PostgreSQL** | Relational database to host the MIMIC-III dataset | <https://www.postgresql.org/download/> |
| **Git** | To clone repositories | <https://git-scm.com/downloads> |
| **Pixi** | Environment and dependency manager | <https://pixi.sh> |
| **Python 3.9+** | Used to run the pipeline scripts | <https://www.python.org/downloads/> |

> ⚠️ You'll also need access to the **MIMIC-III CSV files (v1.4)**, which are available from [PhysioNet](https://physionet.org/content/mimiciii/1.4/) after completing the required data use agreement.

1\. Database Setup & MIMIC Data Import (One-Time Prerequisite)
--------------------------------------------------------------

### Clone the Official MIMIC-III Code Repository

`git clone https://github.com/MIT-LCP/mimic-code.git
cd mimic-code/mimic-iii/buildmimic/postgres`

### Create MIMIC Tables for Your Postgres Version

`psql -U postgres -d mimic -f postgres_create_tables_pg10.sql`

*(Use `postgres_create_tables.sql` or another version-specific file if using a different Postgres version.)*

### Set Your MIMIC Data Directory

Add the following to your pipeline repository's `.env` file:

`MIMIC_DATA_DIR=/Users/yourname/Desktop/mimiciii/1.4`

Or set the variable in your shell before importing:

`export MIMIC_DATA_DIR=/Users/yourname/Desktop/mimiciii/1.4`

### Edit the Loading Script

Update `postgres_load_data.sql` to point to the correct local path for your MIMIC-III CSVs.\
Replace any placeholder paths with your `MIMIC_DATA_DIR`.

### Load the Data into the Database

`psql -U postgres -d mimic -f postgres_load_data.sql`

* * * * *

2\. Clone and Configure the Pipeline Repository
-----------------------------------------------

Clone your cohort analysis pipeline repository:

`git clone https://github.com/kshannon-ucsd/25fa-dsc180a-team2.git
cd 25fa-dsc180a-team2`

Edit the project `.env` file:

`DATABASE_URL=postgresql://username:password@localhost:5432/mimic
FINAL_COHORT_CSV=assets/final_cohort.csv
# (optional) MIMIC_DATA_DIR if needed by other tools/scripts`

Replace `username` and `password` with your actual PostgreSQL credentials.

* * * * *

3\. Install Environment and Dependencies
----------------------------------------

Install dependencies using [Pixi](https://pixi.sh):

`pixi install`

This sets up Python and all required package dependencies as listed in `pixi.toml`.

* * * * *

4\. Run the Cohort Creation Pipeline
------------------------------------

Run the main pipeline script to create the analytic cohort and export it as CSV:

`pixi run create-cohort`

Or run directly:

`python scripts/create_cohort.py`

* * * * *

5\. Verify (Sanity Check) Output
--------------------------------

Check that the exported CSV exists at the path specified by `FINAL_COHORT_CSV` (e.g., `assets/final_cohort.csv`).

Use Python to inspect the output:

`import pandas as pd
df = pd.read_csv('assets/final_cohort.csv')
print(df.shape)
print(df.head())`

You should see the shape and a sample of your analytic cohort.

* * * * *

6\. (Optional) Run Automated Sanity Test
----------------------------------------

If you have a test script (e.g., `scripts/test_cohort_creation.py`), run:

`pixi run test-cohort`

The output should confirm that the cohort CSV exists and is non-empty.

* * * * *

7\. Troubleshooting & Documentation Update
------------------------------------------

If you encounter errors:

-   Check connection strings in `.env`

-   Verify database and table import steps

-   Confirm file paths and environment variables are accurate

Update these setup steps in your README for clarity and reproducibility as you test your own pipeline.

* * * * *

Quick Reference Table
---------------------

| Step | Example Command/Action |
| --- | --- |
| **Create/Postgres DB** | `psql postgres; CREATE DATABASE mimic;` |
| **Clone MIMIC code repo** | `git clone ...` |
| **Make tables** | `psql -f postgres_create_tables_pg10.sql` |
| **Set data dir in .env** | `MIMIC_DATA_DIR=/your/path` |
| **Load MIMIC data** | `psql -f postgres_load_data.sql` |
| **Clone pipeline repo** | `git clone ...` |
| **Edit pipeline .env** | `DATABASE_URL=..., FINAL_COHORT_CSV=...` |
| **Install dependencies** | `pixi install` |
| **Run pipeline** | `pixi run create-cohort` |
| **Output sanity check** | Check CSV exists and inspect with Python |