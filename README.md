# AMD Mean-Reversion Backtest

**Created: 5-6 August 2025**, by a team of three during G-Research work experience.
Last edited in February 2026 and uploaded to GitHub in December 2026, so the commit dates are later than the project.

Ranked 1st of 6 teams in the trading-algorithm challenge.

**Strategy:** buys AMD when the price falls well below its 20-day EMA
(z-score below -1.25) and sells when it returns to the average.

**Results of the current version, July 2015 to July 2025**

| | Sharpe | Max drawdown |
|---|---|---|
| Strategy | 1.27 | -55% |
| Buy and hold | 1.05 | -65% |

**Limitations**
- Tested on one stock, with parameters chosen on the same data
- Results are sensitive to the EMA window length
- Trades at the same close that generates the signal
- The trend filter is effectively off, so it never shorts

**Data:** `AMD.csv`, daily AMD prices from 21 July 2015 to 18 July 2025

**To run:** keep `AMD.csv` in the same folder as the notebook, then run all cells

**Team:** David Abaka-Acquah, Fidel, Jane
