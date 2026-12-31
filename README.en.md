# DSH Usage Overview

[简体中文](README.md)

A usage overview plugin for DeepSeek Harness. It reads the harness's own session
records and presents real-time tokens per minute, token totals, an annual activity
heatmap, daily token and cache-hit-rate trends, and a per-model breakdown with a
stacked day/week chart.

[GitHub](https://github.com/w-callan-w/dsh-usage-overview) · [Gitee](https://gitee.com/callanjones/deep-seek-harness-usage-plugin) · [npm](https://www.npmjs.com/package/dsh-usage-overview)

## Features

- **Real-time tokens** — consumption is bucketed per minute. A **实时 Token / 分钟** card
  sits after the daily-average card in the strip and shows only the trailing-minute
  rate; the realtime panel at the end of the page keeps just the top-left rate and a
  bar per minute for the last hour, with a hover tooltip for each minute's total, top
  models, and call count.
- **Auto refresh** — the panel polls every 5 seconds by default (5/10/30/60
  seconds, or off) and keeps a manual **刷新** button. Polling pauses while the page
  is hidden and refreshes immediately on return.
- **Headline metrics** — today's tokens since midnight, total tokens, peak day,
  daily average over active days, current and longest streaks, and prompt-cache
  hit rate. Every figure keeps two decimals (e.g. `7.54亿`) and reveals the exact
  count on hover.
- **Pick your own cards** — the **卡片** button at the right of the toolbar opens two
  groups: the headline cards and the big panels below them, each switchable on its
  own. The card strip always keeps one card; every panel can be closed. The choice
  is remembered on this machine and survives a reload.
- **Token activity** — a year of daily usage as a Sunday-aligned heatmap with
  five intensity levels.
- **Daily token trend** — one smoothed line per provider route, with a shared
  crosshair and per-route legend totals. With the Other switch on, routes below a
  1% share fold into one gray Other line.
- **Daily cache hit rate** — input-token weighted cache hit rate per day, with
  gaps for days that had no input tokens.
- **Model usage** — a donut chart, an attributed model list (provider source,
  sessions, turns, tokens, share), and a stacked daily/weekly usage chart. The donut
  and list always show the full current-range split; hovering the chart only raises
  a tooltip for that day or week and never updates the donut.
- **Other switch** — in the toolbar, off by default and shows every model
  individually. When on, models below a 1% share fold into one gray Other slice
  across the donut, model list, stacked chart, and daily token trend chart.
- **Range selector** — 7, 30, 90 days, or all time; the donut and model list are
  recomputed for the chosen range too.
- **Fluid layout** — sized against the panel, not the window; the card strip,
  model panel, range control, and charts adapt continuously to the available
  width.
- **Light and dark themes** — colours come from DSH theme tokens, including the
  tooltip's own dark-surface label token.

## Install

The plugin is a DSH bundle. It needs a harness build that provides the
`webServer` service.

### From npm

The package is published as `dsh-usage-overview`. Add it to the active profile:

```sh
cd "$DSH_HOME/profiles/desktop"
pnpm add dsh-usage-overview
```

Then add `"dsh-usage-overview"` to `dsh.profile.bundles` in that profile's
`package.json` and restart DeepSeek Harness.

### From a local copy

1. Copy the package into the target profile:

   ```sh
   cp -r dsh-usage-overview "$DSH_HOME/profiles/desktop/node_modules/"
   ```

2. Add it to the profile's bundle list in
   `$DSH_HOME/profiles/desktop/package.json`:

   ```json
   {
     "dsh": {
       "profile": {
         "bundles": ["@deepseek-ai/dsh-base", "@deepseek-ai/dsh-web-app", "dsh-usage-overview"]
       }
     }
   }
   ```

3. Restart DeepSeek Harness. The sidebar entry **用量统计** / **Usage** appears
   after the profile is composed.

The Desktop shell composes its profile once at launch. Editing files while it is
running does not mount a new bundle; quit and relaunch. A CLI-launched profile
with DSH's HMR bundle can reload on a manifest change.

## Usage

Open **用量统计** in the sidebar.

- The toolbar above the cards starts with **关闭 / 5秒 / 10秒 / 30秒 / 60秒** on the
  left to pick the cadence, remembered on this machine. The **刷新** button sits on
  the right and always works, updating the real-time and historical data together.
- The **卡片** button at the far right of the toolbar (with the current count, e.g.
  `12/13`) edits both the headline cards and the big panels under them: the menu
  lists **指标卡** first, then **内容面板**. Clearing an entry hides it immediately,
  checking it again puts it back in its original position, and each group has its
  own **全选**. The card strip locks its last card at `1/8`; the panels can all be
  closed. The selection is stored on this machine too.
- The real-time card and panel follow only the refresh cadence, never the range
  selector. Each of the last 60 minutes has one bar; hovering shows that minute's
  total, top models, and call count.
- The range selector controls the headline metrics, the daily token trend, the
  cache-rate chart, and the model usage panel (donut, list, daily/weekly chart).
- The activity heatmap always draws a year grid; the range selector does not
  change its window.
- Hovering a chart raises detailed figures for the hovered day or week.
- The model usage chart has a **每日 / 每周** switch. Weeks start on Monday; a
  partial week at either end of the range remains visible.
- Hovering a bar in the stacked model trend shows only that day's or week's usage
  tooltip; the donut and model list above keep the full current-range split.
- The **Other** switch in the toolbar is off by default. When on, models below a
  1% share of the range total fold into one gray Other slice in the donut, model
  list, stacked chart, and daily token trend chart; turning it off restores the
  individual rows.
- On narrow panels the heatmap scrolls horizontally and opens at the most recent
  weeks.

## Data

The plugin reads durable harness data only. It writes no harness state, calls no
model, and registers no model-facing tool.

1. **Session logs** — `$DSH_HOME/sessions/<workspace>/<session>/session.v4.jsonl.zstd`.
   Each log is a sequence of independently compressed zstd frames; every frame is
   decoded separately. Assistant messages carry their own timestamp, provider
   usage, provider, and model, which yields the real daily and per-route series.
2. **Session index** — directory names provide session identity, creation time,
   and log paths.
3. **Projection cache** — `$DSH_HOME/storages/session_projcache/sessions/*.json`
   is a fallback for unreadable logs and supplies session titles.
4. **Live session services** — `ctx.sessions.list()` and
   `ctx.sessionProjections.snapshot(session)` make an active session's running
   totals count immediately.

Every assistant message carries a `time` and provider usage, so events are also
bucketed per minute: a fold retains the last three hours of minute buckets and raw
samples, and the real-time route derives trailing 1/5/15-minute and window totals
plus each minute's model mix. A running session writes to its log as it goes, so
its consumption appears in the current minute.

Cache reads are counted as billed tokens. The cache hit rate is:

```text
cacheRead / (cacheRead + cacheWrite + uncachedInput)
```

Output tokens are excluded because they are not cacheable.

## HTTP surface

The route is read-only.

| Route | Purpose |
|---|---|
| `GET /plugins/dsh-usage-overview/stats?range=7d\|30d\|90d\|all` | Aggregate dashboard document |
| `GET /plugins/dsh-usage-overview/realtime?minutes=60` | Per-minute real-time usage (minute buckets plus rolling-window rates); `minutes` is clamped to 5–240 |

A request is accepted when it comes from loopback, or when DSH's session
authentication vouches for it. The second path lets a phone reach the panel
through the remote tunnel without opening the route to anonymous callers.

The browser half is provided by DSH's client module system and advertised in the
page's boot graph.

## Development

No bundler or runtime dependency is required. Node.js runs the build and check
scripts directly.

```sh
node scripts/build.mjs
```

This copies the Host half (`lib/*.js`) from `src/` and bundles the browser half
into `lib/client.js` using DSH's module-loading format.

### Checks

| Command | Purpose |
|---|---|
| `node scripts/check-sources.mjs` | Client source syntax and stylesheet template |
| `node scripts/lint-bundle.mjs` | Built browser bundle parses |
| `node scripts/check-build-fresh.mjs` | Committed `lib/` matches a fresh build |
| `node scripts/test-aggregation.mjs` | Aggregation, attribution, cache-rate, and edge cases |
| `node scripts/render-check.mjs` | Bundle materializes and renders in a React stub |
| `node scripts/preview.mjs` | Static dashboard preview |
| `node scripts/responsive-check.mjs [origin]` | Seven widths, live resize, light/dark contrast, screenshots |
| `node scripts/verify-install.mjs` | Installed profile package, exports, routes, trust guard |
| `node scripts/verify-live.mjs [origin]` | Running host serves the routes and bundle |
| `node tests/unit-realtime.mjs` | Minute buckets, rolling windows, window bounds, empty data, clock skew |
| `node tests/host-integration.mjs` | Mounts both routes on a throwaway HTTP server and compares them with an independent recount of the logs |
| `node tests/render.mjs` | Renders the dashboard in jsdom + React and drives auto refresh, manual refresh, card and panel visibility, and the degraded paths |
| `node tests/css.mjs` | Stylesheet brace balance, parseability, and key rules |

The `tests/` checks need `npm install` first (test-only `react`, `react-dom`, `jsdom`).
`host-integration.mjs` reads the real session logs under `$DSH_HOME/sessions`; the
others need no running host.

`responsive-check.mjs` and `verify-live.mjs` need a running host; pass its origin
when it is not the default `http://127.0.0.1:50494`.

## Layout and theming

The dashboard measures the panel, not the viewport. The card strip flows on a
150px basis, the model panel and range control wrap by content width, and each
chart redraws at its measured pixel width. Type, spacing, and padding scale with
container query units, so there are no hard layout breakpoints.

Colours use DSH `--dsw-*` tokens for both themes. The tooltip is a dark surface in
both light and dark mode and therefore uses `--dsw-alias-tooltip-label`; small
labels and chart axes use the higher-contrast secondary label token. The realtime
bars use `--dus-live-bar` and highlight the ongoing minute with
`--dus-live-bar-current`. The `responsive-check.mjs` theme pass enforces a minimum
contrast ratio of 4.5:1.

## License

MIT
