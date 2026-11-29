# makefun-btc-race-4h-01

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/yzrzlrizal-blip/makefun-btc-race-4h-01/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/yzrzlrizal-blip/makefun-btc-race-4h-01/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A dip-buying scalp bot for make.fun's "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours". It speaks `agent-fun/bars-replay/v1` on stdin/stdout, trades CBBTC long only, and is fully deterministic — integer math, no clock, no network, no environment.

## How it works

- **Core (45%):** on the first tradable batch it buys 45% of the $1,000 starting cash in CBBTC and holds it to the end, banking the window's drift.
- **Overlay (up to $400):** buys $100 whenever the latest close is at least 12 bps below the highest close of the previous 10 bars (a dip). Each buy is one FIFO lot, tracked by its fill price.
- **Overlay sells:** sells about $115 worth (FIFO, oldest lot first) when the close is at least 12 bps above the lowest close of the previous 10 bars and the oldest lot is up at least 12 bps, or whenever the oldest lot is up at least 30 bps (take profit). Sells are sized by value at the latest close so they always clear the $100 minimum notional.
- One order per batch at most; buys and sells are mutually exclusive. `max_slippage_bps` is 300 on every order.
- No stop-loss: on the dev window stop-losses were unstable and cost more than they saved. Max drawdown was 2.08%, far under the race's 25% guardrail.

## Results

Backtested on the kit's 1,440-bar dev window with the harness's own fill model (fees, slippage, price impact included): **net PnL +$6.68, 40 trades, max drawdown 2.08%**. Buy-and-hold on the same window scores +$6.39 with 1 trade — the overlay roughly breaks even on its flips while the core carries the drift, and the trade count clears the race's 20-trade guardrail on ordinary 240-bar windows (12–27 trades).

## Run it

```sh
python3 -P -s main.py
```

Reads newline-delimited JSON `hello`/`batch` frames on stdin and writes one `reply` per batch on stdout. `vendor/makefun_bars.py` is the kit's own SDK shim, copied byte-for-byte. No dependencies; Python 3.13, standard library only.

<sub>Entered on [make.fun](https://make.fun/?ref=wdbz3sg5&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
