# btc-race-24h-20261130

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/backburner036-prog/btc-race-24h-20261130/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/backburner036-prog/btc-race-24h-20261130/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

An EMA(5) slice-grid bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain prices, built for make.fun's "Race a BTC trading bot live for 24 hours" bounty. It buys $100 slices on dips below a fast EMA and sells them on rips above it — mean-reversion / swing trading, not trend-following.

## Strategy

The dev window (29 Nov 04:48 – 30 Nov 04:48 WIB, 1,440 bars) is range-bound with two big swings, and every kit baseline loses on it (buy-and-hold −$2.77, ema-cross −$86.30, rsi-bollinger −$48.08). A full-size round trip costs ~26 bps in fees, slippage and pool impact, so the bot trades small $100 slices: at $100 the impact is ~2 bps a leg (~15 bps a round trip), and a 15/10 bps band around EMA(5) clears that cost on the oscillation while the slices stay long enough to ride the swings.

Rules, decided on each bar's close and filled at the next bar's open:

- **EMA(5)** of closes, seeded as the mean of the first 5 closes.
- **Flat start:** buy the first $100 slice as soon as the EMA is seeded, unless the close is already at least **10 bps above** the EMA (a rip) — don't open the first position at the top of a rip.
- **Buy** $100 more whenever the close is at least **15 bps below** the EMA, while cash remains.
- **Sell** one $100 slice whenever the close is at least **30 bps above** the EMA, while at least $200 of position remains.
- **Pace keeper:** if fewer than 5 of our orders went out in the last 300 bars, the sell band tightens to **10 bps**, so a quiet stretch still turns slices over.
- **Tail cutoff:** no new buys after batch 1200 (the last 240 bars). A fresh slice needs a rebound before the window's forced flatten sells it at the last close; existing positions keep selling to the end.
- One order per reply, max slippage 100 bps, never more than the cash on hand. Fully deterministic: no network, no wall clock, no randomness.

## Dev-window result (kit grade-local, verified by the builder 3x and an independent verifier 3x, plus 2 post-revision runs — action logs byte-identical)

| Metric | Value |
|---|---|
| Net PnL | **+$23.00** |
| Trades | 20 |
| Max drawdown | 0.72% |
| Win rate | 100% (10/10 sells) |
| Fees | $0.89 |

Neighbouring parameters (EMA span 5–9, buy band 12–17 bps, sell band 22–30 bps) all clear +$14 to +$23, so this is a plateau, not a tuned spike. At doubled fees the same parameters still make +$22.10.

## Run it

Grade locally with the kit (from inside the unpacked kit directory):

```sh
node cli/makefun.mjs grade-local --kit . --bot /path/to/btc-race-24h-20261130 --driver process
```

Or run the bot directly against a bars-replay harness speaking `agent-fun/bars-replay/v1` on stdin/stdout:

```sh
python3 main.py
```

Standard library only; `vendor/makefun_bars.py` is a byte-identical copy of the kit's Python SDK shim.

---

<sub>Entered on [make.fun](https://make.fun/?ref=amber-comet-97&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
