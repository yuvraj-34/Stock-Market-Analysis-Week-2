# Stock Market Analysis and Price Forecasting – Weeks 1, 2 & 3

## Project Overview

This project analyses historical stock market data, engineers trading
features and forecasts next-day closing prices using Linear Regression.

Two years of historical stock data were analysed for three Indian companies:

- Reliance Industries (RELIANCE.NS)
- Tata Consultancy Services (TCS.NS)
- Infosys (INFY.NS)

## Week 1 – Data Collection and Exploratory Analysis

- Download historical stock data using yfinance.
- Analyse closing prices and daily returns.
- Calculate stock volatility.
- Visualise historical price movements.
- Compare stock performance.

## Week 2 – Data Cleaning and Feature Engineering

- Handle missing trading data.
- Calculate daily percentage returns.
- Create 20-day and 50-day moving averages.
- Generate lag features.
- Identify bullish and bearish crossover signals.
- Visualise stock market trends.
- Save engineered features in CSV format.

## Week 3 – Forecast Prices with Linear Regression

### Objective

Develop a Linear Regression model to forecast the next trading
session's closing price and evaluate its performance against
a naive baseline.

### Features Used

| Feature | Description |
|---------|-------------|
| ma_20 | 20-day moving average |
| ma_50 | 50-day moving average |
| return_1d | Daily percentage return |
| lag_1 | Previous trading day's closing price |
| next_close | Next trading day's closing price (target) |

### Methodology

- Create the target variable using shift(-1).
- Remove rows with missing features or targets.
- Split the dataset chronologically.
- Use the first 80% for training.
- Use the remaining 20% for testing.
- Train a Linear Regression model using Scikit-learn.
- Compare predictions against a naive baseline.
- Visualise actual and predicted closing prices.

### Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Lower values indicate better prediction accuracy.

### Model Performance

All error values are expressed in Indian Rupees (INR).

| Stock | Model MAE | Baseline MAE | Model RMSE | Baseline RMSE |
|-------|-----------|--------------|------------|---------------|
| Reliance | 14.37 | 13.41 | 21.66 | 21.00 |
| TCS | 35.06 | 34.95 | 46.43 | 46.51 |
| Infosys | 18.78 | 17.89 | 23.07 | 22.32 |

## Results and Conclusion

Linear Regression did not consistently outperform the naive baseline.

For Reliance and Infosys, the naive baseline achieved lower MAE
and RMSE values.

For TCS, Linear Regression achieved a slightly better RMSE but
a higher MAE than the baseline.

These results demonstrate the difficulty of forecasting stock
prices using historical technical indicators and highlight the
importance of baseline comparison.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- yfinance

## Project Files

| File | Description |
|------|-------------|
| project week 2.ipynb | Previous Week 2 analysis |
| Trading_Weeks_1_2_3.ipynb | Complete project covering Weeks 1, 2 and 3 |

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries.

   pip install pandas numpy matplotlib scikit-learn yfinance notebook

3. Launch Jupyter Notebook.
4. Open Trading_Weeks_1_2_3.ipynb.
5. Run all cells sequentially.

Week 3 uses a saved dataset by default to reproduce the reported
forecasting results.

## Key Learning Outcomes

- Financial data collection and cleaning
- Exploratory data analysis
- Feature engineering
- Time-series forecasting
- Supervised machine learning
- Regression model evaluation
- Data visualisation
- Baseline comparison

## Disclaimer

This project is for educational purposes only.
It does not constitute financial or investment advice.

## Author

Yuvraj
