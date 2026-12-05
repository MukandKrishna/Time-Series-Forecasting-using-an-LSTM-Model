
# VIX Time Series Forecasting using LSTM

A deep learning project that uses a **Long Short-Term Memory (LSTM)** network to forecast the next trading-day closing value of the **CBOE Volatility Index (VIX)**.

## Overview

This project explores the use of LSTM networks for financial time series forecasting. It investigates different prediction targets, lookback windows, input features, and hyperparameters to identify an accurate and computationally efficient model.

The selected model is compared against two baseline methods: **Previous Close** and **First-Order Autoregression**.

## Dataset

| Property | Description |
| :--- | :--- |
| **Source** | VIX historical daily data |
| **Period** | 2004–2018 |
| **Observations** | 3,725 |
| **Features** | Open, High, Low, Close |
| **Target** | Next-day closing value |

## Methodology

- Exploratory data analysis and autocorrelation analysis.
- Chronological training, validation, and test splits.
- Min-Max feature scaling.
- LSTM-based forecasting with a linear output layer.
- Evaluation of 14 model configurations using expanding-window validation.
- Comparison against simple forecasting baselines.

## Results

The selected model (**E12**) uses 8 hidden units, a 20-day lookback window, and Close as its input feature. It predicts daily changes rather than absolute closing values.

### Test Performance

| Metric | LSTM |
| :--- | ---: |
| Test MAE | 0.8262 |
| Test RMSE | 1.4907 |
| Trainable Parameters | 361 |
| Model Size | 1.41 KiB |

The LSTM achieves a **0.32% lower test RMSE** than the previous-close baseline, while first-order autoregression performs slightly better.

## Key Findings

- Predicting daily changes improves validation performance.
- A small LSTM can achieve competitive forecasting results.
- Additional input features provide limited improvement.
- Sudden changes in market volatility remain challenging to predict.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- PyTorch
