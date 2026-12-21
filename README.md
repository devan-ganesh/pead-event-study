# Post-Earnings Announcement Drift (PEAD) Event Study

Do stock prices keep drifting after an earnings surprise, or does the market price the news right away? This project tests that question on large-cap U.S. stocks.

![Cumulative abnormal returns after earnings, good vs bad news](pead_drift.png)

## Key result

Stocks with good earnings news beat stocks with bad earnings news by **2.15% over the 20 trading days after the announcement** (t = 2.55 after averaging within each quarter to correct for clustered events; the spread was positive in 7 of 9 quarters). By 60 days the spread had shrunk to **0.18%** (t = 0.10), which suggests the drift in large caps is short-lived.

## What I did

- **Sample:** 322 earnings announcements for 40 large-cap U.S. stocks across sectors, June 2024 to June 2026
- **Data:** daily adjusted prices and earnings dates from Yahoo Finance (yfinance), with SPY as the market benchmark
- **Returns:** market-adjusted abnormal returns (stock return minus SPY return)
- **Event window:** days -1 to +1 around each announcement; a positive reaction is labeled good news, a negative one bad news
- **Drift:** cumulative abnormal returns from day +2 to day +61
- **Testing:** t-tests on the good-minus-bad spread at 20, 40 and 60 trading days, first per event, then on quarterly averages, because announcements cluster in time and are not independent

## Results

| Horizon | Spread, per event | t | Spread, quarterly | t |
| --- | --- | --- | --- | --- |
| 20 days | 1.77% | 2.15 | 2.15% | 2.55 |
| 40 days | 2.07% | 1.77 | 1.08% | 0.59 |
| 60 days | 0.79% | 0.58 | 0.18% | 0.10 |

## Limitations

- Beta is assumed to be 1 for every stock (simple market-adjusted model, not CAPM or a factor model)
- News is labeled by the market reaction, not by reported EPS versus analyst consensus, which is the standard surprise measure
- 40 large caps over two years is a small sample, and only 9 quarters for the clustered test

## Files

- `pead.ipynb`: full analysis, with notes explaining each step
- `pead_drift.png`: the drift chart above
- `research_log.md`: day by day log of the work

## Tools

Python (pandas, NumPy, matplotlib, yfinance)

## Author

Devan Ganesh, Virginia Tech (Finance, Investment Management and CFA track; Computer Science minor). [LinkedIn](https://www.linkedin.com/in/devan-ganesh)
