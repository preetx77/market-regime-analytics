# Market Regime & Risk Analytics

An exploratory market analytics project analyzing Indian equity market regimes, volatility, portfolio risk, and the relationship between NIFTY 50 and India VIX.

## Overview

The main notebook combines:

- Historical NIFTY 50 closing prices
- India VIX values
- Adjusted closing prices for ten major Indian stocks
- Market-return, volatility, regime, and risk calculations

The existing analysis covers a 2016–2026 period and combines 2,468 overlapping trading dates after the data sources are aligned.

## Data

| File | Description |
|---|---|
| `nifty50.csv` | Historical NIFTY 50 market data, including closing price |
| `india_vix.csv` | Historical India VIX market data, including closing price |
| `regime_risk_analytics.ipynb` | Notebook containing data loading, exploration, and risk analysis |

Stock prices in the notebook are downloaded from Yahoo Finance using `yfinance` for:

- Reliance Industries
- HDFC Bank
- ICICI Bank
- Infosys
- TCS
- Larsen & Toubro
- ITC
- State Bank of India
- Bharti Airtel
- Axis Bank

## Notebook Workflow

1. Install the required Python packages.
2. Download adjusted closing prices for the ten selected stocks.
3. Load `nifty50.csv` and `india_vix.csv`.
4. Clean and normalize the date and price fields.
5. Inner-join all sources into a unified dataset.
6. Analyze market returns, volatility, regimes, and portfolio risk.

## Setup

Open `regime_risk_analytics.ipynb` in Google Colab or Jupyter Notebook.

For a local environment:

```bash
python -m pip install yfinance pandas numpy matplotlib seaborn plotly scikit-learn scipy pyarrow jupyter
jupyter notebook
```

Upload or place both CSV files in the project root before running the notebook.

## Important Notes

- This project is for research and educational purposes only.
- It does not constitute investment advice.
- Yahoo Finance stock data is externally sourced and may change or become unavailable.
- CSV date parsing is historical and should be validated before reproducibility-sensitive analysis.
- The India VIX and NIFTY 50 CSV files may contain holidays or irregular rows; the notebook aligns them by date using an inner join.

## License

No license is currently specified. Add one before reusing or distributing the project in a licensing-sensitive context.
