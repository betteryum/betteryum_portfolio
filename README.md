# Youming Li

M.S. student in **Statistics and Data Science at the University of Wisconsin–Madison**, graduating in May 2027, with a B.S. in Statistics from East China Normal University.

I build leakage-safe predictive models and reproducible analytics workflows that connect business questions, statistical evaluation, and scalable data processing. I am preparing for data science, data analytics, experimentation, and ML/analytics engineering roles in Shanghai.

[Data Science & Modeling](#data-science-modeling) · [Data Analytics & Strategy](#data-analytics-strategy) · [ML / Analytics Engineering](#ml-analytics-engineering)

## Featured projects

### Purchase Propensity ML

![Validation comparison of purchase-propensity models using average precision and within-cutoff Lift at one percent](https://raw.githubusercontent.com/betteryum/purchase-propensity-ml/main/docs/assets/results/validation-model-comparison.svg)

A leakage-safe weekly ranking system built from the public Google Analytics 360 ecommerce sample.

- **Decision:** rank eligible browser-level visitors for capacity-limited weekly outreach using only information available before each scoring cutoff.
- **Result:** the frozen LightGBM model achieved **29.20× Lift@1%** on a one-time locked temporal test, selecting 2,592 visitor-cutoff rows and capturing 161 of 551 purchasers.
- **Engineering:** BigQuery feature construction, Python, LightGBM, MLflow, unified model artifacts, deterministic batch scoring, versioned outputs, monitoring, tests, and CI.
- **Boundary:** this is propensity ranking—not uplift modeling—and does not estimate purchases caused by marketing.

[Repository](https://github.com/betteryum/purchase-propensity-ml) · [Results](https://github.com/betteryum/purchase-propensity-ml#results) · [Robustness](https://github.com/betteryum/purchase-propensity-ml#robustness-and-uncertainty) · [System architecture](https://github.com/betteryum/purchase-propensity-ml#system-architecture)

---

### NYC Ride-Hailing Tipping at Population Scale

![Two NYC pickup-zone maps comparing the share of trips with recorded tips and median positive tip as a percentage of fare](https://raw.githubusercontent.com/betteryum/nyc-hvfhv-tipping/main/reports/viz/figures/map_tip_rate_vs_ratio.png)

A full-population Python and Slurm analysis of recorded tipping behavior in NYC Uber/Lyft trips from 2022–2025.

- **Scale:** audited **927,632,367 trips** across 48 monthly Parquet partitions.
- **Analysis:** separated whether a trip has a recorded tip from positive-tip amount, using logistic and log-normal modeling, future-year validation, diagnostics, sensitivity analysis, and geospatial summaries.
- **Engineering:** bounded-memory PyArrow/Parquet workflows, restartable monthly jobs, tests, acceptance checks, and Slurm resource tracking.
- **Compute evidence:** the final positive-tip population job used **8 CPUs**, completed in **2:53:55**, and reached **4.15 GB** peak memory.
- **Boundary:** cash tips are unobserved and adjusted differences are associative, not causal.

[Repository](https://github.com/betteryum/nyc-hvfhv-tipping) · [Selected results](https://github.com/betteryum/nyc-hvfhv-tipping#selected-results) · [Full-population figures](https://github.com/betteryum/nyc-hvfhv-tipping#full-population-figures) · [Computing profile](https://github.com/betteryum/nyc-hvfhv-tipping#computing-profile) · [Reproduction](https://github.com/betteryum/nyc-hvfhv-tipping/blob/main/docs/REPRODUCIBILITY.md)

---

### Seoul Bike Demand

![Shiny historical replay showing a complete 24-hour day-ahead bike-demand forecast, daily total, peak hour, and peak demand](https://raw.githubusercontent.com/betteryum/seoul-bike-demand/main/docs/images/shiny-forecast-replay.png)

A leakage-safe day-ahead forecasting project in R with a frozen inference workflow and Shiny historical replay.

- **Prediction contract:** at 00:00 Asia/Seoul on day D, predict all 24 hourly system-wide rental counts on D+1.
- **Result:** the locked test achieved **RMSE 276.27**, **MAE 178.48**, and **R² 0.769**—a **17.76% lower RMSE** than the past-only hour-of-week baseline.
- **Engineering:** exact timestamp lags, chronological evaluation, frozen `ranger` inference, SQL audits, checksum verification, `renv`, automated tests, and GitHub Actions.
- **Verification:** the repository records **12/12 acceptance checks** and separate visual review of the three-page Shiny application.
- **Boundary:** this is a historical replay that runs locally, not a live operational forecast service.

[Repository](https://github.com/betteryum/seoul-bike-demand) · [App screenshots](https://github.com/betteryum/seoul-bike-demand#shiny-application) · [Model card](https://github.com/betteryum/seoul-bike-demand/blob/main/docs/model_card.md) · [Prediction contract](https://github.com/betteryum/seoul-bike-demand/blob/main/docs/prediction_contract.md) · [Run locally](https://github.com/betteryum/seoul-bike-demand#run-locally)

<a id="data-science-modeling"></a>

## Data Science & Modeling

| Evidence | Project |
|---|---|
| Rare-event ranking, temporal purge gaps, validation-only model selection, locked-test confirmation, bootstrap uncertainty | [Purchase Propensity ML](https://github.com/betteryum/purchase-propensity-ml) |
| Two-part statistical modeling, future-year validation, sensitivity analysis, clustered uncertainty, diagnostics | [NYC Ride-Hailing Tipping](https://github.com/betteryum/nyc-hvfhv-tipping) |
| Day-ahead forecasting, exact timestamp lags, chronological baselines, locked-test evaluation, error slices | [Seoul Bike Demand](https://github.com/betteryum/seoul-bike-demand) |

<a id="data-analytics-strategy"></a>

## Data Analytics & Strategy

| Evidence | Project |
|---|---|
| Capacity-limited marketing ranking, Lift@1%, campaign interpretation, causal limitations | [Purchase Propensity ML](https://github.com/betteryum/purchase-propensity-ml) |
| Geographic, fare, route, airport, weekday, and hourly tipping patterns from population aggregates | [NYC Ride-Hailing Tipping](https://github.com/betteryum/nyc-hvfhv-tipping) |
| Forecast KPIs, baseline comparison, hour-band and calendar slices, interactive historical replay | [Seoul Bike Demand](https://github.com/betteryum/seoul-bike-demand) |

<a id="ml-analytics-engineering"></a>

## ML / Analytics Engineering

| Evidence | Project |
|---|---|
| BigQuery, MLflow, configuration-driven training, unified artifacts, batch scoring, monitoring, CI | [Purchase Propensity ML](https://github.com/betteryum/purchase-propensity-ml#system-architecture) |
| PyArrow, Parquet, 48-partition Slurm workflows, bounded memory, resource tracking, restartable jobs | [NYC Ride-Hailing Tipping](https://github.com/betteryum/nyc-hvfhv-tipping#pipeline) |
| Frozen R inference, Shiny modules, SQL audits, checksum verification, `renv`, macOS/Ubuntu CI | [Seoul Bike Demand](https://github.com/betteryum/seoul-bike-demand#engineering-and-verification) |

## Evidence-backed toolkit

- **Modeling:** classification, regression, forecasting, rare-event evaluation, temporal validation, uncertainty and diagnostics
- **Analytics:** SQL, metric design, statistical interpretation, geospatial and temporal visualization
- **Engineering:** Python, R, BigQuery, PyArrow, Parquet, Slurm, MLflow, batch pipelines, GitHub Actions
- **Reproducibility:** tests, locked dependencies, model cards, provenance, acceptance gates, documented limitations

## Contact

[yli2955@wisc.edu](mailto:yli2955@wisc.edu)
