# Delhi Electricity Demand Forecasting

A reproducible Python/Jupyter project for forecasting daily peak electricity demand served in Delhi, using historical weather, past electricity demand, and calendar features.

## Results

Models were trained on earlier dates, selected on a chronological validation period, and evaluated on a held-out test period. The model was chosen using validation MAE, not test scores.

| Model | Validation MAE (MW) | Test MAE (MW) | Test RMSE (MW) | Test MAPE (%) | Test R² |
|---|---:|---:|---:|---:|---:|
| Persistence | 292.12 | 224.105 | 302.092 | 4.418 | 0.902 |
| Weekly naive | 698.17 | 418.902 | 577.702 | 8.158 | 0.642 |
| **Linear regression (selected)** | **270.59** | **204.562** | 281.333 | 3.988 | 0.915 |
| Random forest | 277.40 | 206.955 | **272.561** | **3.983** | **0.920** |

Linear regression reduced MAE by 8.72% relative to persistence on 153 held-out days. Random forest had a slightly lower RMSE and higher R². Results are from the original local notebook run; rerunning with changed data or library versions may change them.

## Data

- Weather: [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), daily observations at approximately 28.61° N, 77.21° E, Asia/Kolkata timezone.
- Demand: [Grid-Sentinel Dataset](https://github.com/Deducinnamoroll/Grid-Sentinel/tree/main/Dataset), state-level daily records derived from GRID-INDIA reports (original file: `study3_states.csv`).
- Original period: 1 April 2023–12 January 2026, 1,018 calendar days.
- Target: daily maximum demand met (MW), used as a proxy for peak electricity demand.
- Demand observations on 22 and 23 May 2025 are absent. The dates are retained with missing labels; neither training nor evaluation uses fabricated labels.

Check source terms, attribution and redistribution permissions before publishing raw or derived data. The repository can use the notebooks and documented source links instead of redistributing data.

## Methodology

1. Retrieve weather data using an HTTP GET request; parse JSON and build a DataFrame.
2. Filter Delhi demand records, restore missing dates, and inspect data quality.
3. Merge both datasets by date with a validated one-to-one join.
4. Explore training-period distributions, seasonality, correlation and autocorrelation.
5. Engineer calendar cycles, lagged demand, a shifted seven-day demand mean and previous-day weather.
6. Split calendar dates chronologically (70% training, 15% validation, 15% test); exclude unavailable labels and incomplete feature rows.
7. Compare persistence, weekly naive, ordinary least squares linear regression and random forest; select on validation MAE.
8. Refit learned models on training + validation data and evaluate on held-out dates. A rolling one-day forecast may use actual earlier test-day observations, but not target-day or future observations.
9. Refit the selected model on all available history for a new next-day forecast.

## Run locally

From the project folder in Windows Terminal:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Run the notebooks in numerical order, starting with 01 if recreating data. Keep the two original input CSVs in `data/` as required by the collection notebooks. Notebooks 03–09 use the generated CSVs from earlier steps.

```text
delhi-power-forecast/
  data/
    study3_states.csv
    delhi_weather.csv
    delhi_electricity_demand.csv
    delhi_merged_dataset.csv
    delhi_model_features.csv
  notebooks/
    01_weather_data_collection.ipynb
    02_electricity_demand_collection.ipynb
    03_data_integration.ipynb
    04_exploratory_data_analysis.ipynb
    05_feature_engineering.ipynb
    06_machine_learning.ipynb
    07_model_evaluation.ipynb
    08_next_day_forecast.ipynb
    09_forecast_dashboard.ipynb
  reports/
    validation_scores.csv
    test_metrics.csv
    test_predictions.csv
    next_day_forecast.csv
    delhi_power_dashboard.html
  README.md
  requirements.txt
```

The dashboard opens locally in a browser from the reports folder; it is an independent HTML report with filters, charts, metrics and next-day forecast context.

## Limitations and future work

- The data represents the maximum demand met, not necessarily latent unmet demand.
- Weather at one selected location is an approximation of Delhi's weather.
- The model uses past-day historical weather, not actual target-day weather. Archived forecasts could make predictors more useful.
- Accurate operational forecasts require timely availability of prior-day demand and weather; this project assumes that availability.
- Only a single chronological held-out period is evaluated. Rolling-origin validation and additional data would help assess robustness.
- With data through 12 January 2026, the next-day output is for 13 January 2026. It is a retrospective next-day prediction, not a current operational forecast. Refresh the data to forecast a later date.
- The point forecast is not an uncertainty interval.

## Tools

Python, Jupyter Notebook, Pandas, NumPy, Requests, Matplotlib, Seaborn, Scikit-learn, HTML/CSS/JavaScript.
