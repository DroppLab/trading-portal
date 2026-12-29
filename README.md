# portal

A personal, noise-free charting page: candles, chosen indicators, a local watchlist. No accounts, no feeds, no ads.

**Live:** https://dropplab.github.io/trading-portal/

## Data
- Crypto: Binance public API (Bybit as a fallback), no key needed. Tickers like `BTCUSDT` or just `BTC`.
- Bybit EU: put `BYBIT:` in front, for example `BYBIT:BTCUSDC`. No key needed. The history of this pair there starts in June 2025; plain `BTCUSDC` comes from Binance and is longer.
- US stocks: [Twelve Data](https://twelvedata.com/register) free key (800 requests a day), pasted into ⚙ Settings. The key stays in your browser's localStorage.

## Features
- Timeframes 15m, 1H, 4H, 1D, 1W, 1M.
- 95 indicators from TradingView's built-in list, with the same names, defaults and formulas: search them in the ƒx menu. The same indicator can be added several times; every one has its own lengths, source, levels, lines and colors (⚙ next to its name). 70 of them were compared with TradingView's own chart on BTCUSDT 1D on 2026-12-29 and agree within 0.2%. Totals that add up from the first candle (OBV, Accumulation/Distribution, PVT, NVI, PVI) have the same shape but another level, because less history is loaded.
- Not included, because the free data does not have it or it needs other symbols: on-chain and fundamental data, open interest, funding, advance/decline, correlation, volume delta. Also not included: Technical Ratings, auto fib and auto trend lines.
- Custom indicators (ƒx): JavaScript scripts that draw lines, histograms and buy/sell arrows, with signal statistics compared to any bar. Statistics on history, not trading advice.
- 1 to 5 screens of the same ticker, each with its own timeframe, indicators and scale (triple-screen style). Click a screen to select it; the toolbar edits the selected screen.
- Strategies on the chart (ƒx menu): the rules of the Telegram bot with a green/red background, LONG/SHORT labels and a table with the current state and the result on the loaded history after fees. A label with "?" means the candle has not closed yet. On the chart: the eye hides and shows the strategy, the gear opens the settings (every length, filter, stop, position size, cost and color), the cross removes it. Settings are kept per screen in the browser; "Bot settings" brings the defaults back. They never change the Telegram bot.
- Trailing stop and take profit in the channel and triangle breakout strategy (⚙ on its table), both off by default. Trailing stop: ATR, percent or new swings; take profit: figure height, stop distance or percent. Each can close the trade, or only be shown: then a dot marks where the level was touched and the trades stay the bot's.
- Smart Money strategy, for BTC on 4H. Long: the 1D structure points up, a wick takes an older 4H swing low and price closes back above it (sweep), then a 4H candle closes above the last swing high (MSS or BOS). The stop stands just behind the sweep, the exit is the opposite structure break. Shorts mirror it with half of the account. It is only on the chart, not in the Telegram bot. For crypto it loads 6,000 candles on 15m, 1H and 4H, because signals are rare. In tests from 2018 the longs earned less than bot system 1, the shorts showed no edge, and other timeframes did not work.
- 16-hour candles for crypto, built from 8-hour ones and counted like in the bot.
- Indicator panes move up and down with the ▲▼ buttons on each pane.
- Timeframe, indicators and number of screens are picked from dropdown menus.
- Drag the line between screens, between the charts and the watchlist, or between panes to resize them. Double-click a line between screens or at the watchlist to reset it. Sizes are saved in the browser, separately for each number of screens.
- Fib retracement, extension, time zones and speed fan have TradingView's levels and colors. Their ⚙ (or a double click) sets every level, its color, the background, reverse, extended lines, and labels; "Save as default" keeps the set for new drawings.
- Price scale: on the `log` scale Fib retracement and trend-based extension count their levels by the logarithm, on the regular one by the price ("Fib levels follow the log scale" in their settings, on by default; TradingView has the same switch, off by default). The other tools and the linear regression channel keep TradingView's geometry on both scales. Indicator and oscillator values do not depend on the scale.
- RSI and Stochastic: a fixed 0 to 100 scale, shaded zones 0-30 and 70-100 and a dashed line at 50. The ⚙ on the pane changes the limits, colors and strength.
- MACD histogram in four colors: green growing, light green shrinking, red falling, light red recovering.
- Arithmetic or logarithmic scale of the price: the `log` button at the bottom right of the price chart.
- Layouts menu: save the screens, timeframes, indicators with their settings and sizes under a name and switch between them. The ticker, watchlist and drawings stay as they are when you switch. A yellow dot means unsaved changes; "Back to the previous view" returns what was on the screen before the last switch.
- Export to file / Import from file (in Layouts) moves everything to another browser or phone, or keeps a backup. The Twelve Data key is not in the file.
- Watchlist saved locally.
- Drawing tools on the left toolbar (a row on phones): the 84 tools of TradingView's menus with its names, order, default colors, levels and settings, plus icons. Lines and channels, pitchforks, Fibonacci and Gann, chart patterns, Elliott waves, cycles, positions and forecasts, volume profiles, anchored VWAP, measuring, brushes, arrows, shapes, text and notes, table.
- Every drawing has settings (double click or ⚙): style, text, coordinates, and the timeframes it shows on; "Save as default" keeps them for new ones. A small bar at the selected drawing changes color, width and line style, locks, copies, moves it to the front or back, or deletes it.
- Toolbar: cursor types and eraser, ruler (Shift + click), zoom, weak or strong magnet (Ctrl switches it while drawing), stay in drawing mode, lock all, hide all, list of drawings, undo and redo. Keys: Alt+T trend line, Alt+H, Alt+J and Alt+V horizontal line, ray and vertical line, Alt+C cross line, Alt+F Fib retracement, Alt+Shift+R rectangle, Ctrl+Z / Ctrl+Y, Ctrl+C / Ctrl+V, arrows move the drawing, Shift keeps 45° or a square.
- Drawings are saved per ticker and show on every timeframe and screen. Volume profiles are counted from smaller candles, so they can differ a little from TradingView. Not included: images and X posts, and drawing on indicator panes.

## BTC signals in Telegram
`signals/` is a separate indicator for BTC/USDC. GitHub Actions runs it after the closes at 00:00, 08:00 and 16:00 UTC; it messages only on a change of position, plus a Monday summary and a report after the last day of each month (`report.py`: result of all accounts together, trades, delays, and a repeat of the month by the rules from a saved snapshot to check that nothing went wrong). A pinned legend in the chat lists the settings of each account. It keeps paper accounts on the `bot-state` branch and has no exchange keys. Statistics on history, not trading advice.

- System 1, daily, long only, 2700 USDC. Long when at least two hold: close above SMA100; EMA20 above EMA100; a close above the 50-day high, until a close below the 25-day low. Otherwise in USDC. Emergency stop 15% below entry.
- System 2, long and short: EMA15 crosses EMA50 up, go long with the whole account; down, go short with half of it. No stop. It runs on 24-hour and 16-hour bars with 1350 USDC each. The 16-hour bars are counted from 1970 without a daily restart, so a chart that restarts bars at midnight can differ. Messages also say whether the weekly EMA20 x EMA50 agrees; this does not change the signals.
- System 3, daily, long and short, 2700 USDC (paper account 4). The last two swing highs and two swing lows (8 candles on each side) give a channel or a triangle, with lines straight on a log scale. A close above the upper line opens a long with the whole account, a close below the lower line a short with half of it. The stop stands at the last swing on the other side, at least 0.5 ATR from entry. A figure is dropped when its lines meet or when it is extended further than its own length.
- Setup: create a bot with [@BotFather](https://t.me/BotFather) and save its token as the repository secret `TELEGRAM_BOT_TOKEN`. Send the bot any message, run the "BTC signals" workflow in `chat-id` mode, and save the number it replies with as `TELEGRAM_CHAT_ID`. Run the workflow once in `run` mode.
- Try it: `python3 signals/bot.py --dry-run`. Tests: `python3 -m unittest discover signals`.

Single static file (`index.html`) using [Lightweight Charts](https://github.com/tradingview/lightweight-charts) 5.0.9.

![resized screens, zones and MACD colors](docs/resize-zones.png)

![strategy](docs/strategy-1d.png)

![channel and triangle breakout](docs/strategy-figures.png)

![trailing stop and take profit](docs/strategy-exits.png)

![smart money](docs/strategy-smc.png)

![desktop](docs/screenshot-desktop.png)

![drawing tools](docs/drawing-tools.png)

![drawing menus](docs/drawing-menus.png)
