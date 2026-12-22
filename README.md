# Stock Forecasting with an LSTM

A small long short-term memory neural network predicts the next observation in a synthetic stock-like series. It trains recurrent gates via backpropagation through time and compares against a last-value forecast. It does not use market data or recommend trades.

This is a fresh implementation of the project idea, not a copy of the earlier tutorial or Kaggle code. The notebook generates its own demo inputs, and any reported scores describe that demo only.

## Run locally

```sh
python -m pip install notebook numpy matplotlib
jupyter notebook stock-lstm-forecast-reimplementation.ipynb
```

Run the cells from top to bottom. No data download, saved output, or credentials are included.
