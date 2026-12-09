# Portfolio Risk Dashboard

A Python project to calculate and visualize portfolio returns and risk measures.

## Project goals

- Load historical asset prices from a CSV file
- Calculate daily returns and portfolio returns
- Measure annualized return and volatility
- Analyze correlations and portfolio drawdowns
- Add historical VaR and Expected Shortfall in a later version

## Methodology and assumptions

- Returns will be calculated from adjusted closing prices.
- Annualized measures will use 252 trading days.
- The initial portfolio will use fixed target weights, rebalanced daily.
- Historical risk measures describe the selected data period; they are not forecasts.

## Tools

- Python
- pandas
- NumPy
- Matplotlib

## Project status

In progress. The next step is to prepare the input data and implement the return calculations.

## Disclaimer

This project is for educational purposes and does not provide investment advice.
