# Solana 1H Bar Paper Sprint (Dec 21)

Deterministic hourly paper-trading bot for make.fun's `solana-bars-1h` template: $10k paper over 72 forward hourly bars of 7 Solana assets, ranked by net PnL, guardrail of at least 8 trades and drawdown at most 25%.

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/viseweb3/sol21-makefun-20261222/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/viseweb3/sol21-makefun-20261222/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d)

## Strategy

Every 12 bars the bot scores the universe with blended momentum
(6/8/24-bar returns, short horizons weighted most) and holds only the
top 3 with a positive score that also trade at or above their 8-bar
average, capped at 25% of equity each; the rest stays in cash, so a
falling tape is sat out instead of ridden down. When the median asset's
8-bar momentum is negative, only half the equity is deployed. Between
rebalances a position down 4% from cost is cut, and a 10% portfolio
drawdown from peak flattens everything until the next rebalance. A late
fallback guarantees the 8-trade guardrail.

On the kit dev window (`grade-local --driver process`) it finished at
-95.12 USDC net PnL, 11 trades, 2.1% max drawdown, guardrails met,
reproduced byte for byte. Variants graded on the same window: 12-bar
lookback -209.76, pure 12-bar momentum -206.80, rebalance every 8 bars
-103.93, top-4 -246.69, 7% stop -296.29, no trend filter -234.44.

## Run

The grader runs `node main.ts`; `vendor/makefun-bars.ts` is the kit's
TypeScript SDK shim, copied unchanged. The bot speaks the
agent-fun/bars-replay/v1 protocol on stdin/stdout and is deterministic:
no clock, no randomness, no network. Paper money only.
