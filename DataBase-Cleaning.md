Welcome to the 25fa-dsc180a-team2 initial data cleaning wiki!

PSQL Login from terminal
```bash
psql -h localhost -p 5432 -U postgres -d mimic
```

Some basic commands:

Command | Purpose
-- | --
\l | List all databases
\c mimic | Connect to a database
\dt | List all tables in the current database
\d admissions | Show structure (columns, types) of a table
\q | Quit psql
\? | Help menu
\h SELECT | Get SQL syntax help on a command

Export to csv:
```bash
\copy (
    SELECT
        p.subject_id,
        p.gender,
        p.dob,
        a.hadm_id,
        a.admittime,
        a.dischtime,
        a.ethnicity,
        a.admission_type,
        a.insurance,
        a.diagnosis,
        a.hospital_expire_flag,
        icu.icustay_id,
        icu.intime,
        icu.outtime,
        icu.first_careunit,
        icu.last_careunit,
        icu.los
    FROM patients p
    JOIN admissions a ON p.subject_id = a.subject_id
    JOIN icustays icu ON a.hadm_id = icu.hadm_id
) TO '/home/ec2-user/mimic_cohort.csv' WITH CSV HEADER;
```

on jupyter notebook:
```bash
import pandas as pd

# Load CSV
df = pd.read_csv('mimic_cohort.csv')

# Save as Parquet
df.to_parquet('mimic_cohort.parquet')
```

```bash
mimic_cohort = pd.read_parquet('mimic_cohort.parquet')
mimic_cohort.head()
```
Should output like this:

subject_id | gender | dob | hadm_id | admittime | dischtime | ethnicity | admission_type | insurance | diagnosis | hospital_expire_flag | icustay_id | intime | outtime | first_careunit | last_careunit | los
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
268 | F | 2132-02-21 00:00:00 | 110404 | 2198-02-11 13:40:00 | 2198-02-18 03:55:00 | HISPANIC OR LATINO | EMERGENCY | Medicare | DYSPNEA | 1 | 280836 | 2198-02-14 23:27:38 | 2198-02-18 05:26:11 | MICU | MICU | 3.2490
269 | M | 2130-09-30 00:00:00 | 106296 | 2170-11-05 11:04:00 | 2170-11-27 18:00:00 | WHITE | EMERGENCY | Medicaid | SEPSIS;PILONIDAL ABSCESS | 0 | 206613 | 2170-11-05 11:05:29 | 2170-11-08 17:46:57 | MICU | MICU | 3.2788
270 | M | 2048-05-26 00:00:00 | 188028 | 2128-06-23 18:26:00 | 2128-06-27 12:31:00 | UNKNOWN/NOT SPECIFIED | ELECTIVE | Medicare | CAROTID STENOSIS\CAROTID ANGIOGRAM AND STENT | 0 | 220345 | 2128-06-24 15:05:20 | 2128-06-27 12:32:29 | CCU | CCU | 2.8939
271 | F | 2074-11-30 00:00:00 | 173727 | 2120-08-07 18:56:00 | 2120-08-20 16:00:00 | PATIENT DECLINED TO ANSWER | EMERGENCY | Private | GALLSTONE PANCREATITIS | 0 | 249196 | 2120-08-07 23:12:42 | 2120-08-10 00:39:04 | MICU | SICU | 2.0600
272 | M | 2119-11-21 00:00:00 | 164716 | 2186-12-25 21:06:00 | 2187-01-02 14:57:00 | WHITE | EMERGENCY | Medicare | PULMONARY EMBOLIS | 0 | 210407 | 2186-12-25 21:08:04 | 2186-12-27 12:01:13 | CCU | CCU | 1.6202
