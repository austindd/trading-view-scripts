# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains Pine Script (v5) indicators and strategies for TradingView, focused on **market structure analysis and price action trading**. All scripts are authored by "scientificbest" and licensed under Mozilla Public License 2.0.

## File Format

- **Extension:** `.ps` files contain Pine Script code (version 5)
- **Language:** Pine Script v5 (denoted by `//@version=5` directive)
- **License:** Mozilla Public License 2.0

## Development Workflow

### Testing

Pine Script cannot be tested locally. To test changes:

1. Open TradingView in a browser
2. Navigate to Pine Editor (bottom panel)
3. Copy the entire script content and paste into the editor
4. Click "Add to Chart" to visualize
5. Check for compilation errors in the console

### Deployment

Scripts are deployed by copying content to TradingView's Pine Editor and saving/publishing within TradingView. No build or compilation commands exist.

## Scripts

### Market Structure Mapper Series (`market-structure/`)

Market structure analysis with BOS detection and optional S&D zones. Each version builds on the previous:

| File | Lines | Description |
|------|-------|-------------|
| `market-structure/market-structure-mapper-v7.ps` | 3,029 | Three-timeframe (CTF + HTF + HTF2) with comprehensive settings, independent toggles per TF, peaks/valleys visualization, and broken zone extension. |
| `market-structure/market-structure-mapper-v8.ps` | ~3,500 | Extended from v7 with additional features and refinements. |
| `market-structure/market-structure-mapper-v9.ps` | ~3,600 | Latest version with further enhancements. |
| `market-structure/market-structure-mapper-sweepable-v1.ps` | ~1,100 | **MSM V9 + sweepable highs/lows.** Structure engine unchanged. When MSM confirms a high H, walk back through MSM structure points to the most recent high strictly above H; H is sweepable if the low printed immediately before that high is strictly above H (lows mirrored). Decided at confirmation from existing points only (no repaint), using a separate un-truncated structure history. Sweepable levels get their own line extending until a chart-bar wick trades beyond them, an "S" marker with a tooltip naming the reference points, and formed/swept alerts. |
| `market-structure/msm-swing-size-histogram-v1.ps` | ~360 | **Swing-size distribution.** Runs only MSM V9's point-producing state machine (no lines/zones/labels); since points alternate H/L, each new point closes a swing of size \|new point − previous point\|. The last N (default 5000) sizes are kept in a rolling array (Price / Ticks / Percent; both directions or up/down only) and drawn on the last bar as a histogram in a `position.bottom_center` table: one column per bucket (default 100), stacked cells per column for height, range 0 (or min) → a cap percentile with overflow in the last bucket, stats header (n, median, mean, p90, last, bucket width), axis labels, per-bucket hover tooltips, median/latest-swing bucket highlights. |
| `market-structure/msm-swing-volume-profile-v1.ps` | ~410 | **Volume profile per swing.** Runs only MSM V9's point-producing state machine; when a new point confirms, the chart bars from the previous point's bar to the new point's bar (inclusive) are binned into N price rows (default 24) over the swing's low → high, each bar's volume spread uniformly over its high-low (the part outside the swing range is dropped). Drawn on top of the swing as one box per row anchored at the swing start (or end), width up to X% of the swing length, value area (default 70%, grown from the POC) in a stronger colour, up/down swing colours, POC line, optional swing leg and total-volume label (tooltip: POC/VAH/VAL/bars). Swings kept = min(setting, 500 / rows) to fit the box limit; optional developing profile (latest point → current bar) redrawn on the last bar. |
| `market-structure/msm-swing-size-histogram-v2.ps` | ~520 | **Multi-TF swing-size histograms (up to 6 TFs).** Replaces V1's `request.security()` engine with the Better FVGs per-TF engine (MSM V9 point machine on candles aggregated locally via `timeframe.change()`). Swing pool All (default) or Gap-Forming (as in `msm-gap-swing-histogram-v1.ps`). One histogram per enabled TF in a grid inside a single table (histograms per row, per-histogram width/height %, gap, position); per-TF colors; buckets above the TF's outlier threshold (same methods as `msm-outlier-swings-v1.ps`) drawn opaque; optional shared bucket range across TFs. Redrawn on the last bar only when a TF gained a sample (`dirty` flag). |
| `market-structure/msm-gap-swing-histogram-v1.ps` | ~390 | **Swing-size histogram V1, filtered to gap-forming swings.** Same engine and histogram table, but for four consecutive MSM points W, X, Y, Z a sample is only recorded (at Z's confirmation) when Z stays beyond W — a low Z above high W / a high Z below low W — i.e. the swing X→Y left a `better-fvgs-v1.ps` structure gap [W, Z]. Measure = the expansion swing \|Y − X\| (default) or the gap size \|Z − W\|; direction filter refers to the expansion swing. |
| `market-structure/msm-low-resistance-liquidity-v1.ps` | ~480 | **ICT low resistance liquidity from MSM swings.** MSM V9 point engine (optional structure TF, aggregated locally via `timeframe.change()`) with an un-truncated point history. On each confirmed high H1: backtrack to the nearest earlier high strictly above it (H2); H2's min height = min distance to its adjacent lows; the link passes when H1 is in the top third (Zone %) of that range. Recursive: H2 → H3 … until a link fails (lows mirrored). Chains of ≥ N swings (default 3) are drawn as lines joining the swings plus an "LRL n" label (tooltip: prices + per-link test); a later swing linking onto a live sequence's newest swing extends it instead of redrawing. Per-swing level lines extend until taken (wick/close → dotted); sequence fades when its furthest swing is taken. Decided at confirmation, no repaint. Static + dynamic alerts. |
| `market-structure/low-resistance-liquidity-v2.ps` | ~460 | **LRL from candle swing points (not MSM).** CSPs as in `candlestick-swing-points.ps` (strict 3-candle high/low, optional equal-high/low runs) on candles of an optional CSP TF aggregated locally via `timeframe.change()`. A run = consecutive CSP highs, none wicked through since forming, each newer high retracing ≥ 50% (setting) of the drop from the previous high to the lowest low between them (lows mirrored). A failing CSP starts a new run; a wick above the run's newest high ends it. Runs of ≥ N (default 3) are drawn like V1 (joining lines, "LRL n" label with retracement tooltip, per-swing level lines taken on wick/close, fade when the first swing is taken) and grow while CSPs extend them. Built incrementally, no repaint. |
| `market-structure/msm-outlier-swings-v1.ps` | ~560 | **Outlier swing levels, up to 5 TFs.** Each TF runs the Better FVGs engine (MSM V9 point machine on candles aggregated locally via `timeframe.change()`) and keeps a rolling distribution of its last N swing sizes (pool: all swings (default) or gap-forming swings as in `msm-gap-swing-histogram-v1.ps`; Percent or Price; sorted copy + running sums so percentile/median/stdev are cheap). A swing bigger than the threshold of the PRIOR samples (percentile / mean + kσ / k × median, after a min sample count) gets a line at a configurable retracement % (default 50%; 0% = swing end, 100% = origin) from the swing's origin, labelled with the TF (hover for swing, rank, threshold); the line is optional (level still tracked/alerted when hidden, TF label left at the swing's end bar) and an optional swing box (origin → end bar, swing low → high) fades with its level. Lines (and box borders) turn dotted once touched and stop extending on touch / close-through / never; per-TF cap (optional Keep All History: capped-out levels are cut off at that bar instead of deleted, ended levels always kept); threshold table; static + dynamic alerts. |
| `market-structure/msm-outlier-swing-fvg-v1.ps` | ~700 | **Largest LTF FVG inside each HTF outlier swing.** One swing TF (default 1h) runs the `msm-outlier-swings-v1.ps` engine + outlier test (all / gap-forming pool, percentile / mean + kσ / k × median vs prior samples); one FVG TF (default chart) records standard 3-candle FVGs on locally aggregated candles (closed on their confirmed last chart bar, processed before the HTF so same-bar gaps count) into a rolling history. When an outlier swing is confirmed, the history is searched newest-first for gaps whose candle 1 ends at/after the swing origin and candle 3 starts at/before the swing end (default: direction must match the swing); the tallest is drawn `fvg-mtf-origin-v1.ps`-style (origin wedge + box + HTF › LTF label whose tooltip names the swing, rank and gap count). Touch/break is replayed from the gap's formation to confirmation, then tracked live (close/wick break, fade on touch, keep/delete broken). Optional swing leg/box, info table, static + dynamic alerts. |
| `market-structure/msm-outlier-consolidation-v1.ps` | ~560 | **Consolidation boxes between outlier swings, up to 5 TFs.** Same per-TF engine and outlier test as `msm-outlier-swings-v1.ps` (all / gap-forming pool, percentile / mean + kσ / k × median vs prior samples). The end of an outlier swing starts a zone; the origin of the next outlier swing on that TF ends it. Final box spans those two structure points (inclusive) and the high/low (wicks or bodies) between them, with TF / bar count / height as box text; zones under a min bar length are skipped. Until the next outlier is confirmed the zone is a dashed developing box grown bar by bar, then replaced by the final box cut back to the new swing's origin. Optional outlier swing legs, per-TF caps, threshold table, static + dynamic alerts. |
| `market-structure/msm-consolidation-gaps-v1.ps` | ~710 | **Uncovered price between consolidation zones, up to 5 TFs.** Same per-TF engine, outlier test and zone definition as `msm-outlier-consolidation-v1.ps`, but each TF keeps a rolling window of its last N completed zones (default 10; optionally plus the developing zone) as data. On the last bar the zones' price ranges are swept by bottom and merged; every uncovered stretch between the lowest zone bottom and the highest zone top is drawn as a gap box (TF colour, from the oldest window zone's start, optional extend right, min height in Percent/Price, TF + height text). Zones themselves and outlier legs optional (off by default); threshold table shows zones in window and gap count; same static + dynamic alerts. |
| `market-structure/msm-swing-avwap-v1.ps` | ~370 | **Anchored VWAPs from MSM swing points.** Runs MSM V9's point-producing state machine (Better FVGs engine, on an optional structure TF aggregated locally via `timeframe.change()`) and anchors an AVWAP (`Σ(src·vol)/Σ(vol)`, src = high for high anchors / low for low anchors, or HLC3 — the Electrified "Auto AVWAP" maths and circle-plot style) on each of the last N confirmed structure highs and lows (plot slots #1–#5 per side). Sums are back-filled from the anchor bar at confirmation; that stretch is optionally drawn as a dotted polyline. A pending AVWAP (template's "Next") follows the extreme MSM would confirm next, re-anchoring when it is exceeded. Template's breakout/resistance/support alerts on the latest high/low AVWAP + new-anchor alert. |
| `market-structure/msm-divergence-v1.ps` | ~390 | **Regular divergences between MSM swings and an oscillator.** Runs MSM V9's point-producing state machine (Better FVGs engine, optional structure TF aggregated locally via `timeframe.change()`). When a structure high is confirmed above the previous structure high while the oscillator is lower (bearish), or a structure low below the previous low while the oscillator is higher (bullish), the divergence is drawn as lines on the oscillator pane and on price (`force_overlay`) plus labels with a tooltip. Oscillator selectable: RSI / Stochastic %K / CVD (intrabar via `request.security_lower_tf` with chart-bar fallback, chart-bar direction, or close location). Oscillator value = at the swing bar or the extreme over the leg into the swing. Decided at confirmation, no repaint. Static + dynamic alerts. |
| `market-structure/msm-swing-lvn-ifvg-v1.ps` | ~770 | **LTF IFVGs at HTF swing low volume nodes.** MSM V9 point engine on a Swing TF (default 1h) aggregated locally via `timeframe.change()`; each confirmed swing gets an `msm-swing-volume-profile-v1.ps` profile (chart-bar volume, N rows). LVNs = rows taken lowest-volume first until N interior rows are taken (default 3); the swing's top/bottom row is kept if it comes up along the way without using a slot (N, N+1 or N+2 per swing); only the last M swings (default 10) are tracked. Lifecycle: armed at swing confirmation → touched (first chart bar after arming trading into the row, still live) → consumed when the swing containing the touch completes (next confirmed MSM point whose bar is >= the touch bar). Signals: V2–V5 LTF 3-candle FVGs on up to 4 LTFs; an inversion signals when any LTF candle from candle 1 through the inverting candle traded into a non-consumed LVN armed before candle 1 (direction unfiltered). Per bar: touches → LTF signals → swing TF (consumption, new LVNs). Box budget split signals → LVN boxes → profiles. Dot + candle box markers, tooltip lists LVNs, static + dynamic alerts. |
| `market-structure/market-structure-mapper-strategy-v1.ps` | 2,836 | **Strategy** (not indicator). Backtestable zone trading with directional bias filter, R:R config (1:1–5:1), max active trades, zone intersection stats table. |

### Supply & Demand Zones Series (`supply-demand-zones/`)

Standalone S&D zone detection using z-score analysis to identify significant price moves:

| File | Lines | Description |
|------|-------|-------------|
| `supply-demand-zones/supply-demand-zones-v4.ps` | 471 | Z-score based zone detection. Identifies "explosive" candles via statistical outliers, creates zones at move origins. Tracks touched/crossed status. Configurable significance threshold and move-to-zone ratio filter. |
| `supply-demand-zones/supply-demand-zones-v8.ps` | 756 | **Multi-timeframe version.** Adds HTF zone detection with independent enable/colors. Maintains HTF candle history arrays for proper lookback. Debug labels option for troubleshooting. |
| `supply-demand-zones/market-structure-supply-demand-v4.ps` | ~760 | **V3 + dominant-leg volume tag.** For each AOI, sums chart-bar volume over the leg in (broken structure point → peak of the move) and the leg out (peak → break-of-structure candle; the shared peak bar counts in both), and optionally appends an "IN"/"OUT" tag to the zone's box text naming the higher-volume leg. |
| `supply-demand-zones/market-structure-supply-demand-v3.ps` | ~710 | **V2 engine + display features.** Adds an option to print each zone candle's aggregated volume inside the zone (as box text — left edge, vertically centered, no extra drawing objects), and a strict "Top Zones Only Mode": everything is hidden except the top-volume active zones inside a recency window — at most X per side, all of them when fewer, broken zones never drawn, with an optional untouched-only restriction that stops already-touched zones from back-filling freed slots. Filtering affects rendering only; all zones still tracked and alerted. |
| `supply-demand-zones/market-structure-supply-demand-v2.ps` | ~640 | **V2 zone algorithm on the V1 AOI engine.** Same HTF AOI detection as V1, but exactly one zone per AOI: the single highest-volume zone-TF candle in the AOI's reversal leg (from the AOI's extreme to the AOI-TF breaking candle, which is excluded) whose extreme is still virgin at confirmation — no later bar traded back to a supply candidate's high / demand candidate's low. Zone = that candle's full high-low range; per-candle volume is chart-bar volume summed during local aggregation. Zone lifecycle starts at AOI confirmation (no replay). |
| `supply-demand-zones/market-structure-supply-demand-v1.ps` | ~700 | **Structure-based S&D (MSM-derived, no BOS/CHOCH labels).** Two-timeframe design: an HTF "AOI" confirms when a high-low-higherhigh's low is body-broken (wick-first sweep invalidates by default); MSM V9's valid-high/valid-low state machine is then run retrospectively over the zone-TF candles inside the AOI — every body break of the machine's current valid level in the AOI's direction marks a zone from the V's vertex (the machine's next opposite structure point) to the broken level, not the breaking extreme. Both TFs aggregated locally via `timeframe.change()` (the `fvg-mtf-origin-v1.ps` pattern). V11-style lifecycle: gray on touch, stop extending on full break. Zones created retrospectively are replayed through chart history for correct touched/broken status. |

### Fair Value Gap Series (`fair-value-gaps/`)

FVG = a 3-candle pattern where candle 1 and candle 3 do not overlap, leaving an unfilled gap. Bullish: `low[0] > high[2]`. Bearish: `high[0] < low[2]`. An **IFVG** (inversion FVG) is an FVG that price has traded fully through, flipping it from support to resistance (or vice versa).

| File | Lines | Description |
|------|-------|-------------|
| `fair-value-gaps/fvg-ifvg.ps` | 480 | 5 timeframes, each with independent enable/colors and separate FVG vs IFVG colors. `FVGZone` type with `isIFVG` flag; zones convert in place rather than being recreated. Display modes: All / FVG Only / IFVG Only. Extension modes: `extend.right` or fixed bar count. Uses `request.security()` per TF. |
| `fair-value-gaps/fvg-ifvg-v2.ps` | 160 | **Pine v6** (the only v6 script in the repo). Single timeframe, adapted from a ChartPrime script. Percentage-based displacement filter (candle range must exceed a % of price). Overlap cleanup deletes older zones intersecting a new one. Unfilled zones retire into small 5-bar historical markers after `longevity` bars. Volume printed in the box text. |
| `fair-value-gaps/fvg-ifvg-v3.ps` | 198 | Single-timeframe rewrite of V2 with proper HTF support via `request.security()` + HTF OHLC history arrays. Longevity is measured in *TF candles* rather than chart bars. Adds alert flags. Explicitly follows the no-`[1]`-offset rule (see the CRITICAL section below). |
| `fair-value-gaps/fvg-mtf.ps` | 519 | 4 timeframes, LuxAlgo-derived architecture: state is kept in arrays and **all boxes are redrawn from scratch every bar** (`sendFvg`/`sendIfvg`), using `xloc.bar_time`. Tracks FVG → IFVG transitions with signal labels, plus separate broken-FVG and broken-IFVG arrays. ATR minimum size filter, max IFVG age in TF candles. |
| `fair-value-gaps/ifvg-detector-mtf.ps` | 379 | 4 timeframes, IFVG-only (regular FVGs are never drawn). Three box styles controlling how the box is bounded: Full Range / IFVG Boundary / FVG Zone. Same redraw-every-bar architecture as `fair-value-gaps/fvg-mtf.ps`. |
| `fair-value-gaps/fvg-mtf-origin-v1.ps` | 373 | **6 timeframes with origin wedges.** Draws each FVG as a box plus a filled triangle that tapers back to a point at the close of candle 1, showing where the pattern started and ended. Aggregates HTF candles locally via `timeframe.change()` instead of `request.security()` — non-repainting and yields exact chart-bar indices for the wedge anchors. Tracks touched/broken per gap; broken gaps are cut off at the breaking bar. |
| `fair-value-gaps/htf-fvg-ltf-ifvg-reversal-v1.ps` | ~600 | **HTF FVG + LTF IFVG reversal signals.** Detects FVGs on up to 6 HTF timeframes (default 5m/10m/15m/30m/1h/4h; one shared bull/bear colour, zones optional) and FVGs on up to 4 LTF timeframes (default 1m/2m/3m/5m; never drawn). When an LTF candle closes (not wicks) through an LTF FVG within a configurable number of LTF candles from candle 1 (default 6, inversion candle included) and the IFVG's tip (lowest low for a bullish / highest high for a bearish inversion, from candle 1 of the LTF pattern through the inverting candle) sits within an unbroken, earlier-confirmed HTF FVG of the opposite type (bearish LTF FVG inverting bullish inside a bullish HTF FVG, and vice versa; a move that pierced through one HTF FVG still counts if its tip rests in another; by default the tip must also be the lowest low / highest high printed since that HTF FVG was confirmed, rejecting reactions to an earlier, deeper incursion; LTF must be strictly lower than HTF; optional extra overlap / fully inside / midpoint rule for the gap itself), the inverting LTF candle is marked with a time-anchored highlight box and/or a small text-less dot (timeframes such as "1m in 5m/15m" shown as the hover tooltip). All 10 timeframes aggregated locally via `timeframe.change()`; TFs below the chart TF are skipped and listed in a corner table. Static and dynamic alerts. |
| `fair-value-gaps/htf-fvg-ltf-ifvg-reversal-v2.ps` | ~1,020 | **V1 + key level sweeps + 1:1 opposing-FVG filter.** Same inversion rules as V1, plus a second, independent qualifying path: the IFVG's tip swept a key level and the inverting candle closed back on the original side (Asia/London/NY session highs & lows of the last N completed sessions and the latest premarket high/low, tracked locally via `time()` session windows; weekly/monthly open and previous week/month/4h open, close and (H+L)/2 midpoint via `request.security(..., lookahead_on)` with `[1]`; each level toggleable, session highs only for bearish / lows only for bullish sweeps; a level must exist before candle 1 of the LTF pattern and price must have started on the side the inversion closes back to). Each `KeyLvl` keeps per-LTF-timeframe state (original side, crossing candle count, dead flag): optionally (default on) a level is invalidated for an LTF timeframe when a candle trades through it and no close back on the original side follows within "Max Candles To Form IFVG" candles of that timeframe (any close back counts as a sweep, not just an IFVG); with invalidation off the original side flips instead. Levels optionally drawn as persistent lines (line + name label on the `KeyLvl`) that `extend.right` while live and are cut off when the level is replaced, rolls out of the session lookback, or is dead on every enabled LTF timeframe; live names are re-pinned on `barstate.islast`. Optional (default on) filter rejects any candidate when an opposing HTF FVG overlaps the range from the close out to 1x the tip-to-close distance — by default only untouched opposing FVGs block, optionally all unbroken ones. Tooltip lists what qualified it ("1m in 5m/15m + swept Asia L, PW Mid"). |
| `fair-value-gaps/htf-fvg-ltf-ifvg-reversal-v3.ps` | ~1,250 | **V2 with structure-FVG HTF zones.** Same signal logic as V2 (HTF/LTF matching, fresh-extreme, containment, key level sweeps with per-LTF invalidation, 1:1 opposing filter, candle box + dot markers, alerts). The HTF zones are `better-fvgs-v1.ps` structure FVGs: each HTF timeframe runs its own MSM V9 point machine on candles aggregated via `timeframe.change()` + `time_close()` (candle closes on its confirmed last bar), with Better FVGs' candle validation, per-TF ATR min/max size filters and backtrack limit. The LTF side keeps V2's traditional 3-candle FVGs (inversion within "Max Candles To Form IFVG" counted from candle 1, chart-ATR min size); an LTF candle's inversions are checked on its last chart bar, before the candle joins the 3-candle history. Key level sweep-back window is its own input. HTF timeframes are processed before LTF on each bar. Optional "Show Rejected Inversions (debug)" grey dots list why each touched HTF FVG rejected an inversion (`whyNot()` is the single source of the matching rules). |
| `fair-value-gaps/htf-fvg-ltf-ifvg-reversal-v4.ps` | ~1,400 | **V3 + outlier swing filter on HTF zones.** Optional (default on): an HTF structure FVG is only created when its creating swing — backtracked point → the next structure point (X → Y for W, X, Y, Z = opposite edge, backtracked point, next point, gap-forming point) — was an outlier on that HTF. Each HTF keeps a rolling swing-size distribution exactly as `market-structure/msm-outlier-swings-v1.ps` (All / Gap-Forming pool, Percent / Price, percentile / mean + kσ / k × median vs PRIOR samples, min samples; sorted copy + running sums); each swing is judged once when it completes and the verdict is stored on its end `SwingPoint` (`outlier` flag), so the gap test just reads it — no repaint. Filtered gaps don't exist (not drawn, matched or counted by the opposing filter); no HTF zones during warm-up. Threshold table top right. Optional minimum IFVG range checked at inversion (highest high − lowest low of every LTF candle from candle 1 of the FVG through the inverting candle, tracked as `rngHi`/`rngLo` on the LTF `Fvg`; Ticks / Price / Percent of the range's midpoint; default off), independent of V2's chart-ATR minimum gap size. |
| `fair-value-gaps/htf-fvg-ltf-ifvg-reversal-v5.ps` | ~1,550 | **V4 with a touch-based HTF rule + optional HTF confluence.** An HTF FVG qualifies when any LTF candle of the IFVG (candle 1 through the inverting candle, kept per LTF `Fvg` in `legH`/`legL`) trades into it — replaces V2–V4's tip-inside rule; unbroken / same direction / confirmed before candle 1 / optional fresh extreme / optional containment still apply (`whyNot()`). Confluence options (off by default): at least N (default 2) qualifying HTF FVGs per IFVG, optionally from N different timeframes, optionally vertically overlapping (common price; `bestConfluence()` tries each gap's bottom edge as the shared point). Signal tooltip lists the TFs used; debug dots report confluence shortfalls. Key level sweep signals unaffected. Adds "Min IFVG Range (ATR multiple)": the IFVG's full range (candle 1 through inverting candle) vs the LTF timeframe's own ATR (`tfAtrLen`, as of the candle before the inversion), combinable with the fixed Ticks / Price / Percent minimum. |
| `fair-value-gaps/better-fvgs-v1.ps` | ~850 | **Structure FVGs from MSM swing points.** A gap is MSM Sweepable's test treated as an FVG: when a structure high P is confirmed, backtrack to the most recent high above P; if the low just before that high (Lref) is above P, then [P, Lref] is a bearish gap (lows mirrored for bullish gaps). The opposite-edge point acts as candle 1 and the gap-forming point as candle 3. Up to 4 timeframes, each running its own copy of MSM V9's point-producing state machine (valid high/low, BOS, breakout/breakdown, extremes scanned over chart bars) on candles aggregated locally via `timeframe.change()`. A candle closes on its confirmed last chart bar (`time_close >= time_close(tf)`), falling back to the first bar of the next period; on the chart TF this gives exactly the same points as MSM Sweepable. Drawn like `fvg-mtf-origin-v1.ps` (origin wedge + box + optional CE line + TF label whose tooltip names the structure points). Lifecycle: touched (fade) → broken (close/wick) → optional IFVG flip → dead; optional max age, shrink-as-filled, nearest-N-per-side visibility. Optional candle validation (Off/Trim/Reject) for wicks that re-entered the gap without becoming structure points; ATR size filters (measured on the gap's TF); max backtrack depth. Static + dynamic alerts. |
| `fair-value-gaps/lux-algo-ifvg-script.ps` | 175 | Unmodified vendor reference script (© LuxAlgo). Source of the redraw-every-bar `lab`/`fvg` type pattern used by `fair-value-gaps/fvg-mtf.ps` and `fair-value-gaps/ifvg-detector-mtf.ps`. Do not edit; use as reference. |

Two distinct rendering architectures coexist here, and mixing them causes bugs:

- **Persistent drawings** (`fair-value-gaps/fvg-ifvg.ps`, `fair-value-gaps/fvg-ifvg-v3.ps`, `fair-value-gaps/fvg-mtf-origin-v1.ps`): a box is created once and mutated via `box.set_*`. Cheaper; box/line counts must be capped explicitly.
- **Redraw every bar** (`fair-value-gaps/fvg-mtf.ps`, `fair-value-gaps/ifvg-detector-mtf.ps`, LuxAlgo): all drawings are recreated each bar from array state. Simpler state handling, but drawing limits are hit fast and per-object mutation is pointless since the object is discarded next bar.

### Origin Wedge Pattern (`fair-value-gaps/fvg-mtf-origin-v1.ps`)

Pine has no polygon primitive, so the triangle is built from two `line`s sharing a start point, joined by a `linefill`:

```pine
flatY  = bull ? bottom : top      // level created by candle 1
slantY = bull ? top    : bottom   // level created by candle 3
flatLn  = line.new(apexBar, flatY, leftBar, flatY)   // apex → box, flat edge
slantLn = line.new(apexBar, flatY, leftBar, slantY)  // apex → box, slanted edge
lf      = linefill.new(flatLn, slantLn, fillColor)
```

`apexBar` = last chart bar of candle 1, `leftBar` = first chart bar of candle 3 (also the box's left edge), so the wedge and the box join seamlessly. Deleting either line deletes the `linefill`.

To get `apexBar`/`leftBar`, HTF candles are aggregated from chart bars rather than fetched: on `timeframe.change(tf)` the developing high/low is pushed to history with `sBar = curStart`, `eBar = bar_index - 1`, then the aggregate resets. This sidesteps the `request.security()` offset trap entirely, at the cost of requiring the selected TF to be >= the chart TF (lower ones are skipped via `timeframe.in_seconds()` comparison).

### Specialized Indicators

| File | Lines | Description |
|------|-------|-------------|
| `swing-points/candlestick-swing-points.ps` | 120 | Plots horizontal lines from 3-candle swing points (middle candle high/low exceeds neighbors). Lines are solid until wicked (dotted) or closed through (stops extending). |
| `misc/candle-continuation-theory.ps` | 201 | HTF candle structure analysis for continuation signals. Visualizes HTF candle boxes (N, N-1, N-2) with BOS detection across HTF candles. |
| `virgin-wick-theory/virgin-wick-theory.ps` | 97 | Identifies virgin wicks (uncrossed wick extremes from HTF candles). Array-based tracking with 2-candle expiry. Alerts on close-through. |
| `engulfing-patterns/htf-engulfing-sweep.ps` | 206 | Detects HTF engulfing patterns with sweep ray generation. Rays extend 2 HTF candles then stop. |
| `engulfing-patterns/engulfing-bar-play.ps` | 275 | Engulfing bar detection with configurable consecutive-candle filter (default: 3 prior candles in same direction). Ray extensions from pattern extremes. |
| `misc/horizontal-box-grid.ps` | ~170 | Fixed-interval grid of horizontal boxes (N above + anchor box + N below, max 499) extending right from an anchor time/price, with user-set box height and interval. Up to 10 per-ticker settings slots (`input.symbol` + anchor, size, colors); only the first enabled slot matching the chart symbol is drawn (exact `EXCHANGE:TICKER` or ticker-only matching). Drawn once on `barstate.isfirst` with `xloc.bar_time` + `extend.right`. |
| `misc/horizontal-box-grid-v2.ps` | ~1,100 | **V1 with 100 ticker slots, built for fast loading.** Same grid and matching rules. `calc_bars_count=1` so the script executes on one bar (boxes use `xloc.bar_time`, so they still render from the anchor time). Each slot's inputs are passed inline into one `var GridSlot` (one global variable per slot, keeping well under Pine's per-scope variable cap); slot scan stops at the first match. Generated by a script — every slot block is identical except its index. |
| `misc/horizontal-box-grid-v2-{stocks,crypto,futures,forex}.ps` | ~1,100 each | **Asset-group copies of HBG V2** (100 slots each, so one copy per group = 400 tickers). Identical to V2 plus an "Only Run On <Group> Symbols" gate (default on) that skips the slot scan entirely unless `syminfo.type` is in the group (stocks = stock/fund/dr, crypto, futures, forex). Group-specific defaults: Ticker Only matching for crypto/forex, box size/step suited to the asset class; the futures copy carries V2's MGC1!/MNQ1! slots. Generated files — edit the generator, not the copies. |
| `nadaraya-watson-power-bar/nw-bb-retracement-htf-fvg-strategy.ps` | ~560 | **Strategy.** TheTrdFloor's Nadaraya-Watson (RQK) + BB %B retracement/continuation strategy with an HTF FVG entry filter: an entry is only placed when price is inside an active HTF FVG (up to 6 TFs, engine from `htf-fvg-ltf-ifvg-reversal-v1.ps`, aggregated locally via `timeframe.change()`). Required gap type Matching (long in bull FVG / short in bear FVG) / Opposite / Any; Close Inside or Bar Touches test; optional N-bar lookback. Blocked retracement/continuation setups stay armed; blocked crossover entries are skipped. Exits unfiltered. Runs in a pane; zones drawn on the price chart with `force_overlay`. |
| `momentum/roc-mtf-alignment-v1.ps` | ~200 | **ROC momentum alignment, up to 6 TFs.** Standard ROC (`100 * (src - src[len]) / src[len]`, per-TF length, default 9) per timeframe via `request.security()`; by default HTF values come from the last *closed* HTF candle (`[1]` + `lookahead_on`, non-repainting), chart TF computed locally, TFs below the chart TF skipped. Prints a MOM signal when every enabled TF is above (bull) / below (bear) the midpoint (default 0, optional dead zone) — on alignment start or every aligned bar. Optional aligned background, status table, static + dynamic alerts. |
| `wickless-candles/wickless-candles.ps` | 29 | Simplest script. Draws horizontal lines at wickless candle levels. No state tracking. |
| `wickless-candles/wickless-candles-v2.ps` | 90 | Enhanced wickless detection with array-based level tracking, alert generation on formation/first cross/retest, and configurable tracking window (default: 20 bars). |
| `market-structure/market-structure-trend-lines.ps` | ~940 | Single-TF market structure (extracted from MSM V7) combined with ATR-based zig-zag trend lines through aligned structure highs/lows. Trend lines break when a new structure point deviates beyond ATR tolerance; broken lines remain on chart as dashed historical records. Supports skipping points on the "safe side" of the line. |

## Architecture Patterns

### State Machine (All MSM versions)

1. **Initialization:** Wait for first BOS signal, scan back for initial structure
2. **Structure Detection:** Alternate between seeking highs and lows based on market flow
3. **Level Management:** Track levels in arrays, update broken/swept status
4. **Visual Updates:** Restyle lines each bar (solid → dotted on sweep, stop extending on break)

### Key Concepts

- **Break of Structure (BOS):** Price closes beyond a current valid level
- **Sweep/Wick:** Wick crosses a level but close doesn't (level becomes dotted)
- **Valid High/Low:** Structure points identified after breakdowns/breakouts
- **Supply/Demand Zones (V5+):** Box regions around structure points that may act as future support/resistance
- **Candlestick Swing Point:** 3-candle pattern where middle candle's high/low exceeds both neighbors
- **Z-Score Zone Detection:** Statistical outlier detection to identify "explosive" moves; zones form at move origins

### Multi-Timeframe Pattern

All HTF-aware scripts use:
```pine
[htfHigh, htfLow, htfOpen, htfClose, htfTime] = request.security(syminfo.tickerid, htfTimeframe, [...])
newHTF = ta.change(htfTime) != 0  // Detect new HTF bar
```

### CRITICAL: `request.security()` and the `[1]` History Offset Trap

> **DO NOT DELETE THIS SECTION.** This documents a subtle, hard-to-debug Pine Script pitfall that took extensive debugging to identify. It applies to any script that tracks HTF candle OHLC history using `request.security()` with bar boundary detection.

When using `request.security()` with `lookahead=barmerge.lookahead_off` (Pine v5 default) and detecting new HTF bars via `ta.change(htfTime) != 0`:

- **`htfHigh`** = the just-completed HTF candle's high (correct for accessing completed candle data)
- **`htfHigh[1]`** = the candle **BEFORE** the just-completed one (OFF BY ONE HTF CANDLE)

The `[1]` history operator references the **previous chart bar's sampled value**, not the previous HTF bar. With `lookahead_off`, the previous chart bar (last bar of the old HTF candle) still had the prior completed candle's data — the current candle's confirmed data only becomes available on the bar where `ta.change(htfTime)` fires.

**The bug pattern:**
```pine
// WRONG — introduces a one-candle offset between OHLC data and bar positions
if newHTFCandle
    H0 := htfHigh[1]    // Gets candle N-1's high, NOT candle N's
    Bar0 := bar_index    // Correctly marks candle N's boundary
    // H0 and Bar0 now refer to DIFFERENT candles
```

**The correct pattern (confirmed by MSM V7):**
```pine
// CORRECT — OHLC and bar positions are aligned
if newHTFCandle
    H0 := htfHigh       // Gets the just-completed candle N's high
    Bar0 := bar_index    // Correctly marks candle N's boundary
```

**Why this bug is hard to catch:**
- Lines still appear at plausible-looking price levels, just shifted by one HTF candle
- The offset in chart bars varies depending on HTF candle size, appearing "random"
- The swing/structure detection logic still fires, just on wrong candle combinations
- Scan functions like `findHighestBetween` find real highs — just in the wrong candle's range
- The bug is invisible in the code without understanding `request.security()` timing semantics

**Related fix:** When scanning for the specific LTF bar within an HTF swing candle, use the exact middle candle range `(Bar2-1, Bar1-1)` rather than a wider range like `(Bar2-1, bar_index)` to prevent accidentally selecting bars from adjacent candles.

**Reference:** MSM V7 (`market-structure/market-structure-mapper-v7.ps`) uses `htfHigh`, `htfLow`, `htfClose` directly (without `[1]`) after `htfNewCandle` detection in all its BOS and level-break logic. This is the proven correct pattern.

### HTF History Arrays Pattern (S&D Zones V8)

For HTF calculations requiring lookback across multiple HTF candles, maintain history arrays:
```pine
var float[] htfHighHist = array.new<float>(50, na)
// ... other OHLC history arrays

if htfNewCandle
    array.unshift(htfHighHist, htfHigh[1])  // Push completed candle
    if array.size(htfHighHist) > 50
        array.pop(htfHighHist)
```
This allows iterating over previous HTF candles in detection loops, since `htfHigh[i]` only gives CTF bar history of sampled HTF values.

### Data Structure Evolution

- **V2–V3:** Parallel arrays (`highLevels`, `highBars`, `highBroken`, `highLines`, etc.)
- **V4+:** Custom types encapsulating level data:
  ```pine
  type HighLevel
      float price
      int barIndex
      line levelLine
      string levelType  // "strong", "weak", "broken", "swept"
  ```
- **V5+:** Zone type for supply/demand:
  ```pine
  type Zone
      float top
      float bottom
      int leftTime
      int rightTime
      bool broken
      bool touched
      int creationBar
  ```

### Shared Helper Functions (MSM series)

- `isBearishBreakdown()` — bearish candle closing below previous low
- `isBullishBreakout()` — bullish candle closing above previous high
- `findLowestBetween(start, end)` — scan bar range for lowest low
- `findHighestBetween(start, end)` — scan bar range for highest high

## Common Modifications

- **Adding new levels:** Follow the typed array pattern from V4+ (`HighLevel`/`LowLevel`)
- **Changing detection logic:** Modify helper functions or main detection conditions
- **Adjusting visuals:** Update line/label/box creation functions or `checkBrokenLevels()`
- **Adding a new timeframe:** Follow the HTF pattern from V6+ (separate state variables, colors, and detection logic per TF)
- **Adding alerts:** Follow `wickless-candles/wickless-candles-v2.ps` or `virgin-wick-theory/virgin-wick-theory.ps` patterns for array-based alert tracking

## Pine Script Language Notes

- **Bar execution model:** Script runs once per bar, left to right. No loops across future bars.
- **History operator:** `[1]` = previous bar, `[2]` = two bars ago. Array indices are 0-based.
- **State persistence:** `var` keyword maintains values across bars. Without `var`, variables reset each bar.
- **Type system:** Strictly typed (float, int, bool, string, color, line, label, box, etc.)
- **Scope:** Most variables must be declared at script scope, not inside conditions.
- **Drawing limits:** Indicators set `max_lines_count`, `max_labels_count`, `max_boxes_count` in the `indicator()` call. Exceeding these silently removes oldest drawings.
- **Lookback limit:** Find functions enforce a 5000-bar max lookback.
- **`request.security()`:** Used for HTF data. `lookahead` parameter controls whether current or confirmed bar data is used. **See the critical section "request.security() and the [1] History Offset Trap" above — using `htfHigh[1]` instead of `htfHigh` after new-HTF detection is a common, hard-to-debug mistake.**
