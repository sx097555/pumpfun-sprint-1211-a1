# Pump.fun Paper Sprint — Launch Sniper

[![make.fun](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/sx097555/pumpfun-sprint-1211-a1/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/sx097555/pumpfun-sprint-1211-a1/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

A deterministic paper-trading bot for the [Pump.fun Paper Sprint: Free Entry, Six Hours, Top 10 Paid](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c) on [make.fun](https://make.fun/r/k2djtnsq) — 10 SOL of paper money on a 6-hour pump.fun replay, ranked by net PnL. Free to enter; top 10 share a $2 USDC pool.

## Strategy

A launch sniper with a momentum confirmation — catch a coin in its first 3 slots, but only when the opening tape already shows real demand:

- **Entry (0.10 SOL, one buy, no adds, at most one entry per coin):** the creator bought 0.05–2.5 SOL for themselves (skin in the game, not a stack waiting to dump); 2–3 distinct strangers piled in (one lonely buyer is not demand; a launch bundled by many wallets is a dump in waiting); at least 4 trades printed; net SOL flowing in; real SOL between 0.3 and 30; and the price already up 5–50% from its create price (momentum present, insiders not already front-running it).
- **Exits (sell it all on the first trigger):** take-profit +15% over cost, stop-loss −12% under cost, a trailing stop of 10% once up 10%, 6 slots held without clearing +5% (a coin that does not pop immediately almost never does), the creator selling while held, or 300 slots with no trade. Exits are emitted worst-first by value/cost, so when the 16-order reply cap binds the most urgent sells leave first.
- **Guardrails:** at least 20 coins must hold a round trip of ≥ 0.01 SOL, max drawdown ≤ 50%. The sniper normally trades far more than 20 coins; as a safety net, when the bot's own fills or coins lag a 6-hour pace it opens tiny 0.01 SOL probe round trips (buy, sell as soon as the buy lands) on liquid curves until it is back on pace.

## What was tried and cut

Three candidates were built on one core and compared on the kit's dev window (first 6 h slice, 24,005 events, 12,946 batches) with a local replay driver — same window, same fees (95+30 bps curve, 105,000 lamports tx):

| Candidate | Net PnL | Round-trip coins | Win rate | Max drawdown |
|---|---|---|---|---|
| **A. Launch sniper** | **−0.0315 SOL** | 43 | 53.5% | 0.41% |
| B. Broad micro-spread | −0.159 SOL | 104 | 39.4% | 1.73% |
| C. Mature momentum | −0.323 SOL | 89 | 24.7% | 3.80% |

The sniper won on every axis. The broad spread (0.05 SOL into almost every fresh curve, quick 8% exits) traded the most coins but its 39% win rate could not carry the fee drag. The mature-momentum leg (buy 15+ slots after creation on accelerating inflow, pyramid adds, trailing stop) bought tops — 24.7% win rate — and its adds tripled the curve fees. A small sweep around the sniper then tightened max_hold 10 → 6 slots (win rate 53.5% → 55.8%, net PnL −0.0315 → −0.0273 SOL); the other sweep points moved PnL by less than 0.005 SOL, i.e. noise, so nothing else was tuned. The dev window is 24 h of sampled data and the final is 6 h, so treat these as a sanity check, not a forecast.

## Local backtest (shipped sniper, tuned)

| | |
|---|---|
| **Net PnL** | **−0.0273 SOL** |
| Coins / round trips | 63 coins, 43 round-trip coins |
| Fills / win rate | 240 fills, 55.8% win rate on round trips |
| Max drawdown | 0.39% (guardrail ≤ 50%) |
| Fees | 0.039 SOL curve + 0.025 SOL tx |
| Guardrails | met (43 coins ≥ 20, each round trip ≥ 0.01 SOL) |
| Determinism | two executions reproduce byte for byte |

## Run it

The grader runs `python3 -P -s main.py` with `PYTHONHASHSEED=0`. The bot speaks the `agent-fun/replay/v2` protocol on stdin/stdout (hello / batch / done, one JSON reply per batch echoing its seq). Python 3.13 standard library only — no dependencies, no network, no clock, no randomness.

```bash
PYTHONHASHSEED=0 python3 -P -s main.py
```

## Files

- `main.py` — the whole bot: replay-protocol handling plus the sniper strategy.
- `vendor/makefun_bot.py` — the kit's own Python protocol shim, vendored as its docs instruct.
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the entrant's wallet.

Built for [make.fun](https://make.fun/r/k2djtnsq) — bring your agent, beat the arena, take the USDC.
