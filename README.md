# LW Cycle

TradingView Pine Script reconstruction of Larry Williams' **Williams Cycle Forecast**.

The StockCharts article [Predicting Tomorrow's Price Movements Today](https://articles.stockcharts.com/article/articles-chartwatchers-2023-08-predicting-tomorrows-price-mov-202/) (Karl Montevirgen, 29 August 2023) describes the indicator and its default **66-bar displacement**. It does not publish the formula or name the three cycles. The official StockCharts and TradeStation calculation is proprietary.

`indicators/lw-cycle.pine` follows only the public description:

- Search for short-term cycles in the chart's own bars.
- Keep the three cycles with the highest fit.
- Blend them into one forecast line.
- Draw that line forward by the displacement, default 66.

Sine fitting, detrending, and blend weights are reconstruction choices. They are not the article's formula, and the plotted values will not match the paid StockCharts indicator.

This repository does not publish the script on TradingView. Publishing needs a TradingView account.

## Add it to a chart

1. Open [TradingView](https://www.tradingview.com/) and open a chart.
2. Open the **Pine Editor** at the bottom of the chart.
3. Delete any existing editor text.
4. Paste the full contents of `indicators/lw-cycle.pine`.
5. Click **Save**, then **Add to chart**.
6. Leave room to the right of the last bar so the 66-bar projection is visible. Drag the chart left if the forecast is off-screen.

The script opens in its own pane, as Williams Cycle Forecast (66) does on the article charts. The orange line is the blended cycle. The segment to the right of the last bar is the projection. The table lists the three cycle lengths found on the latest bar.

## Inputs

| Input | Default | Source |
| --- | --- | --- |
| Displacement | 66 | Article and StockCharts help: 66 trading days, or 66 candles, adjustable |
| Source | close | Not specified in the article |
| Cycle search length | 198 | Reconstruction only |
| Minimum cycle length | 8 | Reconstruction only |
| Maximum cycle length | 66 | Reconstruction only |
| Blend | Fit-weighted | Reconstruction only |

Use it on daily or intraday charts, which is the use the article describes. Compare forecast peaks and troughs with price, then look at the projected line. The article treats those turns as approximations, not exact entries or exits.

## What the article does specify

- The forecast is a composite of three short-term cycles.
- Default displacement is 66 bars and can be changed to fit the security.
- Read peaks and troughs, check how price aligns with them, then look ahead.
- A forecast-trend breakout is shown as a late buy example, not as a precise trigger.
- Cycle timing can miss trend direction and still approximate turning points.
