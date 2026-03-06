# Stock Price Prediction System

A production-grade end-to-end machine learning system for predicting next-day stock price movements.

## Features

- **Robust Data Pipeline**: Fetches data from Yahoo Finance with caching and error handling. (Includes synthetic data generator for offline/testing).
- **Feature Engineering**: Calculates technical indicators (SMA, RSI, MACD, Bollinger Bands, ATR) and derived features (Volatility, Returns).
- **Machine Learning**: Trains Random Forest models with Time Series Cross-Validation to prevent look-ahead bias.
- **Evaluation**: Comprehensive metrics (Accuracy, F1-Score) on hold-out data.
- **Interactive Dashboard**: Streamlit app for visualizing data, predictions, and feature importance.

## Project Structure

```
stock-prediction/
├── data/               # Data storage
│   ├── raw/            # Raw downloads from yfinance
│   └── processed/      # Cleaned and feature-engineered datasets
├── models/             # Saved model artifacts (.joblib)
├── src/                # Source code
│   ├── data/           # Data fetching and processing
│   ├── features/       # Feature generation
│   ├── models/         # Training and inference
│   └── utils/          # Helper functions
├── app/                # Streamlit application
├── config.yaml         # Configuration parameters
└── requirements.txt    # Python dependencies
```

## Setup

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Configuration**:
   Modify `config.yaml` to change tickers, model parameters, or date ranges.

## Usage

### 1. Run the Data Pipeline
Execute the following commands in order:

```bash
# Fetch data
python -m src.data.fetch

# Preprocess data
python -m src.data.preprocess

# Generate features
python -m src.features.build_features
```

### 2. Train Models
```bash
python -m src.models.train
```

### 3. Evaluate Results
```bash
python -m src.models.evaluate
```

### 4. Run Dashboard
```bash
streamlit run app/streamlit_app.py
```

## Methodology

- **Target**: Next day's price direction (Up/Down).
- **Validation**: TimeSeriesSplit (5 splits) is used to respect temporal ordering.
- **Features**: A mix of trend, momentum, and volatility indicators.
- **Handling Leakage**: Strict separation of features (time $t$) and targets (time $t+1$).

## Disclaimers

- **Educational Use Only**: This project is for demonstrating ML engineering skills.
- **No Financial Advice**: Do not use these predictions for real trading.
- **Model performance**: Past performance is not indicative of future results.
