# Stock Forecasting with an LSTM

Implements a small recurrent network in NumPy to predict the next point of a synthetic stock-like series.

## How it works

1. Normalize from the training period, then build sliding windows with a chronological holdout.
2. Implement the LSTM forward pass and backpropagation through time, and check one gradient with finite differences.
3. Convert predictions back to price units and compare against the last-value baseline.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, Matplotlib.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy matplotlib
   jupyter notebook stock-lstm-forecast-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`stock-lstm-forecast-reimplementation.ipynb`](stock-lstm-forecast-reimplementation.ipynb): Project notebook.

## Scope

There is no market data, live integration, or investment recommendation. The holdout describes only the generated series.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
