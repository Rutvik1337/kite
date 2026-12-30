# Web Dashboard (`web/`)

Vue 3 + TypeScript + Vite single-page dashboard for Kite with a custom HiDPI Canvas2D telemetry chart engine. Builds directly into `internal/web/dist` (embedded into `kite-hub` via Go `embed`) under a strict 150 KB gzipped JS+CSS budget (`npm run size`). [V]

## Commands & Prerequisites

- `cd web && npm install` — install dependencies (`vue`, `vite`, `vitest`, `vue-tsc`). [V]
- `npm run dev` — starts Vite HMR dev server on `http://localhost:5173/`, proxying `/api` to `http://127.0.0.1:8420` with `changeOrigin: false` so `kite-hub` same-origin checks pass. [V]
- `npm test` — runs Vitest unit tests under `src/**/*.test.ts`. [V]
- `npm run build` — runs `vue-tsc --noEmit && vite build` into `../internal/web/dist`. [V]
- `npm run size` — enforces the 150 KB gzipped JS+CSS budget via `scripts/check-size.mjs`. [V]

## Architecture & Key Files

### Shell & Styling
- `src/theme.css` — Dark (default) and light CSS custom properties (`[data-theme='dark'|'light']`), neutral graphite/paper surface ramp, semantic status tokens (`--ok`, `--warn`, `--crit` + soft fills), shared button variants, `:disabled` and `:focus-visible` states, form controls, `<kbd>`, and reduced-motion rules. [V]
- `src/App.vue` — Sticky 1400px-aligned header with plain `Kite` wordmark, single live SSE indicator (`Live` / `Reconnecting`), icon theme toggle, account dropdown menu (`Change password`, `Sign out`, role badge), session boot indicator, view router (`login` / `overview` / `machine`), and tabular footer. [V]
- `src/components/Icon.vue` — Inline 16x16 SVG icon set (`1.5px` stroke, zero external icon packages). [V]

### Telemetry Visualizations & Views
- `src/components/TelemetryChart.vue` — Bespoke HiDPI Canvas2D telemetry chart engine supporting smooth Fritsch-Carlson monotone area curves on the positive Y+ axis, solid primary + dotted secondary lines (`dashedSeries`, used for Disk Write, Network Out, and Swap), vertical gradient area fades, `1m`/`10m` peak envelope bands, 80% percentage threshold hairlines, capacity ceiling reference lines, reactive cross-chart synchronized crosshairs (`v-model:hoverTs`), floating opaque HUD tooltips, interactive drag-to-zoom with live span preview and `Reset zoom`, clickable multi-series toggles with matching solid/dotted swatches, and dynamic Min/Avg/Peak or dual-series window stats. [V]
- `src/lib/chartMath.ts` — Pure chart math utilities (`niceTicks`, `niceTimeTicks`, `formatTimeTick`, `formatTooltipTime`, `nearestIndex`, `traceMonotone`, `windowStats`, `formatAxisLabel`), covered by `src/lib/chartMath.test.ts`. [V]
- `src/components/CoreMatrix.vue` — Live per-core CPU bar matrix (`C0..CN`) with threshold color transitions. [V]
- `src/components/StorageList.vue` — Visual volume capacity gauges with filesystem badges, threshold fill bars, free-space summaries, live read/write rates, and click-to-inspect disk I/O selection. [V]
- `src/components/MachineDetail.vue` — Purpose-built telemetry workspace organized into asymmetric domain sections: Hero Compute (CPU + live CoreMatrix / per-core history toggle) & Memory (segmented RAM/Swap bar + ceiling-referenced chart), Hardware (unified GPU with Util/VRAM switch, Battery gauge + curve, active Power, Temps, Systemd units), Storage & Network (positive Y+ solid/dotted I/O charts paired with StorageList & Interfaces table), collapsible flat-zero sensor drawer, searchable Docker/Systemd `DataTable`s, keyboard shortcuts (`1`–`4`), and modal machine removal. [V]
- `src/components/OverviewTable.vue` — Fleet overview with adaptive `Cards | Table` views (defaults to rich telemetry Cards for small fleets `<= 6`, dense sortable Table for larger fleets), fleet health summary, `/` search filter, status filter, link-based rows, and threshold-colored meters. [V]
- `src/components/DataTable.vue` — Sortable table with `aria-sort`, SVG sort indicators, status badge pills, threshold-colored usage bars, row dimming, and incremental pagination. [V]
- `src/components/LoginView.vue`, `AddMachine.vue`, `ChangePassword.vue`, `ConfirmRemove.vue` — Auth and modal dialogs with inline validation, segmented platform picker, command copy bars, and live waiting-to-online detection. [V]

### Libraries (`src/lib/`)
- `api.ts`, `store.ts`, `router.ts`, `overview.ts`, `series.ts`, `format.ts`, `flatten.ts`, `install.ts`, `session.ts`, `clock.ts`, `types.ts` — Hub API client, SSE live stream + stale watchdog, hash router, and pure data/formatting helpers. [V]

## Gotchas

- Keep `formatPct(undefined)` / `formatBytes(undefined)` returning `'none'` in `src/lib/format.ts` (tested contract); render `—` in Vue templates for missing cells. [V]
- Always run `npm run build` after UI edits so `internal/web/dist` stays in sync with `web/src/` before committing. [V]
- `vite.config.ts` must keep `changeOrigin: false` on the `/api` proxy so Vite preserves `Host: localhost:5173` matching browser `Origin` for `kite-hub`'s `sameOrigin` guard. [V]
- On Windows with `core.autocrlf=true`, ensure `web/` source files use LF line endings before running `npm run build`, because `@vitejs/plugin-vue` hashes SFC source bytes into `data-v-*` IDs and asset filenames and Linux CI enforces exact `internal/web/dist` parity. [V]

### 2026-12-30 (Restrained chrome & accurate uptime) — Restored plain `Kite` wordmark, kept a single live green status dot in the navbar only, removed redundant section/KPI/card dots and header chips, formatted multi-day uptime with days/hours/minutes (`formatUptime`) [V: `npm test` 79/79 passed, `npm run build` clean, `npm run size` under 150 KB]
### 2026-12-30 (Pre-PR security & CI hardening) — Hardened `App.vue` logout teardown (`try/finally` always clears auth/stream), added `429` rate-limit handling and password-ref clearing in `ChangePassword.vue`, restricted `LoginView.vue` post-login hash redirect to internal `#/` paths and cleared password ref, fixed swapped RX/TX arrows in `OverviewTable.vue`, and normalized `internal/web/dist/index.html` to LF so Linux CI bundle-parity check passes [V: `npm test`, `npm run build`, `npm run size`, `go vet ./...`, `go test ./...`]
