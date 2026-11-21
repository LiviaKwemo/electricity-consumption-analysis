# Household Electricity Consumption: Analysis and Forecasting

Time-series analysis and next-day forecasting of household electricity consumption with Python, pandas and scikit-learn.

> Team course project: INF8111 Data Mining, Polytechnique Montréal (Fall 2026).

---

## Overview

This project analyses about four years of minute-level electricity measurements (December 2006 to November 2010) from a single house in Sceaux, near Paris, France. It answers three questions:

1. **Can the data be trusted?** Missing values, timestamp construction, correlation analysis and a chronological train/test split.
2. **Can power be predicted from the other measurements?** A linear regression that looks almost perfect and the reason it is misleading.
3. **Can tomorrow's consumption be forecast from the past?** Seasonal analysis, autocorrelation, a lag-1 baseline and a Random Forest with engineered features.

## Key results

All figures come from the executed notebook. The models are trained on 2006–2009 and tested on 2010.

| Task | Model | Test result |
|---|---|---|
| Same-minute prediction of active power | Linear regression on all other measurements | RMSE 0.039 kW, inflated by a near-duplicate feature (see below) |
| Next-day forecast | Linear regression, lag 1 | RMSE ≈ 6.93 kWh/day · MAE ≈ 5.21 kWh/day · R² 0.419 |
| Next-day forecast | **Random Forest** (lags, rolling means, calendar) | **RMSE ≈ 6.47 kWh/day · MAE ≈ 4.74 kWh/day · R² 0.493** |

- The **Random Forest reduces RMSE by 6.6 %** compared with the lag-1 baseline.
- `Global_intensity` is correlated at **r = 0.999** with the target, because P ≈ U · I. The very low error of the same-minute model therefore reflects physics, not learned behaviour. That model is not a realistic forecasting setup.
- Consumption is strongly **seasonal**. December and January average about 1.49 kW and 1.47 kW, against 0.57 kW in August, a 2.6× ratio. This pattern is consistent with electric heating in winter and summer holidays in August.

> **Units.** The notebook sums minute-averaged power (kW) over each day. Its printed outputs are therefore in kW·min and are labelled "Wh/jour" in the original code. The kWh/day values above are those outputs divided by 60. R² and the relative improvement do not depend on units. Details are in the *Review notes* section of the notebook.

![Actual vs predicted daily consumption in 2010](images/actual_vs_predicted_2010.png)

<details>
<summary>More figures</summary>

| | |
|---|---|
| ![Correlation matrix](images/correlation_matrix.png) | ![Monthly average consumption](images/monthly_average_consumption.png) |
| ![Seasonal decomposition](images/seasonal_decomposition.png) | ![Random Forest feature importance](images/random_forest_feature_importance.png) |

</details>

## Methods

| Step | What was done |
|---|---|
| Cleaning | 25,979 incomplete rows (1.25 %) removed. All seven measurements were missing on the same rows, which points to acquisition outages. 2,049,280 rows remain. |
| Feature engineering | Combined `Date` and `Time` into one timestamp. Added calendar features. Standardised with `StandardScaler` fitted on training data only. |
| Split | Chronological: training up to 2009-12-31, test on 2010. No random shuffling. |
| Exploration | Correlation matrix, monthly profile, additive seasonal decomposition (182-day period), autocorrelation at lags 1, 7, 30, 182 and 365. |
| Forecasting | Daily aggregation. Lag-1 linear baseline. Random Forest (300 trees) with lags 1, 2, 3, 7 and 14, lagged 7- and 30-day rolling means, month, weekday and day of year. Every feature is shifted by at least one day, so no future information is used. |
| Evaluation | RMSE, MAE and R² on 2010, plus actual-vs-predicted plots. |

## Limitations and next steps

- Neither model captures atypical days such as isolated peaks or near-zero days. These depend on information the dataset does not contain: weather, occupancy and holidays.
- The autocorrelation analysis and the seasonal decomposition used the full series, 2010 included. The models themselves were fitted on pre-2010 data only.
- Planned improvements:
  - add outdoor temperature as an exogenous variable;
  - re-run the same-minute model without `Global_intensity`;
  - use time-series cross-validation;
  - compare with SARIMA or gradient boosting.

## Repository structure

```
electricity-consumption-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md          # how to download the dataset (not stored here)
├── notebooks/
│   └── electricity_analysis.ipynb
└── images/                # figures exported from the notebook
```

## How to run

```bash
git clone https://github.com/LiviaKwemo/electricity-consumption-analysis.git
cd electricity-consumption-analysis
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

1. Download the dataset as described in [`data/README.md`](data/README.md) and place it at `data/household_power_consumption.txt`.
2. Open `notebooks/electricity_analysis.ipynb` in Jupyter or VS Code and run all cells.

## My contribution

This was a three-person team assignment with an unusual workflow. Each team member completed the **entire assignment independently**, covering all three parts:

- data cleaning and preparation;
- the regression models;
- time-series forecasting and model comparison.

The final submitted version was then built by **comparing our three notebooks** and keeping the strongest code and explanations from each.

My role:
- I produced my own complete version of all three parts.
- I took part in comparing the three versions and merging them into the final notebook.
- For this portfolio version, I removed course logistics and personal information, rewrote the explanations in English and added review notes on units and methodology.

## Data and credits

- **Dataset:** Hebrail, G. & Berard, A. (2006). *Individual Household Electric Power Consumption* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C58K54
- **Dataset license:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Course:** INF8111 Data Mining, Polytechnique Montréal. The assignment statement is not reproduced here.

## Contact

**Livia Kwemo**, Data Analytics · Montréal, Canada
[LinkedIn](https://www.linkedin.com/in/liviakwemo/) · [GitHub](https://github.com/LiviaKwemo)
