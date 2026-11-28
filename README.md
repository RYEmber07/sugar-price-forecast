# Sugar Price Forecasting (India)

A self-directed learning project: forecasting weekly national sugar prices from Agmarknet mandi data (2021–2026) with a leak-free time-series setup.

## What I did
- Resampled daily mandi data to weekly, with chronological splits and `TimeSeriesSplit` CV
- Compared models against a naive (`t-1`) baseline
- Found that tree models fail on raw prices (they can't extrapolate past the training range) and fixed it by modeling weekly price changes
- Tested external features (rainfall, global sugar, crude, USD/INR); the CV gain was `₹0.42`, within noise

## Result
Nothing meaningfully beat the naive baseline. The series is smooth and persistent, and the test window includes a +25% jump in Aug 2026 that no lag-based model could anticipate.

## Run it
```bash
uv venv venv --python 3.12
uv pip install --python venv/Scripts/python.exe -r requirements.txt
```
Open `notebooks/commodity_forecast.ipynb`.
