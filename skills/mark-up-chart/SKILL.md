---
name: mark-up-chart
description: Full Wyckoff (HTF) + ICT-style intraday (15m) mark-up of the current chart — macro structure levels, demand/supply POI zones, an entry alert, and a trade-setup text box with R:R. Trigger phrase — "MARK UP THIS CHART".
---

# Mark Up This Chart

Runs the exact multi-step chart mark-up workflow, end to end, without stopping for confirmation between steps. Only pause if a tool call genuinely fails (e.g. CDP disconnected — relaunch with `tv_launch` and retry).

Use whatever symbol/timeframe is already active on the chart via `chart_get_state` unless the user names a different one.

## Step 1 — HTF Wyckoff structure (Daily)

1. `chart_set_timeframe` → `D`
2. `data_get_ohlcv` with `count: 180` (or more if the user wants deeper history)
3. Identify from the bars:
   - Overall swing highs/lows (local extrema) → macro top(s) and low(s)
   - Whether the most recent major high is a **lower high** vs. the prior major high (marks distribution, not a healthy pullback)
   - The most recent **Selling Climax (SC)** or **Buying Climax (BC)** — the low/high of the terminal move, doesn't need to be the single highest-volume bar, just the price extreme that starts the reversal
   - **Automatic Rally (AR)** / **Automatic Reaction** — the swing immediately after SC/BC
   - **Secondary Test(s) (ST)** — pullbacks that hold higher-than-SC lows (or lower-than-BC highs) on *diminishing* volume
   - **Sign of Strength (SOS)** / **Sign of Weakness (SOW)** — the breakout beyond the AR that confirms direction
   - **Last Point of Support (LPS)** / **Last Point of Supply (LPSY)** — the pullback into the breakout zone that either holds (continuation) or fails (reversal)
4. Draw every level as a `horizontal_line` via `draw_shape`, each with a distinct `linecolor` and a `text` label naming the event and date, e.g. `"SC 57735 (Jul1)"`. Convention used previously:
   - Macro tops/lows (context only): grey `#787B86`, dashed (`linestyle: 2`)
   - SC / bearish liquidity: red `#FF1744` or `#B71C1C`
   - AR: blue `#42A5F5`, dashed
   - ST: orange `#FFA726`, dashed
   - SOS/SOW: green `#00C853`
   - LPS/LPSY: blue `#2962FF`
5. Zoom out to see the whole structure in one shot: click the `6M` (or appropriate) button inside the **bottom** date-range tab bar — not the resolution dropdown in the top toolbar, they share label text. Use `ui_evaluate` scoped to a container matched by `[data-name="date-ranges-tabs"]` (or `[class*="range-switcher"]`) to avoid clicking the wrong one. Re-set `chart_set_timeframe` to `D` afterward if the zoom auto-switched resolution.
6. `capture_screenshot` to confirm placement, adjust if labels overlap.

## Step 2 — Intraday POI zones (15m)

1. `chart_set_timeframe` → `15`
2. `data_get_ohlcv` with `count: 200` (~2 days of 15m bars)
3. Detect swing structure (window ~3 bars) to confirm the intraday trend direction agrees with the HTF bias from Step 1. If it conflicts, say so explicitly rather than forcing a setup.
4. Detect unfilled **Fair Value Gaps** (3-candle imbalance: `bar1.high < bar3.low` = bullish FVG, `bar1.low > bar3.high` = bearish FVG) that haven't been re-entered by a later bar. These are the POI zones.
5. Pick:
   - 1–2 **demand POI zones** (bullish FVGs) below current price if HTF bias is bullish — nearest one is the primary entry zone, a deeper one as backup
   - 1 **supply POI zone** (bearish FVG) above price as the first reaction/target zone
   (Mirror this for a bearish HTF bias: supply zones for shorts, demand zone as target.)
6. Draw each as a `rectangle` via `draw_shape` (`point`/`point2` spanning the FVG's price range, time from its origin bar out to a few hours in the future so it's visible ahead of price):
   - Demand zones: green/teal fill `rgba(0,200,83,0.15)` or `rgba(0,150,136,0.15)`, matching `linecolor`
   - Supply zones: red fill `rgba(255,23,68,0.15)`, red `linecolor`
7. Draw trigger/invalidation `horizontal_line`s:
   - Immediate swing low/high nearest current price — the liquidity **sweep trigger**, orange dashed
   - The swing point whose break would flip the intraday structure — **structure invalidation**, red solid
   - Next liquidity pool behind that (prior session low/high) — grey dotted
8. Re-zoom to a shorter window (`1D` button in the same bottom range-tab bar) and confirm `chart_set_timeframe` is still `15` — the range click can bump it to `1m` or `2h`. Reset if needed.
9. `capture_screenshot` to confirm.

## Step 3 — Entry alert + highlight

1. Pick the primary (nearest/shallowest) demand or supply POI as the entry zone.
2. `alert_create` with `condition: crossing` at the boundary of that zone closest to current price, and a `message` that states the zone and reminds to confirm the sweep + CHoCH before acting on it — the alert firing is not the entry signal by itself.
3. Draw a second, bolder `rectangle` directly over that same zone to visually distinguish it: gold fill `rgba(255,215,0,0.25)`, gold `linecolor: #FFD700`, `linewidth: 3`, text `"ENTRY ZONE (alert set)"`.

## Step 4 — Trade summary text box

1. Compute:
   - **Entry**: midpoint (or near edge) of the entry POI
   - **Stop**: just beyond the structure-invalidation line from Step 2, with a small buffer
   - **TP1**: the opposing intraday POI (supply zone if long, demand if short) — label as partial/scale-out, its R:R is usually small
   - **TP2**: the nearest HTF Wyckoff level from Step 1 that sits beyond TP1 (e.g. the AR high or a recent swing high/low) — the main target
   - **TP3**: the HTF SOS/SOW level — the runner target
   - R:R for each = `abs(target - entry) / abs(entry - stop)`, rounded to 1 decimal
2. Build a multi-line text block, e.g.:
   ```
   WYCKOFF/ICT TRADE SETUP
   BIAS: <BULLISH/BEARISH> (<one-line HTF reason>)
   DIRECTION: <BUY/LONG or SELL/SHORT>
   ENTRY POI: <range> (<zone type>)
   CONFIRM: sweep <level> + <bullish/bearish> CHoCH first
   STOP: <price> (<why>)
   TP1: <price>  |  <R>R  (partial)
   TP2: <price>  |  <R>R  (main target)
   TP3: <price>  |  <R>R  (runner)
   ```
3. Place it with `draw_shape` type `text`, **no background rectangle** — plain text only, `overrides: {"color": "#000000", "fontsize": 11, "bold": true}` (black text, not the zone colors — this box is a summary, not a zone).
4. Placement is the fiddly part — text/box anchors can render outside the chart's auto-fit visible price range or get vertically compressed if the range is very wide. After drawing:
   - `capture_screenshot` and actually look at it.
   - If it's off-screen or squeezed: find genuinely empty chart space (a price band with no candles/zones/volume bars in it, e.g. between two horizontal levels from Step 2 with a big gap) and redraw there instead of guessing coordinates blindly. `draw_remove` the old shape before redrawing.
   - Prefer placing it to the right of the most recent candle (future time) and in a horizontal band that doesn't collide with existing POI rectangles or line labels.

## Step 5 — Report

Summarize in chat what was drawn: HTF bias and why, the POI zones and what confirms an entry, the alert that was set, and the full trade box contents (entry/stop/TPs/R:R). Keep it tight — the chart now carries the detail, the chat message is the executive summary.

## Notes

- Don't ask for permission between steps once "MARK UP THIS CHART" is invoked — run the whole workflow.
- If TradingView isn't reachable (`CDP connection failed`), run `tv_launch`/`tv_health_check` first, then resume.
- If the resolution or visible range unexpectedly changed after clicking a UI button (the 6M/1D range-tab buttons share label text with the top-toolbar resolution buttons), explicitly reset `chart_set_timeframe` and reconfirm with `chart_get_state` before continuing.
