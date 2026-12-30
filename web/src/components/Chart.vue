<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import uPlot from 'uplot'
import 'uplot/dist/uPlot.min.css'
import { formatUnit, yRange } from '../lib/format'
import { alignSeries, type ChartSpec } from '../lib/series'

export interface HoverReadout {
  ts: number
  value: string
}

const props = withDefaults(
  defineProps<{
    spec: ChartSpec
    data: Record<string, number[][]>
    step: number
    band: boolean
    range: [number, number]
    syncKey?: string
    height?: number
  }>(),
  { syncKey: 'kite-detail', height: 176 },
)

const emit = defineEmits<{
  zoomChange: [zoomed: boolean]
  hover: [readout: HoverReadout | null]
}>()

const el = ref<HTMLDivElement>()
let plot: uPlot | null = null
let zoomed = false
let pending = false
let resizeObs: ResizeObserver | null = null
let themeObs: MutationObserver | null = null
let synced: uPlot.SyncPubSub | null = null

const PALETTE = ['--cpu', '--ram', '--gpu', '--c4', '--c5', '--c6']
const BINARY_INCRS = [0, 1, 2, 3, 4, 5].flatMap((e) => [1, 2, 4, 8, 16, 32, 64, 128, 256, 512].map((m) => m * 1024 ** e))
const COUNT_INCRS = [1, 2, 5, 10, 20, 25, 50, 100, 200, 250, 500, 1000]

function css(name: string): string {
  return getComputedStyle(document.documentElement).getPropertyValue(name).trim()
}

function aligned(): uPlot.AlignedData {
  return alignSeries(props.data, props.spec.series.map((s) => s.key), props.step, props.band) as uPlot.AlignedData
}

function setZoomed(next: boolean) {
  if (zoomed === next) return
  zoomed = next
  emit('zoomChange', next)
}

function resetZoom() {
  setZoomed(false)
  applyRange()
}

function singleSeriesUnbanded(): boolean {
  return !props.band && props.spec.series.length === 1
}

function formatHoverTime(ts: number): string {
  const d = new Date(ts * 1000)
  return d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' })
}

function build() {
  if (plot && synced) synced.unsub(plot)
  plot?.destroy()
  plot = null
  if (!el.value) return

  const muted = css('--muted')
  const grid = css('--line')
  const single = singleSeriesUnbanded()
  const series: uPlot.Series[] = [{ value: (_u, ts) => (ts ? formatHoverTime(ts) : '—') }]
  const bands: uPlot.Band[] = []

  props.spec.series.forEach((s, i) => {
    const color = css(PALETTE[i % PALETTE.length])
    series.push({
      label: s.label,
      stroke: color,
      width: 1.75,
      fill: single ? color + '18' : undefined,
      spanGaps: false,
      points: { show: false },
      value: (_u, v) => formatUnit(props.spec.unit, v) || '—',
    })
    if (props.band) {
      const avgIdx = series.length - 1
      series.push({
        label: `${s.label} peak`,
        stroke: 'transparent',
        width: 0,
        spanGaps: false,
        points: { show: false },
        value: (_u, v) => formatUnit(props.spec.unit, v) || '—',
      })
      bands.push({ series: [series.length - 1, avgIdx], fill: color + '2c' })
    }
  })

  const binary = props.spec.unit === 'bytes' || props.spec.unit === 'bps'
  const incrs = binary ? BINARY_INCRS : props.spec.unit === 'count' ? COUNT_INCRS : undefined

  synced = props.syncKey ? uPlot.sync(props.syncKey) : null

  const opts: uPlot.Options = {
    width: el.value.clientWidth,
    height: props.height,
    series,
    bands,
    legend: { show: !single },
    cursor: {
      drag: { x: true, y: false },
      sync: synced ? { key: synced.key, setSeries: false } : undefined,
    },
    scales: {
      x: { time: true },
      y: { range: (_u, min, max) => yRange(props.spec.unit, min ?? 0, max ?? 0) },
    },
    axes: [
      {
        stroke: muted,
        font: '11px ui-sans-serif, system-ui, sans-serif',
        grid: { show: false },
        ticks: { stroke: grid, width: 1, size: 4 },
      },
      {
        stroke: muted,
        font: '11px ui-sans-serif, system-ui, sans-serif',
        grid: { stroke: grid, width: 1, dash: [3, 3] },
        ticks: { show: false },
        size: 72,
        incrs,
        values: (_u, vals) => vals.map((v) => formatUnit(props.spec.unit, v)),
      },
    ],
    hooks: {
      setSelect: [
        (u) => {
          if (u.select.width > 0) setZoomed(true)
        },
      ],
      setCursor: [
        (u) => {
          const idx = u.cursor.idx
          if (idx === null || idx === undefined) {
            emit('hover', null)
            return
          }
          const ts = u.data[0]?.[idx]
          const val = u.data[1]?.[idx]
          if (ts === undefined || ts === null) {
            emit('hover', null)
            return
          }
          const formatted = formatUnit(props.spec.unit, val)
          emit('hover', { ts, value: formatted || '—' })
        },
      ],
    },
  }

  plot = new uPlot(opts, aligned(), el.value)
  if (synced) synced.sub(plot)
  plot.over.addEventListener('dblclick', resetZoom)
  applyRange()
}

function applyRange() {
  if (!plot || zoomed) return
  plot.setScale('x', { min: props.range[0], max: props.range[1] })
}

function update() {
  if (document.hidden) {
    pending = true
    return
  }
  pending = false
  if (!plot) return
  plot.setData(aligned(), false)
  applyRange()
}

function onVisible() {
  if (!document.hidden && pending) update()
}

onMounted(() => {
  build()
  resizeObs = new ResizeObserver(() => {
    if (plot && el.value) plot.setSize({ width: el.value.clientWidth, height: props.height })
  })
  if (el.value) resizeObs.observe(el.value)
  themeObs = new MutationObserver(build)
  themeObs.observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] })
  document.addEventListener('visibilitychange', onVisible)
})

onBeforeUnmount(() => {
  resizeObs?.disconnect()
  themeObs?.disconnect()
  document.removeEventListener('visibilitychange', onVisible)
  if (plot && synced) synced.unsub(plot)
  plot?.destroy()
  plot = null
})

watch(() => [props.data, props.range], update, { deep: false })
watch(
  () => [props.band, props.spec],
  () => {
    setZoomed(false)
    emit('hover', null)
    build()
  },
)

defineExpose({ resetZoom })
</script>

<template>
  <div ref="el" class="chart"></div>
</template>

<style scoped>
.chart {
  width: 100%;
  min-height: 176px;
}

.chart :deep(.u-legend) {
  font-size: 12px;
  color: var(--muted);
  text-align: left;
  padding-top: 6px;
}

.chart :deep(.u-legend th),
.chart :deep(.u-legend td) {
  padding: 1px 6px 1px 0;
}

.chart :deep(.u-legend .u-value) {
  color: var(--text);
  font-variant-numeric: tabular-nums;
}

.chart :deep(.u-select) {
  background: color-mix(in srgb, var(--cpu) 16%, transparent);
}

.chart :deep(.u-cursor-x),
.chart :deep(.u-cursor-y) {
  border-color: var(--line-strong);
}
</style>
