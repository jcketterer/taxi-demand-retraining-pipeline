# Hourly Demand Forecasting with an Automated Retraining Pipeline

> **Status: in progress (Week 1 of 8).** Data exploration is done, the station-hour table is built, and the train/test split is next. Sections marked 🚧 are planned and will fill in as the project ships.

## Problem and headline result

Bike-share operators need to know *how many bikes will be taken from each station in the next hour*, so they can rebalance bikes before stations run empty. This project forecasts **hourly rides per start station** for Citi Bike's Jersey City and Hoboken system, then wraps the model in the production machinery that usually gets skipped in tutorials: reproducible features, experiment tracking, metric-gated promotion of new models, drift monitoring, and two serving targets.

**Headline result:** 🚧 *TBD. LightGBM vs. a "same hour last week" baseline, measured by MAE on a held-out time-based test period.*

## Data

- **Source:** [Citi Bike system data](https://citibikenyc.com/system-data), JC file, Aug to Nov 2026.
- **Size:** 413,977 raw rides, 108 start stations (77 Jersey City `JC*`, 31 Hoboken `HB*`).
- **Findings from exploration (see [citi_bike_proj.ipynb](citi_bike_proj.ipynb)):**
  - The "JC" file also contains Hoboken stations. The filename alone is misleading, so I verified by station-ID prefix.
  - Files are keyed on ride *end* time: 20 rides started on Jul 31 and sit in the August file. I dropped them so every day in the dataset is complete.
  - Nulls: 2 rides have no start station (all four start columns missing together), so I dropped them because the station is part of the target key. About 1,400 rides have partly or fully missing end-station data. I kept them, since the target counts ride starts and end data isn't known at prediction time. After cleaning: 413,955 rides.
  - Demand is highly skewed. The median station has about 3,400 rides over four months, and the busiest has about 18,800 (5.6× the median).
  - There is a clear weekly cycle (Sundays are about 25% lower than weekdays), and November runs about 20% below Aug to Oct. Thanksgiving week is a large outlier, which matters for choosing the test window.

## Target and method

- **Target:** number of rides starting at a station in a given hour (one row per station-hour, including hours with zero rides).
- **Target table:** 108 stations × 122 days × 24 hours = 316,224 rows. 53.8% of rows are 0, the mean is 1.31 rides, the median is 0, and the max is 59. Predicting 0 everywhere therefore scores an MAE of 1.31, which is a floor any model must clearly beat.
- **Features:** hour of day, day of week, station, and the previous hour's count.
- **Split:** by time. Train on Aug 1 to Nov 16, test on Nov 17 to Nov 23 (a normal week). Never random, because random splits leak the future. I excluded Nov 24 to 30 from this experiment because it contains Thanksgiving, which would make the test results reflect a holiday and not typical usage.
- **Baseline:** predict the same station and hour from one week earlier. The model has to beat this to count.
- **Metrics:** MAE (primary) and RMSE.

### Evaluation and its limits 🚧
Will be filled in with results. Known limits so far:
- Only four months of data, so seasonality across a full year is untested.
- The test window must be chosen carefully, because the last week of the data contains Thanksgiving.
- No weather data, so unusually rainy days are unexplained noise.

## Architecture 🚧

Planned pipeline (diagram to be added):

```
Citi Bike CSVs → Snowflake → dbt (point-in-time features) → LightGBM training
      → MLflow (tracking + registry) → metric gate → promote
      → serve: FastAPI (Docker, kind) and AWS SageMaker endpoint
      → Evidently drift reports → triggers retraining (Argo Workflows, GitHub Actions)
```

## Quickstart 🚧

One-command quickstart will land once the pipeline runs end to end. To explore the data today:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# download the monthly JC files from the Citi Bike link above into ./data/
jupyter lab citi_bike_proj.ipynb
```

## Design tradeoffs and scale 🚧

To be written. It will cover why LightGBM over deep models, batch vs. online serving, and what changes at 100× the data (partitioned feature tables, incremental dbt models, distributed training).

## Project checklist

### Done
- [x] Repo, environment, and pinned `requirements.txt`
- [x] Downloaded four months of Citi Bike data (Aug to Nov 2026)
- [x] Loaded and profiled the data: row counts, nulls, date range, station skew
- [x] Found and handled data issues (Hoboken stations in the JC file, Jul 31 boundary rows)
- [x] Plotted rides per station and per day
- [x] Cleaned the data (Jul 31 rows, null start stations) with a row-count assert
- [x] Built the full station × hour table (316,224 rows, zero-ride hours filled in)
- [x] Looked at the target distribution
- [x] Chose and justified the test window (Nov 17 to 23)

### Next: baseline model (Week 1 to 2)
- [ ] Feature engineering (hour, day of week, station, lag-1h count)
- [ ] Time-based train/test split
- [ ] "Same hour last week" baseline
- [ ] LightGBM model
- [ ] Record MAE/RMSE for both in this README (beat the baseline = done)

### Later: production pipeline (Weeks 2 to 8)
- [ ] Snowflake + dbt feature layer with point-in-time correctness
- [ ] MLflow experiment tracking and model registry
- [ ] Model comparison table and metric-gated promotion
- [ ] FastAPI service, Dockerized
- [ ] Argo Workflows retraining on a local kind cluster
- [ ] Evidently drift report
- [ ] GitHub Actions CI
- [ ] SageMaker endpoint as a second serving target
- [ ] Cost notes and tradeoffs section
- [ ] Architecture diagram and one-command quickstart
- [ ] Short write-up (blog or LinkedIn) linking to this repo
