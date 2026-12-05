# Strategy: regime-filtered trend following

## How the bot decides

The bot starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on
15-minute candles. It keeps a shadow ledger that mirrors the house engine exactly
(integer pBTC math, fills at the next candle's open, 0.3% fee, pending-order
reservations), so it knows its total holdings E at every decision and sizes every buy
as a percent of E.

Per asset, it buys 33% of total holdings when ALL of these hold:

1. the close is above its 16-bar simple moving average,
2. the close is above its 48-bar simple moving average,
3. its 16-bar (4-hour) momentum is above +1.2%,
4. at least 2 of the 3 assets show the same momentum (the market agrees; a lone
   asset spiking is usually noise).

It sells 100% of an asset when the close falls back under its 48-bar average, or
5% under its peak since entry (trailing stop). After step 224 (16 hours left) the
market filter relaxes to 1 asset, so the entry is never left with zero trades.

It never buys on a single candle's direction alone: the one-candle momentum baseline
churns 440 trades and scores 0.62 on the practice window, mostly fees.

## Why this shape

The score is final BTC x (1 - worst drawdown), so a trade must earn more than it
risks in drawdown, and every fill costs 0.3%. Trading rarely, only when the whole
market trends, keeps fees tiny (3 trades on the practice window) and keeps the
drawdown shallow (1.95%). In a flat market the bot sits in BTC; in a falling market
(time-reversed practice window) it scores 0.9989, i.e. it protects capital instead of
chasing a downtrend.

## Measured results (kit practice window, 2026-12-01T00:15Z to 2026-12-04T00:00Z)

- Score: 1.0539 BTC (final 1.0748 BTC, worst drawdown 1.95%, 3 trades, 0 rejections)
- First half (flat market): 1.0000, no trades
- Second half (rally): 1.0498
- Time-reversed window (falling market): 0.9989
- Baselines on the same window: hold 1.0000 (0 trades, not prize-eligible),
  one-candle momentum 0.6209, buy-and-hold ETH 1.0689 (no protection if the final
  window falls instead of rising)

## Risks

- The final window (2026-12-11 to 2026-12-14) is a different 72 hours. If no asset
  trends, the bot may trade little or only in the last 16 hours; the fallback
  guarantees at least a chance of one trade.
- The 48-bar average lags a fast reversal by up to 12 hours; the 5% trailing stop
  is the faster exit.
- All arithmetic is integer, with no randomness, clock or network, so the two
  grading runs agree line for line.
