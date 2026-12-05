# BTC Ledger bot — "BTC Ledger: Trade 14 Assets, Keep the Most BTC"

A regime-filtered trend-following bot for the make.fun bounty
`u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4` ($50, paper-money sim).

## Entry point

`main.py` — Python 3.13, standard library only, reads candle lines on stdin and
writes one decision per line on stdout. Run: `python3 -P -s main.py` (no arguments).

## Strategy

See [STRATEGY.md](STRATEGY.md). In short: buy 33% of holdings in an asset when it is
above its 16- and 48-bar averages with 16-bar momentum over +1.2% and at least 2 of
the 3 assets agree; sell all when it falls under its 48-bar average or 5% under its
peak. A shadow ledger mirrors the house engine exactly so every size is a true
percent of total holdings.

## Measured result

Kit practice window: score **1.0539 BTC** (final 1.0748 BTC, worst drawdown 1.95%,
3 trades, 0 rejections). See `run-log.md` for the full search log (kept out of the
submitted repository).

## Files

- `main.py` — the bot
- `STRATEGY.md` — how it decides
- `LICENSE` — MIT
