# daily-energy-consumption-forecast
# Household Energy Forecasting

Daily electricity consumption forecasting for a single household, using lag and seasonal features, linear regression, and walk-forward evaluation against simple baselines.

> **Short version:** a linear regression with lag, rolling and seasonal features only slightly beats a plain "7-day average" baseline. Most of the day-to-day variation in a single household comes from things this dataset doesn't contain (who is home, holidays, weather), so simple baselines are hard to beat. See [Results](#results) and [Limitations](#limitations).

## Dataset

[UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

- ~2.07 million minute-level measurements from one household near Paris, France
- Period: December 2006 to November 2010
- Variables: global active/reactive power, voltage, current intensity, and three sub-meters (kitchen, laundry, water heater/AC)
- Missing values are stored as `?` in the raw file

The dataset is **not included** in this repo (it is over 100 MB). Download it from the link above and place `household_power_consumption.txt` in the `data/` folder.

## Approach

1. **Cleaning:** parse date and time into a datetime index, convert `?` to NaN, fill gaps with time-based interpolation.
2. **Resampling:** aggregate minute data to hourly, daily and monthly. Daily energy (kWh) = sum of per-minute kW readings / 60.
3. **EDA:** monthly trends vs. mean, day-of-week and month-of-year patterns, correlations, and an estimate of unmetered consumption (`Sub_metering_4`).
4. **Features (daily target: kWh):**
   - day-of-week indicators
   - yearly seasonality (sine/cosine, 2 harmonics)
   - lags of 1, 2, 7 and 14 days
   - 7-day and 30-day rolling means (shifted by one day to avoid leakage)
5. **Split:** chronological. Train through 2009-12-31, test from 2010-01-01 onward. No shuffling.
6. **Models:** three naive baselines and a standardized linear regression, tuned/validated with `TimeSeriesSplit` on the training period.
7. **Multi-step forecasting:** recursive 7-day-ahead forecasts, evaluated by horizon.

## Results

Test period: 2010-01-01 onward, 1-day-ahead predictions on daily kWh.

| Model | MAE (kWh) | RMSE (kWh) | MAPE (%) | R² |
|---|---|---|---|---|
| Naive (yesterday) | 5.234 | 7.194 | 20.93 | 0.246 |
| Seasonal naive (same day last week) | 6.264 | 8.395 | 27.71 | -0.027 |
| 7-day average | 4.503 | 6.168 | 19.56 | 0.446 |
| **Linear regression** | **4.395** | **6.029** | 19.59 | **0.471** |
<!-- TODO: add Random Forest / LightGBM rows once run -->

**Takeaways**

- The linear regression improves on the best baseline (7-day average) by only about 2% in MAE, and is essentially tied on MAPE.
- A seasonal naive forecast performs worse than predicting yesterday, so weekly patterns in this household are weak.
- On rolling-origin 7-day forecasts, the model's advantage over a flat 7-day-average baseline grows with the horizon: about 3% lower MAE at day 1, rising to about 11% at day 7. The baseline degrades as its recent-level estimate goes stale, while the model's error plateaus near 4.8 kWh once it relies mainly on weekday and seasonal patterns. The gain is modest at short horizons and should be read with caution, since this is one household and a single test year.

## Limitations

- **Single household, single test year.** Results may not generalize, and the test period does not include a December.
- **No external drivers.** Occupancy, holidays (French public and school holidays), and weather are not in the data and are likely the main source of unexplained variance.
- **Gap filling.** Missing values were filled by time interpolation, which can create artificially smooth stretches where the gaps were long.
- **Partial first and last days.** The raw data starts and ends mid-day; incomplete days should be excluded from evaluation.

## Next steps

- [ ] Walk-forward evaluation with rolling origins advancing one day at a time
- [ ] Drop partial days and flag long-gap days instead of interpolating them
- [ ] Tree-based models (Random Forest, LightGBM)
- [ ] Holiday and vacation features
- [ ] Compare against a pretrained zero-shot forecaster (e.g. Chronos or TimesFM)
- [ ] Prediction intervals

## Repository structure

```
household-energy-forecasting/
├── data/                 # place the downloaded dataset here (git-ignored)
├── household_energy_forecasting.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/household-energy-forecasting.git
cd household-energy-forecasting
pip install -r requirements.txt
# download the dataset into data/, then:
jupyter notebook household_energy_forecasting.ipynb
```

`requirements.txt`:

```
pandas>=2.2
numpy
matplotlib
scikit-learn
jupyter
```

(`pandas>=2.2` is needed for the `"ME"` month-end resampling alias.)

## Author

[Samarth shukla](https://github.com/<Samarth-shukla-23>)

