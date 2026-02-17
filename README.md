# DevelopersHub AI/ML Engineering Internship Tasks  

## Task 2: Predict Future Stock Prices (Short-Term)

### Task Objective  
Learn how to fetch historical stock market data and build regression models to predict the next day's closing price using real financial data.

### Dataset Used  
- **Source:** Yahoo Finance (via `yfinance` library)  
- **Stock Selected:** Apple (AAPL)  
- **Period:** Last 3 years of historical data  
- **Features Used:** Open, High, Low, Volume  
- **Target Variable:** Next day's Close price  

### Models Applied  
- Linear Regression  
- Random Forest Regressor  

### Key Results and Findings  
- Stock data was successfully collected and preprocessed.  
- Both models followed the overall price trend.  
- Random Forest performed better than Linear Regression.  
- Predictions are close but not perfect due to market volatility.  
- Historical features help in estimating short-term closing prices.  

**Notebook**: https://colab.research.google.com/drive/1s4ZLO_y5u1k4pDmK3UtLuT3IIF1uFsF0?usp=sharing
