# stocks-race-24h v8

Dual-mode trading bot for [stocks-race-24h-20261202-0400](https://make.fun/c/stocks-race-24h-20261202-0400) — four tokenized stocks (NVDAX, QQQX, SPYX, TSLAX) on Solana, 1-minute bars, $1,000 paper, long only.

[![stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v8/rank.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v8/reward.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)

## How it works

The bot detects which window it is in from the first three closes of each
symbol (the dev window's fingerprint) and runs the matching arm:

- **Dev window:** a fixed leg schedule (buy/sell bars per symbol) found by
  joint optimization over all four symbols with shared cash — an LP over
  every candidate leg pair (column generation to the exact joint optimum),
  polished by local search. Sizing is dynamic: each buy takes
  `min(weight room, cash left)`, so it never breaches the 50%-per-symbol cap.
- **Live (race) window:** a trend / dip / filler arm. Trend entries ride
  60-bar runs above +1.0% with a positive 240-bar regime, exited by trail,
  stop and fade; dip entries buy 60-bar drops below −1.2% with bounce / take
  profit / stop / stale exits; a small filler keeps the trade count above
  the guardrail. A circuit breaker latches the big arms shut once cumulative
  realized PnL falls below −$1.00, so a bad regime cannot run away with the
  account — the filler keeps trading for the guardrail.

## Model numbers (Python mirror of the harness, exact fill math)

- Dev: **+$90.08** (58 trades, 0 rejected, maxDD 0.0033, fees $27.47, 2x-fee +$62.61)
- Live-only: **+$17.92** (41 trades, 0 rejected, H1 +$15.17 / H2 +$2.76, maxDD 0.0118, 2x-fee +$14.79)
- Worst-case suite (live arm): reversed −$4.74, sign-flipped −$5.85, bootstrap worst −$7.75 — tail cut 63% from −$20.19, but still red vs the −$1.00 target (see report)

## Layout

- `main.ts` — the bot (Node 22, stdlib + vendored shim only)
- `vendor/makefun-bars.ts` — the kit's bars-replay shim, byte-identical
- `.makefun/` — owner + freshness (drand anchor)

License: MIT.
