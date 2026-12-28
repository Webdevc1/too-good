# Too Good

Shows how a backtest fools you. Tune a moving-average strategy on 2012 to 2019, lock it in, then see 2020 to 2026. Made to go with your algo engine.

**To run it:** double-click `Too-Good.html`. Nothing to install.

## What it found on 36 NSE stocks
The best of 435 settings made 15.6% a year in the test years and 5.7% a year afterwards. Holding made 14.6% a year afterwards. Only 5 of 36 beat holding.

## How it is built
Everything is in the one HTML file.

- `test()` is the backtester. It decides at today's close and trades at tomorrow's open.
- `search()` tries every setting.
- `shuffle()` mixes up the daily moves to see what pure luck would score.

Prices: https://github.com/BennyThadikaran/eod2_data, adjusted for splits and bonuses but not dividends. Only companies still trading are included, so holding looks better than it was. For learning, not advice.
