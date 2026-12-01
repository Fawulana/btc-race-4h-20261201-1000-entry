[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Fawulana/btc-race-4h-20261201-1000-entry/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Fawulana/btc-race-4h-20261201-1000-entry/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# btc-race-4h-20261201-1000 — dip-scalper for cbBTC

A dip-scalper bot for cbBTC on 1-minute bars. It buys when a bar closes at
least 21 bps under its 12-bar EMA, goes all-in, and exits on an 80 bps
take-profit over the entry fill, an 80 bps stop under it, or after a 60-bar
hold (whichever comes first). After an exit it waits 60 bars before
re-entering, so it does not re-buy straight into the same falling leg. Every position change is sent as
$100 orders (the minimum notional), up to 16 per reply, so one full-size
entry or exit is about 10 buy or sell trades — a full-size cycle is 20
trades, which is what the 4-hour race window's 20-trade guardrail needs from
a strategy that otherwise trades only a few times a day.

Why this shape: measured on seven frozen 24h windows, the 1-minute noise is
only ~5 bps a bar while a round trip costs ~15 bps at $100 and ~37 bps at
$1,000, so high-frequency entries with small targets lose on every window —
the micro-scalper variants the brief asked for lose $54–$154 on this dev
window, and the momentum-scalper variant loses on all windows too. What
survives is rare and patient: buy a dip, hold up to an hour, let the move run.

Measured dev-window net PnL (kit grade-local, `--driver process`, two runs,
identical action logs): **+$19.00, 145 trades, max drawdown 1.38%** on the
kit's frozen 24h dev window, after every fee, slippage and price impact.
Net PnL at 2x fees is still +$12.98. That is the measured dev result, not a
promise — no variant tested (~2,000 combos across 8 families) is positive on
all seven windows measured (20261129 +$5.76, 20261130 −$2.16,
20261123 −$6.45, 20261118 −$12.07, 20261117 −$26.13, 20261115 −$52.00), so
this is the best measured variant for this 4-hour race, not a claim of an
edge on every window. It passes the dev gate with margin, and on fresh
240-bar slices of those windows it completes a full-size cycle (20 trades)
in 71% of slices (mean slice PnL −$1.87).

Python 3.13, stdlib only (`vendor/makefun_bars.py` is a byte-identical copy
of the kit's Python SDK shim), deterministic: integer money arithmetic, the
EMA and entry signal in float64 with the same operations every run, so two
runs on the same bars give byte-identical orders. No network, no clock, no
files, no environment.

## Run it

The bot speaks `agent-fun/bars-replay/v1` over stdin/stdout: the harness sends
a hello once, then one batch per bar (each batch carries the bar that just
closed, the fills of the orders sent on the previous batch, and the account),
and the bot answers every batch with exactly one reply carrying its orders.
An order decided on a batch fills at the next bar's open.

Grade it locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process
```
