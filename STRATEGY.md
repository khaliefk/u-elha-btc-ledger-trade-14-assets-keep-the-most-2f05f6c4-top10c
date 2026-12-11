# Strategy

## The problem in one line

Score is final BTC multiplied by one minus the worst
drawdown of the equity curve. Gains and drawdown count
equally, so the bot trades rarely, sizes by strength, banks
gains in layers, reloads cash into dips while the trend
readings still point up, and leaves a position quickly
when its trend dies. Only long positions exist; in a
falling market the best move is to hold BTC and wait.

## Market readings

Each asset keeps its closes and three bias-corrected
exponential averages (7, 28 and 48 candles), a volatility
estimate (the 28-candle average absolute step move),
returns over 4, 8, 16, 24 and 32 candles, and path
efficiency (net move over total travel) over 16 and 32
candles. The spread is the 7-over-28 average ratio minus
one. Averages carry weighted sum and weight sum
separately and divide, so early readings work without
seeding.

Two cross-asset readings gate every entry: breadth (at
least two assets with spread over 0.3%) and 24-candle
strength rank (the weakest asset is never bought).

## Entries

- Trend: spread over 0.85% and rising against four
  candles ago, 16-candle return over 0.5%, 32-candle
  return over -0.2%, 32-candle efficiency at least 25%,
  close over a rising 48-candle average.
- Breakout: close over the 32-candle high by 0.3%,
  4-candle return at least 1.4%, 16-candle return at
  least 0.8%, 16-candle efficiency at least 25%, close
  over the slow average.
- Coil: every asset's 8-candle return over 0.3%, the
  asset's own at least 0.3%, the leader's at least 2.2%
  with its 16-candle return at least 0.8% and its
  32-candle return positive, at least one positive
  spread, the asset's spread rising. The whole market
  winding up together is the signal; one asset spiking
  alone does not pass, because the other returns stay
  flat.
- Early coil: the same wind-up one notch earlier. The
  leader's 8-candle return has reached 0.9%, it gained
  at least 1.4 points over the last four candles, and
  its 16-candle return is at most 65% of the 8-candle
  one. The acceleration and freshness checks separate a
  wind-up starting from a flat base from a spike that
  has already been running: the practice window's lone
  spike around step 129 fails both. The leader takes a
  fixed 38% tranche. A follower takes what fits under
  a 62% exposure ceiling (at least 20%, else it waits
  for a sized entry). Lines arrive ETH, SOL, RAY, so
  the leader decides last; the ceiling reserves its
  room, and the sized follower tranche gets the second
  follower filled on the wind-up candle instead of
  three candles later at ignition prices.
- Fast start: from candle 17 to candle 32, before the
  paths above have their 33 candles, an asset with a
  16-candle return over 2.5%, an 8-candle return over
  1.2%, a spread over 1%, breadth behind it, and not
  the weakest of the three takes a sized entry. An
  ignition inside the first eight hours of a window is
  otherwise invisible until it is over.

Coiled positions (either coil path) that show no
ignition within six candles (no 1% 4-candle return, no
1.5% gain, spread faded under 0.2%) close again. A false
wind-up costs one round trip of fees and a small mark
loss instead of a full trend failure.

## Sizing

Trend, breakout, coil and fast-start entries size by
24-candle strength rank: 48/38/30% of holdings, scaled
by volatility against a 0.22% reference (clamped
0.82-1.12), capped at 44% per entry, 74% per asset and
100% in total. Trend, breakout and fast-start entries
add a spread boost of 600 times the spread over the
0.85% bar; coil entries skip the boost because their
spread is small by design. Sized buys shrink to the
free room and to the ledger mirror's balance check;
fixed buys (early coil, adds, reloads, fallback) are
refused whole when they do not fit, except reloads,
which shrink to free room down to a 40% floor.

## Adds, banks and reloads

A held position adds one 38% tranche on a new high with
the spread at least 0.15 points over its entry spread,
or on a dip 1.2-2.8% under its peak while the spread
is over 0.5%, the 16- and 32-candle returns are
positive, and the position is at least 2% in profit.
At most two adds, at least four steps apart. Pyramid
adds stop once a bank has fired; dip adds do not.

Banks come in layers. At +7.5% over the fill, sell 20%
of holdings. Six steps after that first bank, if the
gain still holds at least +7%, sell 40% more. At +10%,
sell another 20%. The first bank is small on purpose:
it proves the trade. The timed second bank does the
heavy de-risking once the move has had six steps to
fail and has not; a position still holding a 7% gain
six steps after banking is a different animal from one
that spiked and faded.

A dip add into a position that already banked is a
reload. It buys up to 72% of holdings, shrunk to the
total and per-asset room actually free, and is refused
when that room sizes it under 40%: a small reload pays
the same 0.3% fees for a fraction of the dip it was
meant to buy. Four steps after a reload, if the gain
still holds at least +7%, the bot banks 80% of
holdings. The reload bought the dip to ride the
recovery; once the recovery has had four steps to fail
and has not, most of the reloaded size comes back off
before the next pullback can tax it. Without the
reload bank, the reloaded position rides the recovery
peak fully exposed into whatever pullback follows it.

## Dip re-entry

Bank sales sometimes close a position outright, because
a 20% or 40% sell against a position worth less than
that sells the whole position. The asset then sits flat
with cash idle while its trend may still be intact. Dip
re-entry lets it back in without waiting for a fresh
trend signal: at least two steps after the exit, the
close sits 1.5-3.5% under its 24-candle peak, the
spread is over 0.5%, 16- and 32-candle returns are
positive, breadth holds, and the asset is not the
weakest over 24 candles. The tranche sizes by strength
rank (48/38/30%), shrunk to free room, and keeps a 38%
reserve while any held position sits at least 0.5%
under its own peak, so a re-entry never spends the cash
a held position's reload is about to need. A re-entered
position is a coiled position: the failed-ignition exit
applies to it.

## Exits

A position closes in full when the spread falls under
-0.1%, when the close drops a volatility-scaled
trailing distance (4x volatility, clamped 2-4%) under
its peak, when it drops 3% under the fill, or when 56
candles pass without a 0.2% progress mark. Two further
exits run before the banks:

- Trend-break: at least six candles held, at least
  1.5% given back from the peak, and the spread under
  0.2%. The spread carried the entry; once it fades
  and the peak has already given back 1.5%, the
  position is riding a trend that no longer exists.
- Stale: at least sixteen candles held, under 2%
  gained, and the 8-candle return negative. The entry
  failed to develop; the cash is worth more waiting
  for a fresher signal than riding a flat position to
  the time stop.

After a full exit, re-entry needs the spread to reset
under 0.1% and a 12-candle cooldown, except through dip
re-entry, which carries its own gates. If no trade has
filled by step 250, the bot buys 20% of the
strongest-spread asset under a 0.8% trailing stop so
the entry clears the one-trade prize bar, and tops that
fallback up with a 38% tranche if a real entry signal
fires.

## Ledger mirror

The bot tracks cash and quantities in the replay's
integer units (pBTC, floored values, 9970/10000 fee
keep). Orders fill at the next candle's open; fills for
assets whose lines have not arrived yet are unseen when
later lines of the same step decide. A buy in that
position shrinks until it clears the replay's balance
check under conservative bounds on the unseen fills
(holdings at most 1% of pending notional higher, sell
proceeds at most 2% lower), so the mirror never books a
buy the replay rejected. Duplicate or out-of-order
lines answer hold without touching state; malformed
lines answer hold.

## How the parameters were picked

The starting point was the previous entry (practice
score 1.101837, final 1.111347, drawdown 0.8557%, 13
trades), itself built from a wind-up entry, layered
banks and a dip reload. An in-process replica of the
harness reproduced that score to the last pBTC, and
every candidate below was measured on it before any
code shipped. Candidates were judged on the practice
window and on resampled windows built from it: cold-
start segments, segment reorderings, mirrored and
reversed windows, contiguous sub-windows, and block
bootstraps at 12, 24, 48 and 96 steps, two seed sets.
The 48/96-step blocks and the contiguous windows
preserve the trend structure the bot trades; the
12/24-step shuffles reverse trends at every block
joint and are reported separately.

Measured changes, each against the previous entry:

- Trail 6x to 4x volatility: the practice score is
  unchanged (the rally pullback never reaches the
  tighter trail), and on trend-preserving resampled
  windows the tighter trail wins 14, loses 4. At 3x
  the practice score falls 0.014 and the wins reverse:
  the trail starts firing inside ordinary pullbacks.
  4x sits between the two regimes, and 5x wins fewer
  of the same windows (12-6).
- Trend-break exit (1.5% giveback, spread under 0.2%):
  practice score unchanged; on the same windows it
  adds wins the trail alone misses, because it leaves
  on the spread fading rather than waiting for price
  to travel the full trailing distance.
- Stale exit (16 candles, under 2%, 8-candle return
  negative): practice score unchanged. It wins
  windows where the previous entry rode dead positions
  to the time stop, and loses some where a slow entry
  paused for four hours before developing. Gating it
  on a negative 16- or 32-candle return as well loses
  more wins than it saves.
- Pyramid spread gain 0.3 to 0.15 points: practice
  score unchanged, a small net win on resampled
  windows (13-5 across both seed sets).
- Dip re-entry band held at 1.5% with a two-step gap.
  A looser variant (1.0% band, one-step gap) reaches
  the practice window's late dip, 1.3% under its
  24-candle peak when the readings first agreed, and
  gains +0.0018 of practice score through one extra
  SOL re-entry. It was measured and rejected: the
  extra re-entries it fires lose trend-preserving
  resampled windows, where re-entering one step after
  an exit at a shallower dip buys the joint between
  blocks rather than a dip inside a trend. The
  shipped band gives up that one practice-window
  trade and keeps the resampled edge.
- Timed second bank at six steps and per-asset cap
  74%: both inside the previous entry's measured
  plateaus (five to six steps score within 0.0001;
  cap 71-75% within 0.001), worth +0.0002 together on
  the practice window through a slightly larger reload.
- Fast-start entry: never fires on the practice
  window. On a cold-start window cut from the rally
  continuation it scores 0.9863 against 0.9739,
  because it can enter at candle 17 of the window
  instead of candle 33. Looser bars (16-candle return
  over 1.5%) fire inside the mirrored window's
  downtrend and lose there; the shipped bars do not.

Rejected after measurement: a cycle module that trades
EMA-cross rotations while the main machinery is flat
(it wins the practice window's RAY cycles in-sample
but loses 17 of 22 regime windows out-of-sample; the
cycles it harvests are specific to this window's
block structure), a deceleration bank (sells into the
mid-rally dip the reload then has to buy back),
peak-lock exits at a 2% giveback (they close the
practice window's SOL reload a step before its bank),
a loss brake and an equity-drawdown sizing brake
(both lose more resampled windows than they win),
larger rank shares (52/42/34 wins trend windows and
loses reversal windows in equal measure), and a
second timed bank.

Robustness of the shipped point against the previous
entry, same harness and seeds: practice score 1.102012
against 1.101837 with the drawdown unchanged at
0.8557%, final BTC higher (1.111524 against 1.111347)
and the same 13 trades. Head-to-head over the 22
regime windows (segments, reorderings, mirror,
reversed, contiguous sub-windows): 6 wins, 4 losses,
12 ties, a 60.0% win rate over decisive windows.
Over the 60 block-bootstrap windows at 48/96 steps
across two seed sets: 34 wins, 11 losses, 15 ties
(75.6% decisive). The regime and 48/96-step windows
together are the trend-preserving pool, 82 windows:
40 wins, 15 losses, 27 ties, 72.7% over decisive
windows. Over the 70-window bootstrap (seed set
one): 34 wins, 24 losses, 12 ties (58.6% decisive,
median 0.9965 against 1.0017); over the second seed
set 28-36-6 (43.8% decisive). Across all 140
bootstrap windows: 62-60-18, 50.8% decisive. The
drag in both seed sets is the 12/24-step shuffles
(28 wins against 49 losses across 80 windows), where
trends reverse at block joints every few hours and
the faster exits churn:
leave, re-enter at the joint, leave again, paying
0.3% each way. A longer cooldown after faded exits
was measured against this and rejected: it loses
more 48/96-step windows than it saves in the
shuffles, because re-entries after a faded exit win
when the trend structure survives. The final window
is contiguous, like the regime windows; the shuffled
blocks are the pessimistic bound, and they are stated
here rather than tuned around. The edge, such as it
is, stays concentrated in ignition episodes: in a
final window with no ignition, both bots gather
around 1.0, this one with slightly cheaper exits
when its entries fail.
