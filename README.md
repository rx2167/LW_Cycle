# LW Cycle

TradingView Pine Script reconstructions of Larry Williams tools. Scripts live in `indicators/`. This repository does not publish them on TradingView. Publishing needs a TradingView account.

## Williams Cycle Forecast

TradingView Pine Script reconstruction of Larry Williams' **Williams Cycle Forecast**.

The StockCharts article [Predicting Tomorrow's Price Movements Today](https://articles.stockcharts.com/article/articles-chartwatchers-2023-08-predicting-tomorrows-price-mov-202/) (Karl Montevirgen, 29 August 2023) describes the indicator and its default **66-bar displacement**. It does not publish the formula or name the three cycles. The official StockCharts and TradeStation calculation is proprietary.

`indicators/lw-cycle.pine` follows only the public description:

- Search for short-term cycles in the chart's own bars.
- Keep the three cycles with the highest fit.
- Blend them into one forecast line.
- Draw that line forward by the displacement, default 66.

Sine fitting, detrending, and blend weights are reconstruction choices. They are not the article's formula, and the plotted values will not match the paid StockCharts indicator.

### Add the cycle script to a chart

1. Open [TradingView](https://www.tradingview.com/) and open a chart.
2. Open the **Pine Editor** at the bottom of the chart.
3. Delete any existing editor text.
4. Paste the full contents of `indicators/lw-cycle.pine`.
5. Click **Save**, then **Add to chart**.
6. Leave room to the right of the last bar so the 66-bar projection is visible. Drag the chart left if the forecast is off-screen.

The script opens in its own pane, as Williams Cycle Forecast (66) does on the article charts. The orange line is the blended cycle. The segment to the right of the last bar is the projection. The table lists the three cycle lengths found on the latest bar.

### Cycle inputs

| Input | Default | Source |
| --- | --- | --- |
| Displacement | 66 | Article and StockCharts help: 66 trading days, or 66 candles, adjustable |
| Source | close | Not specified in the article |
| Cycle search length | 198 | Reconstruction only |
| Minimum cycle length | 8 | Reconstruction only |
| Maximum cycle length | 66 | Reconstruction only |
| Blend | Fit-weighted | Reconstruction only |

Use it on daily or intraday charts, which is the use the article describes. Compare forecast peaks and troughs with price, then look at the projected line. The article treats those turns as approximations, not exact entries or exits.

### What the cycle article does specify

- The forecast is a composite of three short-term cycles.
- Default displacement is 66 bars and can be changed to fit the security.
- Read peaks and troughs, check how price aligns with them, then look ahead.
- A forecast-trend breakout is shown as a late buy example, not as a precise trigger.
- Cycle timing can miss trend direction and still approximate turning points.

## Crowd Sentiment Index

TradingView Pine Script reconstruction of the sentiment method in [Trading Against the Crowd with the Williams Sentiment Index](https://articles.stockcharts.com/article/articles-chartwatchers-2023-08-trading-against-the-crowd-with-823/) (Karl Montevirgen, 1 September 2023).

The article says the Williams Sentiment Index measures what financial analysts and advisors say about a given market. It cites Jim Sibbet's method of counting the percentage of bullish newsletters. The reading is contrarian:

- A cross above the blue line is exceedingly bullish. That is a sell signal.
- A cross below the red line is exceedingly bearish. That is a buy signal.
- The index is designed for weekly and daily charts.
- Context is king. Do not fade a strong uptrend just because sentiment is ultra-bullish. Wait for price to confirm a reversal. In an uptrend, wait for the trend to break down before selling.

The article does not publish the formula, the advisor list, or the threshold numbers. The article charts and StockCharts help show the blue line at 75 and the red line at 25. StockCharts Version 11 is more responsive than the original advisor percent. That formula is proprietary. `indicators/crowd-sentiment-index.pine` does not invent those weights.

### Add the crowd sentiment script to a chart

1. Open [TradingView](https://www.tradingview.com/) and open a chart. Daily or weekly is the use the article describes.
2. Open the **Pine Editor** at the bottom of the chart.
3. Delete any existing editor text.
4. Paste the full contents of `indicators/crowd-sentiment-index.pine`.
5. Click **Save**, then **Add to chart**.

The script opens in its own pane. The green line is the bullish percent. The blue line is the bullish threshold, default 75. The red line is the bearish threshold, default 25. A Sell label marks a cross above the blue line. A Buy label marks a cross below the red line. The table shows the reading, the zone, the latest signal, and the price-context note.

An extreme is a setup. The article says to wait for confirmation of a reversal, and not to treat every ultra-bullish reading as a short if price is still in a strong uptrend.

### Crowd sentiment inputs

| Input | Default | Source |
| --- | --- | --- |
| Bullish percent symbol | AAII:BULLISH | Reconstruction proxy. The article's per-stock advisor survey is not on TradingView. |
| Bearish percent symbol | AAII:BEARISH | Table companion only. Not blended into the index. |
| Survey timeframe | W | Public crowd surveys used here are weekly |
| Blue line | 75 | Article charts and StockCharts help. The article text does not print the number. |
| Red line | 25 | Article charts and StockCharts help. The article text does not print the number. |
| Context average length | 20 | Reconstruction only. The article does not name the average. |
| Confirmation window | 10 bars | Reconstruction only. The article does not name the window. |

`AAII:BULLISH` is the weekly percent of individual investors bullish on the US stock market. It is not Williams' advisor count, and it is not specific to the chart symbol. Point the bullish percent symbol at another 0-100 series if you have one, including a Williams or advisor feed.

AAII bullish readings usually sit well inside 25 to 75. From 5 August 2026 through 23 December 2026 the published AAII bullish percent ranged from 28.8 to 42.7, so the default 75 and 25 crosses may not print on that proxy. The plotted line will not match the StockCharts charts of CSCO or BAC.

### What the crowd article does specify

- Measure what analysts and advisors say, in the tradition of the percent of bullish newsletters.
- Cross above the blue line: exceedingly bullish, sell signal.
- Cross below the red line: exceedingly bearish, buy signal.
- Use weekly or daily charts.
- Read extremes in context with price. Wait for a reversal. In an uptrend, wait for the trend to break down before selling.
