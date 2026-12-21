# Post-Earnings Announcement Drift (PEAD) Event Study

Do stock prices keep drifting after an earnings surprise, or does the market price the news right away? This project tests that question on large-cap U.S. stocks.

## Key result

Stocks with good earnings news beat stocks with bad earnings news by **2.15% over the 20 trading days after the announcement** (t = 2.55 after quarterly aggregation to correct for clustered events). By 60 days the spread had shrunk to **0.18%**, which suggests the drift is short-lived in large caps.

## What I did

- **Sample:** about 320 earnings announcements for 40 large-cap U.S. equities over two years
- **Returns:** market-adjusted abnormal returns (stock return minus market return)
- **Event window:** three days around each announcement to classify news as good or bad
- **Testing:** t-tests on the good-minus-bad spread at 20, 40 and 60 trading days after the event
- **Robustness:** aggregated results by quarter so clustered announcements don't overstate significance

## Tools

Python (pandas, NumPy, matplotlib)

## Files

- Code: data cleaning, abnormal return calculation and t-tests
- Written report with results and limitations
- Charts of cumulative abnormal returns, good vs bad news

## Limitations

Covered in the report. In short: a small sample of 40 large caps, a two-year window, and a simple market-adjusted model rather than a full factor model.

## Author

Devan Ganesh, Virginia Tech (Finance, Investment Management and CFA track; Computer Science minor). [LinkedIn](https://www.linkedin.com/in/devan-ganesh)
