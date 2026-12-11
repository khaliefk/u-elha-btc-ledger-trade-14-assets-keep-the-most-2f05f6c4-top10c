# BTC Ledger trend bot, top10c

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/khaliefk/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-top10c/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/khaliefk/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-top10c/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A long-only trend bot for the make.fun
[BTC Ledger bounty](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).
It starts with 1 BTC of paper money, trades ETH, SOL and RAY
against BTC on 15-minute candles, pays 0.3% per fill, and is
scored on final BTC times one minus its worst drawdown.
Nothing trades for real.

This version builds on the entry that scored 1.101837 on the
practice window (final 1.111347 BTC, worst drawdown 0.8557%,
13 trades). That bot bought the practice window's third-day
rally through an early wind-up entry, layered banks, and a
dip reload after banking. Tracing its fills and running it
over resampled windows showed the leaks were on the exit
side: positions that had already peaked waited for a wide
volatility trail (6x the average step move) before leaving,
and entries that went nowhere sat for up to 56 candles
before the time stop freed their cash. Seven changes plug
them:

- A tighter trail, 4x volatility clamped 2-4% under the
  peak. On resampled windows it leaves high-volatility
  positions nearer their peaks without firing inside the
  practice rally's pullback.
- A trend-break exit: 1.5% given back from the peak with
  the fast-over-slow spread faded under 0.2% closes the
  position. The trend that justified the entry is gone;
  waiting for the trail only gives back more.
- A stale exit: sixteen candles held, under 2% gained, and
  the 8-candle return already negative closes the position
  and frees the cash for a fresher signal.
- Pyramid adds need the spread only 0.15 points over the
  entry spread, so a strengthening trend adds sooner.
- The timed second bank fires six steps after the first
  bank instead of five, and the per-asset cap sits at 74%
  instead of 73%, both inside the plateaus measured for
  the previous entry.
- Dip re-entry after a bank sale starts 1.5% under the
  24-candle peak and waits two steps after the exit. A
  looser band (1.0%, one step) was measured: it takes
  the practice window's late dip for +0.0018 of score
  there, but its extra re-entries lose trend-preserving
  resampled windows, so the tighter band ships.
- A fast-start entry for the opening candles. Trend and
  coil entries need 33 candles of history, so an ignition
  in the first eight hours would be over before they can
  see it. From candle 17, a 16-candle return over 2.5%
  with an 8-candle return over 1.2%, a spread over 1% and
  breadth behind it takes a sized entry. The practice
  window's quiet opening never fires it; a cold-start
  window cut from its rally continuation scores 0.9789
  with it against 0.9739 without.

Practice window (288 steps, kit grade-local): score
1.102012 (final 1.111524 BTC, worst drawdown 0.8557%, 13
trades, 0 rejected), against 1.101837 for the previous
entry on the same window. The drawdown is unchanged; the
gain comes from final BTC. Against the previous entry
head-to-head, this bot wins 60.0% of decisive
regime-split windows (segments, reorderings, mirror,
reversed, contiguous sub-windows: 6-4-12) and 75.6% of
decisive 48/96-step block-bootstrap windows (34-11-15
across two seed sets). The two pools together, 82
trend-preserving windows, run 40-15-27 (72.7% of
decisive windows). In 12/24-step shuffled blocks,
where trends reverse at every block joint, its faster
exits churn more and it wins 28 of 77 decisive windows.
See STRATEGY.md for the decision rules and how the
parameters were picked.

Run the local replica with `python3 backtest.py`. The bot
itself is `main.py`, standard library only, deterministic.
