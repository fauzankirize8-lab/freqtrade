# ![freqtrade](https://raw.githubusercontent.com/freqtrade/freqtrade/develop/docs/assets/freqtrade_poweredby.svg)

[![Freqtrade CI](https://github.com/freqtrade/freqtrade/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/freqtrade/freqtrade/actions/workflows/ci.yml)
[![DOI](https://joss.theoj.org/papers/10.21105/joss.04864/status.svg)](https://doi.org/10.21105/joss.04864)
[![codecov](https://codecov.io/gh/freqtrade/freqtrade/branch/develop/graph/badge.svg?token=AD5BG3ATKI)](https://codecov.io/gh/freqtrade/freqtrade)
[![Documentation](https://readthedocs.org/projects/freqtrade/badge/)](https://www.freqtrade.io)
[![Discord Server](https://img.shields.io/badge/Freqtrade_Discord-4E4E4E?logo=discord)](https://discord.gg/p7nuUNVfP7)

Freqtrade is a free and open source crypto trading bot written in Python. It is designed to support all major exchanges and be controlled via Telegram or webUI. It contains backtesting, plotting and money management tools as well as strategy optimization by machine learning.

![freqtrade](https://raw.githubusercontent.com/freqtrade/freqtrade/develop/docs/assets/freqtrade-screenshot.png)

## Disclaimer

This software is for educational purposes only. Do not risk money which
you are afraid to lose. USE THE SOFTWARE AT YOUR OWN RISK. THE AUTHORS
AND ALL AFFILIATES ASSUME NO RESPONSIBILITY FOR YOUR TRADING RESULTS.

Always start by running a trading bot in Dry-Run and do not engage money
before you understand how it works and what profit/loss you should
expect.

We strongly recommend you to have coding and Python knowledge. Do not
hesitate to read the source code and understand the mechanism of this bot.

## Supported Exchange marketplaces

Please read the [exchange-specific notes](https://www.freqtrade.io/en/stable/exchanges/) to learn about special configurations that maybe needed for each exchange.

### Supported Spot Exchanges

- [X] [Binance](https://www.binance.com/)
- [X] [BingX](https://bingx.com/invite/0EM9RX)
- [X] [Bitget](https://www.bitget.com/)
- [X] [Bybit EU](https://bybit.eu/)
- [X] [Bybit](https://bybit.com/)
- [X] [Gate EU](https://www.gate.com/en-eu)
- [X] [Gate](https://www.gate.com/ref/6266643)
- [X] [HTX](https://www.htx.com/)
- [X] [Hyperliquid](https://hyperliquid.xyz/) (A decentralized exchange, or DEX)
- [X] [Kraken](https://kraken.com/)
- [X] [MyOKX](https://okx.com/) (OKX EEA)
- [X] [OKX](https://okx.com/)
- [ ] [potentially many others](https://github.com/ccxt/ccxt/). _(We cannot guarantee they will work)_

### Supported Futures Exchanges

- [X] [Binance](https://www.binance.com/)
- [X] [Bitget](https://www.bitget.com/)
- [X] [Bybit](https://bybit.com/)
- [X] [Gate](https://www.gate.com/ref/6266643)
- [X] [Hyperliquid](https://hyperliquid.xyz/) (A decentralized exchange, or DEX)
- [X] [Kraken](https://www.kraken.com/features/futures)
- [X] [OKX](https://okx.com/)

Please make sure to read the [exchange specific notes](https://www.freqtrade.io/en/stable/exchanges/), as well as the [trading with leverage](https://www.freqtrade.io/en/stable/leverage/) documentation before diving in.

### Community tested

Exchanges confirmed working by the community:

- [X] [Bitvavo](https://bitvavo.com/)
- [X] [Kucoin](https://www.kucoin.com/)

## Documentation

We invite you to read the bot documentation to ensure you understand how the bot is working.

Please find the complete documentation on the [freqtrade website](https://www.freqtrade.io).

## Features

- [x] **Based on Python 3.12+**: For botting on any operating system - Windows, macOS and Linux.
- [x] **Persistence**: Persistence is achieved through sqlite.
- [x] **Dry-run**: Run the bot without paying money.
- [x] **Backtesting**: Run a simulation of your buy/sell strategy.
- [x] **Strategy Optimization by machine learning**: Use machine learning to optimize your buy/sell strategy parameters with real exchange data.
- [X] **Adaptive prediction modeling**: Build a smart strategy with FreqAI that self-trains to the market via adaptive machine learning methods. [Learn more](https://www.freqtrade.io/en/stable/freqai/)
- [x] **Whitelist crypto-currencies**: Select which crypto-currency you want to trade or use dynamic whitelists.
- [x] **Blacklist crypto-currencies**: Select which crypto-currency you want to avoid.
- [x] **Builtin WebUI**: Builtin web UI to manage your bot.
- [x] **Manageable via Telegram**: Manage the bot with Telegram.
- [x] **Display profit/loss in fiat**: Display your profit/loss in fiat currency.
- [x] **Performance status report**: Provide a performance status of your current trades.

## Quick start

Please refer to the [Docker Quickstart documentation](https://www.freqtrade.io/en/stable/docker_quickstart/) on how to get started quickly.

For further (native) installation methods, please refer to the [Installation documentation page](https://www.freqtrade.io/en/stable/installation/).

## Basic Usage

### Bot commands

```
usage: freqtrade [-h] [-V]
                 {trade,create-userdir,new-config,show-config,new-strategy,download-data,convert-data,convert-trade-data,trades-to-ohlcv,list-data,backtesting,backtesting-show,backtesting-analysis,edge,hyperopt,hyperopt-list,hyperopt-show,list-exchanges,list-markets,list-pairs,list-strategies,list-hyperoptloss,list-freqaimodels,list-timeframes,show-trades,test-pairlist,convert-db,install-ui,plot-dataframe,plot-profit,webserver,strategy-updater,lookahead-analysis,recursive-analysis}
                 ...

Free, open source crypto trading bot

positional arguments:
  {trade,create-userdir,new-config,show-config,new-strategy,download-data,convert-data,convert-trade-data,trades-to-ohlcv,list-data,backtesting,backtesting-show,backtesting-analysis,edge,hyperopt,hyperopt-list,hyperopt-show,list-exchanges,list-markets,list-pairs,list-strategies,list-hyperoptloss,list-freqaimodels,list-timeframes,show-trades,test-pairlist,convert-db,install-ui,plot-dataframe,plot-profit,webserver,strategy-updater,lookahead-analysis,recursive-analysis}
    trade               Trade module.
    create-userdir      Create user-data directory.
    new-config          Create new config
    show-config         Show resolved config
    new-strategy        Create new strategy
    download-data       Download backtesting data.
    convert-data        Convert candle (OHLCV) data from one format to
                        another.
    convert-trade-data  Convert trade data from one format to another.
    trades-to-ohlcv     Convert trade data to OHLCV data.
    list-data           List downloaded data.
    backtesting         Backtesting module.
    backtesting-show    Show past Backtest results
    backtesting-analysis
                        Backtest Analysis module.
    hyperopt            Hyperopt module.
    hyperopt-list       List Hyperopt results
    hyperopt-show       Show details of Hyperopt results
    list-exchanges      Print available exchanges.
    list-markets        Print markets on exchange.
    list-pairs          Print pairs on exchange.
    list-strategies     Print available strategies.
    list-hyperoptloss   Print available hyperopt loss functions.
    list-freqaimodels   Print available freqAI models.
    list-timeframes     Print available timeframes for the exchange.
    show-trades         Show trades.
    test-pairlist       Test your pairlist configuration.
    convert-db          Migrate database to different system
    install-ui          Install FreqUI
    plot-dataframe      Plot candles with indicators.
    plot-profit         Generate plot showing profits.
    webserver           Webserver module.
    strategy-updater    updates outdated strategy files to the current version
    lookahead-analysis  Check for potential look ahead bias.
    recursive-analysis  Check for potential recursive formula issue.

options:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
```

### Telegram RPC commands

Telegram is not mandatory. However, this is a great way to control your bot. More details and the full command list on the [documentation](https://www.freqtrade.io/en/stable/telegram-usage/)

- `/start`: Starts the trader.
- `/stop`: Stops the trader.
- `/stopentry`: Stop entering new trades.
- `/status <trade_id>|[table]`: Lists all or specific open trades.
- `/profit [<n>]`: Lists cumulative profit from all finished trades, over the last n days.
- `/profit_long [<n>]`: Lists cumulative profit from all finished long trades, over the last n days.
- `/profit_short [<n>]`: Lists cumulative profit from all finished short trades, over the last n days.
- `/forceexit <trade_id>|all`: Instantly exits the given trade (Ignoring `minimum_roi`).
- `/fx <trade_id>|all`: Alias to `/forceexit`
- `/performance`: Show performance of each finished trade grouped by pair
- `/balance`: Show account balance per currency.
- `/daily <n>`: Shows profit or loss per day, over the last n days.
- `/help`: Show help message.
- `/version`: Show version.


## Development branches

The project is currently setup in two main branches:

- `develop` - This branch has often new features, but might also contain breaking changes. We try hard to keep this branch as stable as possible.
- `stable` - This branch contains the latest stable release. This branch is generally well tested.
- `feat/*` - These are feature branches, which are being worked on heavily. Please don't use these unless you want to test a specific feature.

## Support

### Help / Discord

For any questions not covered by the documentation or for further information about the bot, or to simply engage with like-minded individuals, we encourage you to join the Freqtrade [discord server](https://discord.gg/p7nuUNVfP7).

### [Bugs / Issues](https://github.com/freqtrade/freqtrade/issues?q=is%3Aissue)

If you discover a bug in the bot, please
[search the issue tracker](https://github.com/freqtrade/freqtrade/issues?q=is%3Aissue)
first. If it hasn't been reported, please
[create a new issue](https://github.com/freqtrade/freqtrade/issues/new/choose) and
ensure you follow the template guide so that the team can assist you as
quickly as possible.

For every [issue](https://github.com/freqtrade/freqtrade/issues/new/choose) created, kindly follow up and mark satisfaction or reminder to close issue when equilibrium ground is reached.

--Maintain github's [community policy](https://docs.github.com/en/site-policy/github-terms/github-community-code-of-conduct)--

### [Feature Requests](https://github.com/freqtrade/freqtrade/labels/enhancement)

Have you a great idea to improve the bot you want to share? Please,
first search if this feature was not [already discussed](https://github.com/freqtrade/freqtrade/labels/enhancement).
If it hasn't been requested, please
[create a new request](https://github.com/freqtrade/freqtrade/issues/new/choose)
and ensure you follow the template guide so that it does not get lost
in the bug reports.

### [Pull Requests](https://github.com/freqtrade/freqtrade/pulls)

Feel like the bot is missing a feature? We welcome your pull requests!

Please read the
[Contributing document](https://github.com/freqtrade/freqtrade/blob/develop/CONTRIBUTING.md)
to understand the requirements before sending your pull-requests.

Coding is not a necessity to contribute - maybe start with improving the documentation?
Issues labeled [good first issue](https://github.com/freqtrade/freqtrade/labels/good%20first%20issue) can be good first contributions, and will help get you familiar with the codebase.

**Note** before starting any major new feature work, *please open an issue describing what you are planning to do* or talk to us on [discord](https://discord.gg/p7nuUNVfP7) (please use the #dev channel for this). This will ensure that interested parties can give valuable feedback on the feature, and let others know that you are working on it.

**Important:** Always create your PR against the `develop` branch, not `stable`.

## Requirements

### Up-to-date clock

The clock must be accurate, synchronized to a NTP server very frequently to avoid problems with communication to the exchanges.

### Minimum hardware required

To run this bot we recommend you a cloud instance with a minimum of:

- Minimal (advised) system requirements: 2GB RAM, 1GB disk space, 2vCPU

### Software requirements

- [Python >= 3.12](http://docs.python-guide.org/en/latest/starting/installation/)
- [pip](https://pip.pypa.io/en/stable/installing/)
- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [TA-Lib](https://ta-lib.github.io/ta-lib-python/)
- [virtualenv](https://virtualenv.pypa.io/en/stable/how-to/install.html) (Recommended)
- [Docker](https://www.docker.com/products/docker) (Recommended)//@version=6
// ============================================================
// EH RO BO BEST - FINAL MASTER - FULL ROBOT
// By Fauzan Kirize - EH RO BO FC
// Broker: Exness MT5 - Server: Exness-MT5Real30
// Login: Kirizefauzan
// Password: NEVER put in code
// For Education Only - Test on Demo First
// ============================================================
strategy("EH RO BO BEST - FINAL MASTER", overlay=true, initial_capital=10000, default_qty_type=strategy.percent_of_equity, default_qty_value=1, commission_type=strategy.commission.percent, commission_value=0.02, shorttitle="EH RO BO MASTER", calc_on_every_tick=false, max_bars_back=500)

// ========== 1. SETTINGS ==========
useReverse = input.bool(true, "1. REVERSE ON")
useNonRepaint = input.bool(true, "2. NON-REPAINT ON")
minScore = input.int(70, "3. MIN SCORE", minval=50, maxval=90)
useSession = input.bool(true, "4. USE SESSION FILTER")
sessionStart = input.int(7, "Session Start Hour GMT", minval=0, maxval=23)
sessionEnd = input.int(20, "Session End Hour GMT", minval=0, maxval=23)
useDealingRange = input.bool(true, "5. USE DEALING RANGE")
useVolume = input.bool(true, "6. USE VOLUME FILTER")
useHS = input.bool(true, "7. USE HEAD & SHOULDERS")
useOBFVG = input.bool(true, "8. USE ORDER BLOCK + FVG")
atrMultSL = input.float(1.5, "9. ATR SL Multiplier", step=0.1)
atrMultTP = input.float(3.0, "10. ATR TP Multiplier", step=0.1)
showLabels = input.bool(true, "11. SHOW LABELS")

// ========== 2. INDICATORS ==========
ema8 = ta.ema(close, 8)
ema12 = ta.ema(close, 12)
ema20 = ta.ema(close, 20)
ema50 = ta.ema(close, 50)
atrVal = ta.atr(14)
volAvg = ta.sma(volume, 20)
rsiVal = ta.rsi(close, 14)
barConfirmed = barstate.isconfirmed or not useNonRepaint

// ========== 3. SESSION ==========
inSession = not useSession or (hour >= sessionStart and hour < sessionEnd)

// ========== 4. DUAL PHASE TREND ==========
macroUp = ema20 > ema50
macroDown = ema20 < ema50
microUp = ema8 > ema12
microDown = ema8 < ema12
trendUp = macroUp and microUp
trendDown = macroDown and microDown

// ========== 5. DEALING RANGE ==========
look = 50
hiRange = ta.highest(high, look)
loRange = ta.lowest(low, look)
eqRange = loRange + (hiRange - loRange) * 0.5
inDiscount = close < eqRange
inPremium = close > eqRange
rangeOKBuy = not useDealingRange or inDiscount
rangeOKSell = not useDealingRange or inPremium

// ========== 6. VOLUME ==========
volStrong = not useVolume or volume > volAvg * 1.2

// ========== 7. BOS / MSS ==========
swingHi = ta.highest(high, 10)
swingLo = ta.lowest(low, 10)
bosUp = close > swingHi[1]
bosDown = close < swingLo[1]

// ========== 8. HEAD & SHOULDERS ==========
hsBullish = useHS and not na(ta.pivotlow(low, 5, 5)) and close > ta.highest(high, 10)[1]
hsBearish = useHS and not na(ta.pivothigh(high, 5, 5)) and close < ta.lowest(low, 10)[1]

// ========== 9. ORDER BLOCK + FVG ==========
bullOB = low[2] < low[1] and close > open[1] and close > high[1]
bearOB = high[2] > high[1] and close < open[1] and close < low[1]
bullFVG = low > high[2]
bearFVG = high < low[2]
obFvgBuy = not useOBFVG or bullOB or bullFVG
obFvgSell = not useOBFVG or bearOB or bearFVG

// ========== 10. SCORE 0-100 ==========
scoreBuy = 0
scoreBuy := scoreBuy + (trendUp ? 25 : 0)
scoreBuy := scoreBuy + (rangeOKBuy ? 20 : 0)
scoreBuy := scoreBuy + (volStrong ? 15 : 0)
scoreBuy := scoreBuy + (bosUp ? 15 : 0)
scoreBuy := scoreBuy + (obFvgBuy ? 15 : 0)
scoreBuy := scoreBuy + (rsiVal < 70 ? 10 : 0)

scoreSell = 0
scoreSell := scoreSell + (trendDown ? 25 : 0)
scoreSell := scoreSell + (rangeOKSell ? 20 : 0)
scoreSell := scoreSell + (volStrong ? 15 : 0)
scoreSell := scoreSell + (bosDown ? 15 : 0)
scoreSell := scoreSell + (obFvgSell ? 15 : 0)
scoreSell := scoreSell + (rsiVal > 30 ? 10 : 0)

// ========== 11. SIGNALS ==========
buySignal = barConfirmed and inSession and trendUp and rangeOKBuy and volStrong and scoreBuy >= minScore and (bosUp or obFvgBuy)
sellSignal = barConfirmed and inSession and trendDown and rangeOKSell and volStrong and scoreSell >= minScore and (bosDown or obFvgSell)

// ========== 12. ATR SL / TP ==========
longSL = close - atrVal * atrMultSL
longTP = close + atrVal * atrMultTP
shortSL = close + atrVal * atrMultSL
shortTP = close - atrVal * atrMultTP

// ========== 13. EXECUTION + REVERSE ==========
if buySignal
    if useReverse and strategy.position_size < 0
        strategy.close("SELL", comment="REVERSE")
    strategy.entry("BUY", strategy.long, comment="BUY")
    strategy.exit("BUY EXIT", "BUY", stop=longSL, limit=longTP)

if sellSignal
    if useReverse and strategy.position_size > 0
        strategy.close("BUY", comment="REVERSE")
    strategy.entry("SELL", strategy.short, comment="SELL")
    strategy.exit("SELL EXIT", "SELL", stop=shortSL, limit=shortTP)

// ========== 14. PLOTS ==========
plot(ema8, "EMA 8", color=color.new(color.aqua, 0), linewidth=1)
plot(ema12, "EMA 12", color=color.new(color.orange, 0), linewidth=1)
plot(ema20, "EMA 20", color=color.new(color.blue, 0), linewidth=2)
plot(ema50, "EMA 50", color=color.new(color.red, 0), linewidth=2)
plot(eqRange, "Equilibrium 50%", color=color.new(color.gray, 50), style=plot.style_linebr)
plotshape(showLabels and buySignal, "BUY", shape.labelup, location.belowbar, color.new(color.green, 0), text="BUY", textcolor=color.white, size=size.small)
plotshape(showLabels and sellSignal, "SELL", shape.labeldown, location.abovebar, color.new(color.red, 0), text="SELL", textcolor=color.white, size=size.small)
bgcolor(inDiscount ? color.new(color.green, 92) : inPremium ? color.new(color.red, 92) : na, title="Discount/Premium Zone")
