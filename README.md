# u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/DynastyJ5/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/DynastyJ5/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A regime-filtered trend-following bot for the make.fun bounty
`u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4` ($50, paper-money sim).

## Entry point

`main.py` — Python 3.13, standard library only, reads candle lines on stdin and
writes one decision per line on stdout.

## Run it

```sh
python3 -P -s main.py
```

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

---

<sub>Entered on [make.fun](https://make.fun/?ref=5pbajv8k&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
