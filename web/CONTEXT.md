# Web Dashboard (`web/`)

Vue 3 + TypeScript + Vite + uPlot single-page dashboard for Kite. Builds directly into `internal/web/dist` (embedded into `kite-hub` via Go `embed`) under a strict 150 KB gzipped JS+CSS budget (`npm run size`). [V]

## Commands & Prerequisites

- `cd web && npm install` — install dependencies (`vue`, `uplot`, `vite`, `vitest`, `vue-tsc`). [V]
- `npm run dev` — starts Vite HMR dev server on `http://localhost:5173/`, proxying `/api` to `http://127.0.0.1:8420`. [V]
- `npm test` — runs Vitest unit tests under `src/**/*.test.ts`. [V]
- `npm run build` — runs `vue-tsc --noEmit && vite build` into `../internal/web/dist`. [V]
- `npm run size` — enforces the 150 KB gzipped JS+CSS budget via `scripts/check-size.mjs`. [V]

## Architecture & Key Files

### Shell & Styling
- `src/theme.css` — Dark (default) and light CSS custom properties (`[data-theme='dark'|'light']`), neutral graphite/paper surface ramp, semantic status tokens (`--ok`, `--warn`, `--crit` + soft fills), shared button variants (`.btn-primary`, `.btn-ghost`, `.btn-danger`, `.btn-danger-solid`, `.btn-icon`), `:disabled` and `:focus-visible` states, form controls, `<kbd>`, and reduced-motion rules. [V]
- `src/App.vue` — Sticky 1400px-aligned header with Kite mark, SSE connection badge (`Live` / `Reconnecting`), icon theme toggle, account dropdown menu (`Change password`, `Sign out`, role badge), session boot indicator, view router (`login` / `overview` / `machine`), and tabular footer. [V]
- `src/components/Icon.vue` — Inline 16x16 SVG icon set (`1.5px` stroke, zero external icon packages) used across navigation, controls, modals, and tables. [V]

### Views & Modals
- `src/components/LoginView.vue` — Sign-in form with full-width primary submit, disabled/busy states, inline alert banner, and initial no-accounts setup card with one-click CLI command copy. [V]
- `src/components/OverviewTable.vue` — Fleet overview with summary header (online/offline/attention counts), `/` search filter, status filter (`All` / `Online` / `Offline`), sortable metric columns, link-based rows (supports Ctrl/Cmd/middle-click and keyboard navigation), aligned meter bars with `warn`/`crit` thresholds, failed-service pills, and responsive 2-line cards below `640px`. [V]
- `src/components/MachineDetail.vue` — Per-machine workspace with breadcrumb, machine switcher dropdown, range segmented control (`Live`, `1h`, `24h`, `7d` + keyboard shortcuts `1`–`4`), 4-cell hairline KPI summary strip, synced chart grid with per-core header toggle and per-chart `Reset zoom` buttons, inline search for Containers and Services, scope filters, Disk/Network tables, and danger zone with modal confirmation. [V]
- `src/components/Chart.vue` — uPlot wrapper with `uPlot.sync` crosshair synchronization across charts on a page, dashed horizontal gridlines, subtle area tint for single-series unbanded plots, header hover readout emission (`hover`), drag-zoom tracking (`zoomChange`), `resetZoom()` expose, double-click reset, ResizeObserver, theme MutationObserver, and hidden-tab redraw deferral. [V]
- `src/components/DataTable.vue` — Sortable table with `aria-sort`, SVG sort indicators, status badge rendering (`ok`/`warn`/`crit`/`muted`), threshold-colored usage bars (`barThreshold`), row dimming, and incremental `Show more` / `Show all` / `Show less` pagination. [V]
- `src/components/AddMachine.vue` — Modal dialog with segmented platform selector (`Linux`, `Windows`, `Docker`), hub/name validation, copy bar on install command, and live waiting-to-online detection over SSE. [V]
- `src/components/ChangePassword.vue` — Modal dialog with real-time 12-character minimum and password-match indicators. [V]
- `src/components/ConfirmRemove.vue` — In-app destructive confirmation dialog replacing browser `confirm()` for admin machine deletion. [V]

### Libraries (`src/lib/`)
- `api.ts` — Fetch wrapper for `/api/v1/*` with automatic 401 session-clear and login redirect, plus 64-key batching for `/series`. [V]
- `store.ts` — Reactive machine/session state and EventSource SSE stream (`api/v1/stream`) with stale-socket watchdog and reconnect counter. [V]
- `router.ts` — Hash router (`#/`, `#/login`, `#/m/<name>?r=<range>`). [V]
- `overview.ts`, `series.ts`, `format.ts`, `flatten.ts`, `install.ts`, `session.ts`, `clock.ts`, `types.ts` — Pure TypeScript data shaping, chart specs, gap/band alignment, live rolling buffer, formatters, and install command builders (covered by 72 Vitest unit tests). [V]

## Gotchas

- Keep `formatPct(undefined)` / `formatBytes(undefined)` returning `'none'` in `src/lib/format.ts` (tested contract); render `—` in Vue templates for missing cells. [V]
- Always run `npm run build` after UI edits so `internal/web/dist` stays in sync with `web/src/` before committing. [V]
- `vite.config.ts` must configure `/api` proxy with `changeOrigin: false` (shorthand string targets default to `changeOrigin: true` in Vite, which rewrites `Host` to `127.0.0.1:8420` while keeping browser `Origin: http://localhost:5173`, causing `kite-hub`'s `sameOrigin` middleware to reject POST/DELETE with 403). [V]

### 2026-12-30 (UI/UX overhaul) — Upgraded design system, navigation shell, overview, detail workspace, modals, and charts [V: `npm test` 72/72 passed, `npm run build` clean, `npm run size` 73.2 KB / 150 KB, `lint.mjs --app` 0 FAIL]
