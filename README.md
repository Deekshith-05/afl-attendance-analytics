# AFL Matchday Attendance & Fan Engagement Analytics

An end-to-end AFL attendance analytics and **pre-match forecasting** portfolio project using publicly available AFL Tables data (2012–2025). The project combines data collection, cleaning, SQL analysis, visualisation and regression modelling to explore the drivers of matchday crowds.

**Business question:** How can historical attendance patterns and pre-match information support more informed fixture, venue, staffing and fan-engagement planning?

## At a glance

| Item | Result |
|---|---|
| Coverage | 2,813 AFL matches, 2012–2025 |
| Main analytical sample | 2,402 eligible Home & Away matches, excluding the COVID-affected 2020–2021 seasons and finals |
| Prediction target | Match attendance, measured in spectators |
| Inputs | Season, round, month, match day, home team, away team and venue |
| Model selection | Expanding-window, season-based cross-validation using the pre-2024 seasons |
| Final test | 414 Home & Away matches from 2024 and 2025 (held out from model selection) |
| Selected model | Tuned Random Forest |
| Final holdout performance | **MAE 6,548 attendees; RMSE 8,808; R² 0.781** |
| Comparison | Mean-only baseline: MAE 14,379; selected model has approximately **54.5% lower MAE** |

These are **retrospective holdout results from the executed notebook**, not live forecasting performance. The model has not been deployed or evaluated for causal business impact.

## Project workflow

1. Collected AFL Tables season summaries and match-level pages for 2012–2025.
2. Parsed and cleaned match records, including teams, venue, round, date, results and attendance.
3. Kept finals for separate descriptive analysis and flagged COVID-affected seasons.
4. Analysed attendance patterns with DuckDB / SQL and Python visualisations.
5. Built leakage-aware regression pipelines using only features known before kick-off.
6. Compared a mean baseline, Linear Regression, Random Forest and Gradient Boosting using expanding-window cross-validation.
7. Tuned the Random Forest on the development seasons, then evaluated it on the untouched 2024–2025 holdout.
8. Investigated residual errors, attendance bands, season-level performance and permutation importance.

## Data and sources

- **Source:** [AFL Tables](https://afltables.com/afl/afl_index.html), publicly available season and match attendance records.
- **Season-level data:** `data/processed/afl_season_attendance_clean.csv`
- **Match-level data:** `data/processed/afl_match_attendance_clean.csv`
- **Raw HTML:** `data/raw/` (for the original collection and parsing workflow).

The match-level dataset contains **2,813 rows and 21 columns**. The principal attendance analysis uses **2,402 Home & Away matches** after excluding finals and the 2020–2021 seasons from the main sample. Finals and the disrupted COVID seasons are not silently deleted from the underlying data.

## Descriptive analysis: key findings

- **Recovery:** The highest average regular-season crowd in the eligible sample was in **2024**, about **37,455** spectators per match. Strong averages were also seen in 2025 and 2023.
- **Clubs:** **Collingwood** had the highest average home attendance in the sample, about **54,962** per match; Richmond, Essendon and Carlton were also strong home crowd drivers.
- **Venues:** The **M.C.G.** averaged approximately **52,254** spectators across **551** eligible Home & Away matches. Perth Stadium and Adelaide Oval also attracted large crowds.
- **Finals:** Outside the COVID-affected seasons, finals averaged about **64,834** spectators versus **33,825** for Home & Away matches, supporting their separate analysis.
- **Caution:** Averages for rare weekday fixtures and newer rounds should not be interpreted without examining match counts and fixture differences.

**Selected descriptive visuals**

| Season trends | Venue trends |
|---|---|
| ![Average attendance by season](images/average_attendance_by_season.png) | ![Top venues by attendance](images/top_venues_by_attendance.png) |

SQL queries are documented in [`sql/attendance_queries.sql`](sql/attendance_queries.sql), with the analysis in [`notebooks/02_sql_analysis.ipynb`](notebooks/02_sql_analysis.ipynb).

## Predictive modelling

**Notebook:** [`notebooks/03_attendance_prediction_model.ipynb`](notebooks/03_attendance_prediction_model.ipynb)

The target is `attendance`. The seven predictors are `season`, `round`, `month`, `match_day`, `home_team`, `away_team` and `venue`. Final scores, margins, winners and results are excluded because they are not known before a match.

**Evaluation design**

- **Development:** 1,988 eligible matches from 2012–2019 and 2022–2023.
- **Cross-validation:** Six expanding-window folds: train on prior eligible seasons, validate on the next eligible season (2016, 2017, 2018, 2019, 2022, 2023).
- **Holdout:** 414 eligible matches from 2024 and 2025, consulted only after model selection and tuning.
- **Metric used for selection:** Mean absolute error (MAE), in spectators.
- **Preprocessing:** `ColumnTransformer` with one-hot encoding for categorical features; standardisation for numerical features in the Linear Regression pipeline. Preprocessing occurs within each cross-validation fold.

**Candidate models — average cross-validation MAE**

| Model | CV MAE (attendees) |
|---|---:|
| Random Forest | 6,483 |
| Gradient Boosting | 6,729 |
| Linear Regression | 6,964 |
| Mean baseline | 13,271 |

Random Forest was tuned using development data alone. Its mean cross-validation MAE improved from **6,483** to **6,184**.

**Final 2024–2025 holdout comparison**

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Untuned Random Forest | **6,302** | 8,332 | 0.804 |
| **Tuned Random Forest (selected)** | **6,548** | **8,808** | **0.781** |
| Gradient Boosting | 6,770 | 8,928 | 0.775 |
| Linear Regression | 7,383 | 9,906 | 0.723 |
| Mean baseline | 14,379 | 19,262 | -0.048 |

**Why is the tuned model selected even though the untuned model has a lower holdout error?** The tuned Random Forest was chosen from historical validation results **before** evaluating the holdout. Switching to the untuned model after seeing the holdout scores would make the test set part of the model selection process and risk an overly optimistic comparison.

**Diagnostics**

![Predicted versus actual attendance](images/model_actual_vs_predicted.png)

![Holdout model comparison](images/final_model_mae_comparison.png)

The selected model predicted 2024 and 2025 with similar MAE (approximately **6,575** and **6,521**, respectively). Venue had the largest permutation importance, followed by home team and away team. The most difficult cases were unusually high-attendance, marquee or blockbuster fixtures, especially at the M.C.G.

Additional diagnostic charts are available in [`images/`](images/) and result tables in [`reports/`](reports/). The exported reports correspond to the recorded notebook run; exact results may vary slightly with library versions or a fresh run.

## Repository structure

```text
afl-attendance-analytics/
├── data/
│   ├── raw/
│   └── processed/
│       ├── afl_match_attendance_clean.csv
│       └── afl_season_attendance_clean.csv
├── images/                         # EDA and modelling charts
├── notebooks/
│   ├── 01_data_collection_cleaning.ipynb
│   ├── 02_sql_analysis.ipynb
│   └── 03_attendance_prediction_model.ipynb
├── reports/                        # CV, tuning, holdout and error-analysis CSVs
├── models/                         # Models generated locally; large .joblib files not committed
├── sql/attendance_queries.sql
├── README.md
├── requirements.txt
└── .gitignore
```

## How to reproduce

1. Clone the repository and create a Python environment (Python 3.11–3.13 recommended).
2. From the repository root, install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. The published modelling notebook currently assumes its working directory is `notebooks/` (`PROJECT_ROOT = Path("..")`). For Jupyter, launch it from that folder:

   ```bash
   cd notebooks
   jupyter lab
   ```

4. Open [`03_attendance_prediction_model.ipynb`](notebooks/03_attendance_prediction_model.ipynb). If running the notebook from another working directory (such as VS Code opened at the repository root), first adjust `PROJECT_ROOT` in Section 2 to the repository root.
5. Running the modelling notebook regenerates reports, figures and a fitted model in `models/`. Training and permutation importance can be computationally expensive.

The fitted Random Forest is about **108 MB** and is **not included in GitHub** because it exceeds the standard per-file size limit. You can generate it locally by running the modelling notebook. The final exported fitted model is retrained on the eligible 2012–2025 matches after holdout evaluation; the reported holdout metrics come from the earlier development-only fitted model.

## Business implications

Historical attendance patterns can inform venue planning, matchday operations and fixture-related resource estimates. A pre-match forecast could support planning scenarios, but should **not** be treated as a deployed operational forecast without further testing against a real decision process.

## Limitations and next steps

- Missing potential demand drivers include recent team form, ladder position, ticket prices, membership, weather, holidays, marquee fixtures and start times.
- The feature set struggles to distinguish ordinary fixtures from blockbuster crowds at the same major venue.
- COVID-affected seasons and finals require separate treatment; these results do not generalise automatically to either.
- Descriptive patterns are observational and do not prove that particular clubs, venues or scheduling choices *cause* changes in attendance.
- No live deployment, post-deployment model drift monitoring or business impact study has been conducted.

## Skills demonstrated

Web data collection, HTML parsing, Python/pandas data cleaning, DuckDB/SQL analysis, data visualisation, regression pipelines, categorical encoding, leakage prevention, expanding-window cross-validation, hyperparameter tuning, holdout evaluation, residual diagnostics and model interpretation.
