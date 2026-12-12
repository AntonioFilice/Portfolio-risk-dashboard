# Portfolio Risk Dashboard

A Python project to analyze and visualize the returns and risk of a multi-asset portfolio using historical market data.

## Project goals

- Retrieve historical prices for SPY, IEF, and GLD
- Calculate daily asset and portfolio returns
- Measure cumulative and annualized returns and annualized volatility
- Analyze asset correlations and portfolio drawdowns
- Calculate historical Value at Risk (VaR) and Expected Shortfall (ES)
- Visualize portfolio value and drawdowns

## Methodology and assumptions

- Daily adjusted prices are retrieved from Yahoo Finance using `yfinance` with `auto_adjust=True`.
- SPY, IEF, and GLD are used as proxies for equities, US Treasury bonds, and gold.
- The portfolio uses fixed target weights: 60% SPY, 30% IEF, and 10% GLD.
- The portfolio is rebalanced daily.
- The analysis assumes no leverage, short selling, transaction costs, or taxes.
- Annualized measures use 252 trading days.
- Historical VaR and Expected Shortfall are calculated at the 95% confidence level over a one-day horizon.
- Historical risk measures describe the selected data period; they are not forecasts.

## Tools

- Python
- pandas
- NumPy
- Matplotlib
- yfinance

## Results

Over the five-year analysis period, the portfolio grew from 100 to 143.81, corresponding to a cumulative return of 43.81% and an annualized return of 7.55%. Annualized portfolio volatility was 11.61%.

The maximum drawdown was -20.28%, from a peak of 101.63 on 27 December 2021 to a trough of 81.02 on 14 October 2022.

The one-day historical 95% VaR was 1.14%, while the corresponding Expected Shortfall was 1.65%, calculated from 63 tail observations. These risk measures describe the historical sample and should not be interpreted as forecasts.

## Project status

Core calculations and visualizations are complete. Portfolio weight optimization is a possible future extension.

## Disclaimer

This project is for educational purposes only and does not provide investment advice.
