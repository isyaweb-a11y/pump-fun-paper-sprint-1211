# Pump.fun 6h Paper Sprint — Dip Pyramid + Fast-Momentum Sniper

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/isyaweb-a11y/pump-fun-paper-sprint-1211/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/isyaweb-a11y/pump-fun-paper-sprint-1211/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

A deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`pumpfun-forward-6h`), ranked by net PnL. 10 SOL starting capital, 5 open
positions max, 1% of a coin's real SOL reserves per order.

## How it works

Two strict entry triggers, one small probe each (0.015 SOL), **never adds**:

- **Fast momentum** — a coin that does 5 trades within 60 slots of creation,
  already ≥ 2.0× its first-trade price, ≥ 10 SOL real reserves, ≥ 6 buyers,
  ≥ 85% buy flow over the last 10 trades, last trade a buy, creator not selling.
- **Mature dip with confirmed rebound** — 20+ trades, 20–35% below its
  500-slot high, ≥ 3 SOL real reserves, ≥ 6 buyers, ≥ 6 of the last 10 trades
  buys, net flow not negative, price rising over the last 5 trades with the
  last 3 all buys and reserves not falling.

Exits are **flow-based, not price-based**: a hot coin retraces 10–25%
constantly, so a tight price stop cuts winners and holds losers. A coin is
exited when its flow dies (last 20 trades under 35% buys while under water),
its real reserves collapse under half their max while under water, the creator
sells while under water, nothing trades for 900 slots, it never proves itself
within 200 slots, it crashes under 30% of entry, it falls 25% from its best
price after doubling, or it is held 7200 slots.

**Anti-zero-trade guarantee:** entry gates loosen progressively with idle time
(300 batches → looser momentum gates; 900 batches → probe-buys the next
minimally sane coin), so the bot never sits at zero trades for a whole race.

## Why this shape

Measured on the kit's 24h dev dataset (1222 coins) before writing the bot:

- TP/SL flippers lose ~3% per trade — every spike retraces inside the 2-slot
  order latency. The house pilots all lose on dev (sniper −0.48 SOL, reversion
  −3.90, momentum −9.61).
- Runners are separable early: at trade 5 they do 5 trades in ~17 slots, sit
  at +2.08× with 13.9 SOL real reserves, 4.9 buyers, buy ratio 0.99, dev sold
  2%; duds take ~3685 slots for 5 trades, +1.06×, 2.8 SOL, 0.79, dev sold 28%.
- Averaging down and cap-sized pyramiding lose badly on dev (−3.4 to −10 SOL):
  adds buy the top of a spike and the coin dumps 80%. So this bot probes small
  and lets the exit do the work.

## Dev results (kit's 24h practice data, local sim — faithful port of the harness)

| Window | Net PnL | Trades | Coins | Win rate | Max DD |
| --- | --- | --- | --- | --- | --- |
| Both triggers | −0.373 SOL | 372 fills / 187 trips | 176 | 7.0% | 4.4% |
| Momentum-only (uptrend) | −0.246 SOL | 296 fills / 149 trips | 148 | 10.1% | 3.7% |
| Dip-only | −0.205 SOL | 298 fills / 150 trips | 146 | 10.0% | 2.5% |

Both halves of the window are small and balanced (−0.17 / −0.26 SOL), the bot
clears the 20-coin minimum bar (176 coins) with max drawdown 4.4% (limit 50%),
and the entry is deterministic — the two graded executions produce
byte-identical action logs (no clock, no randomness, no I/O).

## Run

```bash
python3 -P -s main.py
```

Stdlib only. The `vendor/makefun_bot.py` shim is the kit's own SDK, copied
verbatim.
