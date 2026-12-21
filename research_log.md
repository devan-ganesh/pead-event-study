# PEAD Study Research Log

## Day 1 (Sep 20)
- Set up Python environment and VS Code with Jupyter
- Downloaded adjusted daily closes for 40 stocks plus SPY from June 2024
- Computed daily returns, then abnormal returns by subtracting SPY
- Checked AAPL on Sep 15 by hand: -0.52% minus -0.46% = -0.06%, matched the code

## Day 2 (Sep 21)
- Pulled historical earnings dates for all 40 stocks with yfinance
- Kept only events with at least 1 trading day before and 61 after, so every event has a full 60 day drift window: 322 usable events
- Computed each event's 3 day reaction (days -1 to +1) and its cumulative drift from day +2 to day +61
- Labeled events good news or bad news by the sign of the reaction: 159 good, 163 bad
- Plotted average drift for each group (pead_drift.png)

## Day 3 (Sep 22)
- Ran t-tests on the good minus bad spread at 20, 40 and 60 days: 1.77% at 20 days (t = 2.15), fading to 0.79% at 60 days (t = 0.58)
- Realized events are not independent, since companies report in the same weeks and sectors move together, so the t-stats were likely overstated
- Averaged within each quarter (9 quarters) and retested: 2.15% spread at 20 days (t = 2.55, positive in 7 of 9 quarters), 0.18% at 60 days (t = 0.10)
- Wrote up limitations: beta assumed to be 1, news labeled by market reaction instead of EPS versus consensus, small sample

_Days 2 and 3 were written up afterward from the notebook._
