# Multi-Factor Portfolio

A daily long-short portfolio on 19 US large caps that ranks stocks on a blend of 12-1 month momentum and low volatility, plus a Kalman-filtered time-varying beta.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Multi-Factor-Portfolio/blob/main/multi_factor_portfolio.ipynb)

## Data

Daily adjusted prices from Yahoo Finance, 2018 to 2024.

## What is inside

- Cross-sectional z-scores for 12-1 month momentum and 63-day volatility, averaged into one signal
- Long the top five, short the bottom five, equal weight, rebalanced daily
- Weights lagged a day, with 10 bp per unit of turnover
- A random-walk Kalman beta of AAPL to SPY

## Results from the saved run

| | Ann. return | Ann. vol | Sharpe | Max drawdown |
| --- | --- | --- | --- | --- |
| Momentum + low-vol long-short | −9.0% | 22.8% | −0.30 | −54.5% |

The blend lost money in this universe and period.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, pykalman). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- 19 stocks is a thin cross-section for a factor portfolio, and the universe is today's large caps (survivorship bias).
- Daily rebalancing drives turnover; a weekly or monthly rebalance would cut costs.
- No size or value factor, since that needs market caps and fundamentals that Yahoo Finance does not provide historically.

## License

MIT
