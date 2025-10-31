```bash
sepsis-replication/
├─ README.md
├─ LICENSE
├─ .gitignore
├─ environment.yml                 # or pixi/conda, but keep a single source of truth
├─ configs/                        # YAMLs that drive everything
│  ├─ cohort.yaml
│  ├─ preprocessing.yaml
│  ├─ clustering.yaml
│  └─ paths.yaml
├─ sql/
│  ├─ matviews/
│  │  ├─ 01_first_icu.sql
│  │  ├─ 02_adult_first_cohort.sql
│  │  ├─ 03_diag_description.sql
│  │  ├─ 04_agg_diseases.sql
│  │  └─ 05_final_cohort.sql
│  └─ OtherSQL/
├─ src/sepsis/                     # importable python package (logic lives here)
│  ├─ pipelines/                   # 01→.. orchestration that calls SQL or Py steps
│  ├─ features/                    # Elixhauser flags, SOFA, etc.
│  ├─ clustering/                  # k-means/LCA wrappers, stability
│  ├─ eval/                        # metrics & plots
│  └─ utils/                       # io, logging, config loader
├─ notebooks/                      # presentation notebooks (lightweight)
│  ├─ 00_cohort_checks.ipynb
│  ├─ 10_fig1a_multimorbidity.ipynb
│  └─ 20_kmeans_explore.ipynb
├─ data/                           # gitignored
│  ├─ bronze/  ├─ silver/  └─ gold/
│     └─ sample/                   # tiny reproducible samples kept in git
├─ reports/
│  ├─ tables/                      # CSV/MD/LaTeX outputs (small)
│  └─ figures/                     # exported PNG/SVG (small)
├─ assets/                         # static images/templates used in docs
├─ scripts/
│  ├─ refresh_mvs.sh               # psql REFRESH chain
│  └─ export_cohort.sh             # psql \COPY → CSV/Parquet
├─ tests/
│  ├─ test_elixhauser.py
│  ├─ test_fig1a_numbers.py
│  └─ test_mv_sql_smoke.py
└─ .github/
   ├─ workflows/ci.yml             # lint + nbstrip + unit tests
   ├─ PULL_REQUEST_TEMPLATE.md
   ├─ ISSUE_TEMPLATE.md
   └─ CODEOWNERS
```