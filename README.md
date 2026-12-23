# Clean Hourly Solana Paper Bot — mean-reversion bot

A deterministic paper-trading bot for make.fun's `solana-bars-1h`
template (`bars-forward-72h`, ranked by net PnL), entered on
[make.fun](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
($2, top 5, deadline 2026-12-25T00:00:00Z).

[![make.fun · u-luna-dev-clean-hourly-solana-06360413](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/him6794/makefun-solana-clean-hourly-06360413/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/him6794/makefun-solana-clean-hourly-06360413/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)

## Strategy

Long only, per symbol over its own hourly closes (warm-up included, so
indicators are seeded before the scored window):

- **Entry:** RSI(14) at or below 25 **and** the close at or below the
  lower Bollinger band (SMA(20) − 2σ). An oversold snap, not a trend
  bet. A symbol already held is never added to.
- **Exit** (whole position, first of): RSI(14) ≥ 70, close back above
  SMA(20), −8% against cost, or +12% against cost. An exit the market
  refuses is sent again on the next bar while its reason still holds.
- **Stake:** equity over min(universe, max open positions) slots,
  capped by the max-weight room and unspent cash. Sells first, then
  buys in universe order, at most `max_orders_per_bar` orders, with a
  100 bps slippage cap.

Everything is float64 arithmetic on closes alone — no clock, no
environment, no randomness — so the same bars give the same action
log, run after run.

## Dev-window result

`node cli/makefun.mjs grade-local --kit . --bot <repo> --driver docker`
on the published dev window: **net PnL +171.66 USDC** (buy-and-hold:
−869.34, best house baseline: −20.22), 18 trades, 77.8% win rate,
max drawdown 3.0%, guardrails met. The final window is recorded after
entries close, so the dev score is a proxy, not a promise. Thresholds
were tuned on the dev window only (RSI ≤ 25 with a +12% take-profit
beat RSI ≤ 30 / +15% and RSI ≤ 35).

## Run

The grader runs `node main.ts` with `vendor/makefun-bars.ts` (the
kit's `bars-replay/v1` shim) speaking the wire protocol over
stdin/stdout. License: MIT — see `LICENSE`.
