# Prop Eval Simulator

A Monte Carlo simulator that estimates the probability of passing a
futures prop firm evaluation account, given a trader's win rate,
average R, risk per trade, and the firm's drawdown rules.

## What it does

- Runs 10,000 simulated evaluation attempts in the browser
- Models real 50k prop firm rules: $3,000 profit target, $2,000 max
  drawdown, trailing floor locking at $50,100
- Drawdown modes: end-of-day trailing, intraday trailing, static
- Optional consistency rule, daily loss limit, and max-days window
- Presets for Tradeify Select, LucidFlex, Apex EOD, and Apex Intraday
- Outputs pass probability, median days/trades to pass, a
  pass-probability-vs-risk-per-trade sweep chart, and a histogram of
  attempt outcomes

## Why I built it

Most traders who fail prop evaluations don't fail because their
strategy has no edge — they fail because their position sizing makes
the drawdown limit mathematically unsurvivable. This tool makes that
visible: at a 45% win rate and 1.8R average win, risking $100/trade
passes ~97% of simulated evals, while risking $1,000/trade passes
~46%.

## Assumptions

Trades are modeled as independent with a fixed win rate and average
R. Real trading has variable R, correlated days, slippage, and
behavior effects, so results are illustrative, not a guarantee.
Not financial advice.

## Tech

Single self-contained HTML file, vanilla JavaScript, no dependencies.
