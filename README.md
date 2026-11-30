# Volatility-Based Allocation Research

## Overview

Research on portfolio allocation based on changes in volatility, comparing dynamic allocation with buy and hold in terms of returns, volatility, and drawdowns.

The project includes two historical backtest cases, A and B. Cumulative portfolio value, historical exposure, rolling Sharpe ratios, and full-sample performance statistics track the strategy across market conditions.

## Historical Backtests

Case A: 2015-09-01 to 2026-11-13

Case B: 2014-03-03 to 2026-11-13

### Case A

![Case A: portfolio value, exposure, and rolling Sharpe](assets/case-a-historical-results.png)

### Case B

![Case B: portfolio value, exposure, and rolling Sharpe](assets/case-b-historical-results.png)

## Performance Summary

Cases A and B are evaluated over their respective sample periods. Each strategy and its buy-and-hold benchmark use the same period.

| Case | Portfolio | Annualized return | Annualized volatility | Sharpe ratio | Maximum drawdown |
|---|---|---:|---:|---:|---:|
| A | Strategy | 25.54% | 24.04% | 1.10 | -27.05% |
| A | Buy-and-hold benchmark | 19.26% | 22.97% | 0.91 | -31.10% |
| B | Strategy | 17.10% | 19.14% | 0.95 | -28.97% |
| B | Buy-and-hold benchmark | 13.78% | 17.83% | 0.84 | -29.67% |

## Backtest and Statistical Conventions

- Portfolio value is normalized to an initial value of 1. The first closing observation includes initial trade price movements and costs. The benchmark is buy and hold in the corresponding ETF, following the original backtest convention.
- Annualized returns use the calendar length of the sample. Annualized volatility and the tabulated Sharpe ratios use daily returns, 252 trading days per year, and a zero risk-free reference rate.
- Rolling Sharpe ratios use 60 monthly returns and are annualized. The sample's final calendar month is excluded under the original convention; observations with insufficient history are left blank. The summary table uses full-sample daily Sharpe ratios.
- Maximum drawdown is measured from the running portfolio-value peak, including the initial value of 1.
- Transaction fees and financing costs follow the original backtest. Slippage and transaction taxes are excluded; forced liquidation is not simulated, and fractional units are allowed. Calculations use adjusted prices.

## Public Materials

This repository presents research topics, historical results charts, and summary statistics. Source code, signal formulas, strategy parameters, rebalancing rules, and raw data files are not published here.
