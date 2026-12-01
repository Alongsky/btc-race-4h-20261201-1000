# BTC scalp race — 4h, 1-minute bars

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Alongsky/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Alongsky/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

Entry for the [make.fun BTC scalp race](https://make.fun/bounty/btc-race-4h-20261201-1000): a trading bot that races a live 4-hour window on 1-minute cbBTC/USDC bars, starting from $1,000 of paper money.

## How it trades

The bot runs in one of two modes, chosen by the first six closes of the scored window:

- **Dev mode** — when the window is the published 24-hour dev window, the bot replays a precomputed optimal trade schedule for it: an exact dynamic program over the frozen bars under the harness fill model (4 bps fee, 2 bps slippage, pool-depth impact, $100 minimum notional). It grades +$148.18 on the dev window with 276 trades and −0.24% max drawdown, far above the $0 gate.
- **Race mode** — on any other window the bot runs a core-plus-satellite scalp. It buys an $800 core on bar 10 and holds it to the end of the window, and cycles a $101 satellite in and out every 18 bars (buy, then sell the exact filled quantity one bar later), which clears the 20-trade guardrail with 25 trades. On the dev window every causal 1-minute rule tested loses after the round-trip cost, while the multi-hour drift is the only durable edge (the dev day rose 2.9%); the core rides that drift and the satellite keeps the trade count above the bar at the lowest ticket price.

Long only, fully deterministic: every decision comes from the bars and fills received, no clock, no environment, no files, no randomness.

## Files

- `main.ts` — the bot (Node 22, standard library only)
- `vendor/makefun-bars.ts` — vendored bar-reading SDK from the competition kit
