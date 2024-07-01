# 🚀 Embarking on My AlgoTrading Journey! 🚀

## Target
I'm excited to share that I'll be conducting a series of experiments with my own money and documenting my experiences, codes, and investment returns here on GitHub. I've set aside $10K for this project, with $1K allocated to each of 10 stable, large-cap companies. My goal is to discover a robust, data-driven approach to outperforming index funds using technical analysis.

I will be exploring both machine learning methods and conventional techniques throughout this quest.

## In This Issue
This week, I'm showcasing my initial studies on basic algorithms: Moving Average (MA) Crossing, Relative Strength Index (RSI), and Long Short-Term Memory (LSTM). Here's a brief overview:

### 🔹 Moving Average (MA) Crossing
This method uses two moving averages (short-term and long-term) to generate buy and sell signals. When the short-term MA crosses above the long-term MA, it's a buy signal, and when it crosses below, it's a sell signal.

### 🔹 Relative Strength Index (RSI)
RSI measures the speed and change of price movements. It's used to identify overbought or oversold conditions in a stock. Typically, an RSI above 70 indicates overbought conditions, while an RSI below 30 indicates oversold conditions.

### 🔹 Long Short-Term Memory (LSTM)
LSTM is a type of recurrent neural network well-suited for time series prediction. I trained a small LSTM model on AAPL, optimizing the buy and sell thresholds as hyperparameters using the HyperOpt library.

I performed comprehensive backtests on MA Crossing and RSI, comparing their performances across all members of the S&P 500 from 2020-01-01 to 2024-06-30 using daily data to determine their average return. Additionally, I've included plots for the backtesting on AAPL for all three methods.

## Next Issue Preview
I hypothesize that each stock has its unique behavior and that ML algorithms should be tailored individually for each stock for optimal performance. Next week, I'll verify this assumption and its implications, assessing if it justifies the computational effort. I'll also implement a tool based on these three algorithms that processes daily data and sends me buy or sell signals for a predefined set of stocks.

Stay tuned for more insights and updates on my journey! 📊🚀

---

## Plots for Backtesting on AAPL
(Include your plots here)

---

#AlgoTrading #MachineLearning #Investing #TechnicalAnalysis #Finance #StockMarket #Trading
