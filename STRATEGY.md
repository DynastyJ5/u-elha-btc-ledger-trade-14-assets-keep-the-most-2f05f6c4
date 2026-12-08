# Strategy: regime-filtered trend following

## How the bot decides

The bot starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on
15-minute candles. It keeps a shadow ledger that mirrors the house engine exactly
(integer pBTC math, fills at the next candle's open, 0.3% fee, pending-order
reservations), so it knows its total holdings E at every decision and sizes every buy
as a percent of E.

Per asset, it buys 50% of total holdings when ALL of these hold:

1. the close is above its 16-bar simple moving average,
2. the close is above its 48-bar simple moving average,
3. its 16-bar (4-hour) momentum is above +1.2%,
4. at least 2 of the 3 assets show the same momentum (the market agrees; a lone
   asset spiking is usually noise).

Two assets at 50% each fill the book, so the third asset is only bought with cash
freed by a stop-out. It sells 100% of an asset when the close falls back under its
48-bar average, or 5% under its peak since entry — 2.5% once the rally is under way
(from step 240): a pullback that deep usually means rotation, so the freed cash goes
to the next asset whose momentum confirms. After step 224 (16 hours left) the
market filter relaxes to 1 asset, so the entry is never left with zero trades.

It never buys on a single candle's direction alone: the one-candle momentum baseline
churns 440 trades and scores 0.62 on the practice window, mostly fees.

## Why this shape

The score is final BTC x (1 - worst drawdown), so a trade must earn more than it
risks in drawdown, and every fill costs 0.3%. Trading rarely, only when the whole
market trends, keeps fees small (4 trades on the practice window) and keeps the
drawdown shallow (2.09%). Buying 50% per asset instead of 33% concentrates the book
in the first two assets whose momentum confirms — on the practice window that is RAY
then ETH, skipping SOL, the laggard (+7.1% vs +9.5–9.9%) — and the tighter 2.5% late
stop rotates out of a pulling-back asset into the next one: RAY sold at step 255
after a 3.4% pullback from its peak, SOL bought at step 257 with the freed cash. In
a flat market the bot sits in BTC; in a falling market (time-reversed practice
window) it scores 1.0033, i.e. it protects capital instead of chasing a downtrend.

## Measured results (kit practice window, 2026-12-01T00:15Z to 2026-12-04T00:00Z)

- Score: 1.0598 BTC (final 1.0824 BTC, worst drawdown 2.09%, 4 trades, 0 rejections)
- First half (flat market): 1.0000, no trades
- Second half (rally): 1.0454
- Time-reversed window (falling market): 1.0033
- Baselines on the same window: hold 1.0000 (0 trades, not prize-eligible),
  one-candle momentum 0.6209, buy-and-hold ETH 1.0689 (no protection if the final
  window falls instead of rising)
- Previous version (33% buys, 5% stop only): score 1.0539, final 1.0748, drawdown
  1.95%, 3 trades. The 50% sizing adds 0.0023; the 2.5% late stop adds 0.0036.

## Risks

- The final window (2026-12-11 to 2026-12-14) is a different 72 hours. If no asset
  trends, the bot may trade little or only in the last 16 hours; the fallback
  guarantees at least a chance of one trade.
- The 48-bar average lags a fast reversal by up to 12 hours; the 5% trailing stop
  is the faster exit.
- All arithmetic is integer, with no randomness, clock or network, so the two
  grading runs agree line for line.
