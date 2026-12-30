<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, ref, shallowRef, watch } from 'vue'
import Chart, { type HoverReadout } from './Chart.vue'
import ConfirmRemove from './ConfirmRemove.vue'
import DataTable, { type Column, type Tone } from './DataTable.vue'
import Icon from './Icon.vue'
import { api, HttpError } from '../lib/api'
import { formatBytes, formatPct, formatRate, formatUnit, formatUptime, formatWatts, platformLabel } from '../lib/format'
import { level, livePointFromFrame, scopeLabel, serviceSummary, sortMachines } from '../lib/overview'
import { go, machinePath, RANGES, type Range } from '../lib/router'
import { chartSpecs, isIdle, LiveBuffer, type ChartSpec } from '../lib/series'
import { isAdmin } from '../lib/session'
import { onSample, removeMachine, store } from '../lib/store'

const props = defineProps<{ name: string; range: Range }>()

const LIVE_WINDOW = 900
const RANGE_SEC: Record<Exclude<Range, 'live'>, number> = { '1h': 3600, '24h': 86400, '7d': 7 * 86400 }

const specs = shallowRef<ChartSpec[]>([])
const data = shallowRef<Record<string, number[][]>>({})
const step = ref(5)
const band = ref(false)
const win = ref<[number, number]>([0, 0])
const notFound = ref(false)
const error = ref('')
const loading = ref(true)
const showCores = ref(false)
const confirmingRemove = ref(false)
const removing = ref(false)
const serviceQuery = ref('')
const containerQuery = ref('')
const zoomedCharts = reactive<Record<string, boolean>>({})
const hoverReadouts = reactive<Record<string, HoverReadout | null>>({})
const chartRefs = new Map<string, InstanceType<typeof Chart>>()

const machine = computed(() => store.machines[props.name])
const latest = computed(() => machine.value?.latest)
const allMachines = computed(() => sortMachines(Object.values(store.machines)))

let unsubscribe: (() => void) | null = null
let generation = 0

function setChartRef(id: string, inst: unknown) {
  if (inst) chartRefs.set(id, inst as InstanceType<typeof Chart>)
  else chartRefs.delete(id)
}

function resetChartZoom(id: string) {
  chartRefs.get(id)?.resetZoom()
}

function onZoomChange(id: string, z: boolean) {
  zoomedCharts[id] = z
}

function onHover(id: string, r: HoverReadout | null) {
  hoverReadouts[id] = r
}

function clearInteractiveState() {
  for (const k of Object.keys(zoomedCharts)) delete zoomedCharts[k]
  for (const k of Object.keys(hoverReadouts)) delete hoverReadouts[k]
}

async function load() {
  const gen = ++generation
  unsubscribe?.()
  unsubscribe = null
  loading.value = true
  error.value = ''
  notFound.value = false
  clearInteractiveState()
  try {
    const keys = await api.getKeys(props.name)
    const sp = chartSpecs(keys)
    const wanted = sp.flatMap((s) => s.series.map((x) => x.key))
    const now = Date.now() / 1000
    if (props.range === 'live') {
      const resp = await api.getSeries(props.name, wanted, now - LIVE_WINDOW, now, 'raw')
      if (gen !== generation) return
      const buf = new LiveBuffer(LIVE_WINDOW)
      buf.seed(resp)
      const publish = () => {
        data.value = Object.fromEntries(wanted.map((k) => [k, buf.series(k)]))
        const end = Math.max(buf.latest, Date.now() / 1000)
        win.value = [end - LIVE_WINDOW, end]
      }
      step.value = resp.step || machine.value?.interval_sec || 5
      band.value = false
      specs.value = sp
      publish()
      unsubscribe = onSample((f) => {
        if (f.machine !== props.name) return
        const p = livePointFromFrame(f)
        buf.push(p.ts, p.values)
        publish()
      })
    } else {
      const span = RANGE_SEC[props.range]
      const resp = await api.getSeries(props.name, wanted, now - span, now)
      if (gen !== generation) return
      step.value = resp.step
      band.value = resp.resolution !== 'raw'
      specs.value = sp
      data.value = resp.series
      win.value = [now - span, now]
    }
  } catch (e) {
    if (gen !== generation) return
    if (e instanceof HttpError && e.status === 404) notFound.value = true
    else if (!(e instanceof HttpError && e.status === 401)) error.value = 'Could not load data from the hub.'
  } finally {
    if (gen === generation) loading.value = false
  }
}

watch(() => [props.name, props.range], load, { immediate: true })
watch(
  () => props.name,
  () => {
    scopeFilter.value = ''
    serviceQuery.value = ''
    containerQuery.value = ''
  },
)
watch(
  () => store.reconnects,
  () => {
    if (props.range === 'live') load()
  },
)

function onKey(e: KeyboardEvent) {
  if (confirmingRemove.value) return
  const tag = (e.target as HTMLElement | null)?.tagName
  if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT') return
  const idx = ['1', '2', '3', '4'].indexOf(e.key)
  if (idx !== -1 && RANGES[idx] !== props.range) {
    go(machinePath(props.name, RANGES[idx]))
  }
}

onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => {
  generation++
  unsubscribe?.()
  window.removeEventListener('keydown', onKey)
})

const withData = computed(() => specs.value.filter((s) => s.series.some((x) => (data.value[x.key]?.length ?? 0) > 0)))
const idleNets = computed(() => withData.value.filter((s) => s.id.startsWith('net:') && isIdle(s, data.value)))
const visible = computed(() => withData.value.filter((s) => !idleNets.value.includes(s)))
const mainCharts = computed(() => visible.value.filter((s) => !s.collapsed))
const coreChart = computed(() => visible.value.find((s) => s.collapsed))

function current(s: ChartSpec): string {
  const last = (key: string) => data.value[key]?.at(-1)?.[1]
  if (s.id === 'memory' && last('mem.total') !== undefined) {
    return `${formatBytes(last('mem.used'))} / ${formatBytes(last('mem.total'))}`
  }
  return formatUnit(s.unit, last(s.series[0].key)) || '—'
}

function hoverTimeLabel(ts: number): string {
  return new Date(ts * 1000).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' })
}

function headerReading(s: ChartSpec): string {
  const h = hoverReadouts[s.id]
  if (h && !band.value && s.series.length === 1) return h.value
  return current(s)
}

interface KpiCell {
  label: string
  value: string
  sub?: string
  tone?: 'ok' | 'warn' | 'crit'
}

const kpis = computed<KpiCell[]>(() => {
  const s = latest.value
  if (!s) return []
  const out: KpiCell[] = []

  const cpuPct = s.cpu?.total_pct
  out.push({
    label: 'CPU',
    value: cpuPct !== undefined ? formatPct(cpuPct) : '—',
    sub:
      s.cpu?.temp_c !== undefined
        ? `${Math.round(s.cpu.temp_c)}°C`
        : s.cpu?.freq_mhz
          ? `${(s.cpu.freq_mhz / 1000).toFixed(2)} GHz`
          : undefined,
    tone: level(cpuPct),
  })

  const mem = s.memory
  const memPct = mem && mem.total_bytes > 0 ? (mem.used_bytes / mem.total_bytes) * 100 : undefined
  out.push({
    label: 'Memory',
    value: memPct !== undefined ? formatPct(memPct) : '—',
    sub: mem && mem.total_bytes > 0 ? `${formatBytes(mem.used_bytes)} / ${formatBytes(mem.total_bytes)}` : undefined,
    tone: level(memPct),
  })

  const gpus = s.gpus ?? []
  const utils = gpus.map((g) => g.util_pct).filter((v): v is number => v !== undefined)
  if (utils.length) {
    const top = Math.max(...utils)
    const g0 = gpus[0]
    const subParts: string[] = []
    if (g0.vram_used_bytes !== undefined && g0.vram_total_bytes) {
      subParts.push(`${formatBytes(g0.vram_used_bytes)} / ${formatBytes(g0.vram_total_bytes)}`)
    }
    if (g0.temp_c !== undefined) subParts.push(`${Math.round(g0.temp_c)}°C`)
    out.push({ label: 'GPU', value: formatPct(top), sub: subParts.join(' · ') || g0.name, tone: level(top) })
  } else if (s.battery) {
    out.push({
      label: 'Battery',
      value: `${Math.round(s.battery.percent)}%`,
      sub:
        s.battery.watts !== undefined
          ? `${s.battery.state} · ${formatWatts(Math.abs(s.battery.watts))}`
          : s.battery.state,
      tone: s.battery.percent <= 15 ? 'crit' : s.battery.percent <= 25 ? 'warn' : 'ok',
    })
  } else if (s.power?.cpu_w !== undefined || s.power?.platform_w !== undefined) {
    const w = s.power.platform_w ?? s.power.cpu_w
    out.push({
      label: 'Power',
      value: formatWatts(w),
      sub: s.power.platform_w !== undefined ? 'Platform draw' : 'CPU package',
    })
  } else if (s.system_temp_c !== undefined) {
    out.push({ label: 'System temp', value: `${Math.round(s.system_temp_c)}°C`, sub: 'Motherboard sensor' })
  }

  let fullest: { pct: number; mount: string; used: number; total: number } | null = null
  for (const d of s.disks ?? []) {
    if (d.total_bytes <= 0) continue
    const pct = (d.used_bytes / d.total_bytes) * 100
    if (!fullest || pct > fullest.pct) {
      fullest = { pct, mount: d.mount, used: d.used_bytes, total: d.total_bytes }
    }
  }
  if (fullest) {
    out.push({
      label: `Fullest disk (${fullest.mount})`,
      value: `${Math.round(fullest.pct)}%`,
      sub: `${formatBytes(fullest.used)} / ${formatBytes(fullest.total)}`,
      tone: level(fullest.pct),
    })
  }

  return out
})

function containerTone(v: string): Tone {
  if (v === 'running') return 'ok'
  if (v === 'restarting' || v === 'paused') return 'warn'
  if (v === 'dead') return 'crit'
  return 'muted'
}

function serviceTone(v: string): Tone {
  if (v === 'active') return 'ok'
  if (v === 'failed') return 'crit'
  if (v === 'activating' || v === 'reloading') return 'warn'
  return 'muted'
}

const containerCols: Column[] = [
  { key: 'name', label: 'Container' },
  { key: 'state', label: 'State', status: (v) => containerTone(String(v ?? '')) },
  { key: 'cpu_pct', label: 'CPU', numeric: true, format: (v) => (v === undefined ? '' : `${v.toFixed(1)}%`) },
  { key: 'mem_bytes', label: 'Memory', numeric: true, format: (v) => (v === undefined ? '' : formatBytes(v)) },
  { key: 'image', label: 'Image', mono: true },
]
const allContainers = computed(() => latest.value?.docker?.containers ?? [])
const containers = computed(() => {
  const q = containerQuery.value.trim().toLowerCase()
  if (!q) return allContainers.value
  return allContainers.value.filter((c) => c.name.toLowerCase().includes(q) || c.image.toLowerCase().includes(q))
})

const diskCols: Column[] = [
  { key: 'mount', label: 'Mount', mono: true },
  { key: 'device', label: 'Device', mono: true },
  {
    key: 'pct',
    label: 'Used',
    numeric: true,
    bar: 'pct',
    barThreshold: true,
    format: (_v, r) => `${formatBytes(r.used_bytes)} / ${formatBytes(r.total_bytes)} (${formatPct(r.pct)})`,
  },
]
const disks = computed(() =>
  (latest.value?.disks ?? []).map((d) => ({ ...d, pct: d.total_bytes ? (d.used_bytes / d.total_bytes) * 100 : 0 })),
)

const serviceCols: Column[] = [
  { key: 'name', label: 'Service', mono: true },
  { key: 'scope', label: 'Scope', format: (_v, r) => scopeLabel(r) },
  { key: 'active_state', label: 'State', status: (v) => serviceTone(String(v ?? '')) },
  { key: 'sub_state', label: 'Sub' },
  { key: 'description', label: 'Description' },
]
const svc = computed(() => serviceSummary(latest.value?.systemd?.services))
const scopeFilter = ref('')
const scopedServices = computed(() =>
  scopeFilter.value ? svc.value.rows.filter((s) => (s.scope ?? 'system') === scopeFilter.value) : svc.value.rows,
)
const services = computed(() => {
  const q = serviceQuery.value.trim().toLowerCase()
  if (!q) return scopedServices.value
  return scopedServices.value.filter(
    (s) => s.name.toLowerCase().includes(q) || (s.description ?? '').toLowerCase().includes(q),
  )
})
const servicesNote = computed(() => latest.value?.unavailable?.systemd ?? '')
const runningServices = computed(() => scopedServices.value.filter((s) => s.order === 2).length)
const failedServices = computed(() => scopedServices.value.filter((s) => s.order === 0).length)

const netCols: Column[] = [
  { key: 'name', label: 'Interface', mono: true },
  { key: 'rx_bps', label: 'In', numeric: true, format: (v) => formatRate(v) },
  { key: 'tx_bps', label: 'Out', numeric: true, format: (v) => formatRate(v) },
]
const nets = computed(() => latest.value?.net ?? [])

function switchMachine(e: Event) {
  const target = (e.target as HTMLSelectElement).value
  if (target && target !== props.name) go(machinePath(target, props.range))
}

async function confirmRemove() {
  removing.value = true
  try {
    await api.deleteMachine(props.name)
    removeMachine(props.name)
    confirmingRemove.value = false
    go('#/')
  } catch {
    confirmingRemove.value = false
    error.value = 'Could not remove the machine.'
  } finally {
    removing.value = false
  }
}
</script>

<template>
  <ConfirmRemove
    v-if="confirmingRemove"
    :name="name"
    :busy="removing"
    @cancel="confirmingRemove = false"
    @confirm="confirmRemove"
  />

  <div v-if="notFound" class="center">
    <h2>Machine “{{ name }}” not found</h2>
    <p class="muted">It may have been removed or has not reported to this hub yet.</p>
    <a href="#/" class="back-btn">
      <Icon name="arrow-left" :size="14" />
      <span>Back to machines</span>
    </a>
  </div>

  <div v-else class="detail">
    <header class="head">
      <div class="head-top">
        <div class="crumb-row">
          <a href="#/" class="back">
            <Icon name="arrow-left" :size="14" />
            <span>Machines</span>
          </a>
          <span class="slash">/</span>
          <span class="dot" :class="machine?.online ? 'on' : 'down'"></span>
          <h1>{{ name }}</h1>
          <span v-if="machine && !machine.online" class="state-pill off">Offline</span>
        </div>

        <div class="head-controls">
          <select
            v-if="allMachines.length > 1"
            class="switcher"
            aria-label="Switch machine"
            :value="name"
            @change="switchMachine"
          >
            <option v-for="m in allMachines" :key="m.name" :value="m.name">
              {{ m.name }}{{ m.online ? '' : ' (offline)' }}
            </option>
          </select>

          <nav class="seg" aria-label="Time range">
            <a
              v-for="(r, i) in RANGES"
              :key="r"
              :href="machinePath(name, r)"
              :class="{ act: r === range, busy: loading && r === range }"
              :title="`Shortcut: ${i + 1}`"
            >
              <i v-if="r === 'live' && range === 'live'" class="live-dot"></i>
              <span>{{ r === 'live' ? 'Live' : r }}</span>
            </a>
          </nav>
        </div>
      </div>

      <p v-if="latest" class="meta muted num">
        <span>{{ platformLabel(latest) }}</span>
        <template v-if="latest.cpu?.model">
          <span class="sep">·</span>
          <span>{{ latest.cpu.model }}</span>
        </template>
        <template v-if="latest.uptime_sec">
          <span class="sep">·</span>
          <span>Up {{ formatUptime(latest.uptime_sec) }}</span>
        </template>
        <template v-if="latest.agent_version">
          <span class="sep">·</span>
          <span>Agent {{ latest.agent_version }}</span>
        </template>
      </p>
    </header>

    <section v-if="kpis.length" class="kpi-strip" :style="{ '--cols': kpis.length }">
      <div v-for="k in kpis" :key="k.label" class="kpi" :class="k.tone">
        <span class="kpi-lbl muted">{{ k.label }}</span>
        <strong class="kpi-val num">{{ k.value }}</strong>
        <span v-if="k.sub" class="kpi-sub muted num">{{ k.sub }}</span>
      </div>
    </section>

    <p v-if="error" class="err-box" role="alert">
      <Icon name="alert" :size="15" />
      <span>{{ error }}</span>
    </p>

    <section v-else-if="loading && !specs.length" class="grid">
      <div v-for="n in 4" :key="n" class="panel skel-card">
        <div class="skel-bar title"></div>
        <div class="skel-bar body"></div>
      </div>
    </section>

    <div v-else-if="!mainCharts.length && !loading" class="panel empty-range">
      <p class="muted">No metric samples recorded in this time range.</p>
    </div>

    <section v-if="mainCharts.length" class="grid" :class="{ refreshing: loading }">
      <div v-for="s in mainCharts" :key="s.id + range" class="panel">
        <div class="panel-head">
          <div class="panel-title">
            <h2>{{ s.title }}</h2>
            <span v-if="hoverReadouts[s.id] && !band && s.series.length === 1" class="hover-ts muted num">
              {{ hoverTimeLabel(hoverReadouts[s.id]!.ts) }}
            </span>
          </div>

          <div class="panel-right">
            <button
              v-if="zoomedCharts[s.id]"
              class="mini-btn"
              title="Reset zoom (or double-click chart)"
              @click="resetChartZoom(s.id)"
            >
              <Icon name="reset" :size="12" />
              <span>Reset zoom</span>
            </button>
            <button
              v-if="s.id === 'cpu' && coreChart"
              class="mini-btn"
              :class="{ act: showCores }"
              @click="showCores = !showCores"
            >
              {{ showCores ? 'Hide cores' : 'Per-core' }}
            </button>
            <span class="cur num">{{ headerReading(s) }}</span>
          </div>
        </div>

        <Chart
          :ref="(inst) => setChartRef(s.id, inst)"
          :spec="s"
          :data="data"
          :step="step"
          :band="band"
          :range="win"
          @zoom-change="(z) => onZoomChange(s.id, z)"
          @hover="(r) => onHover(s.id, r)"
        />

        <div v-if="s.id === 'cpu' && coreChart && showCores" class="subchart">
          <div class="subchart-head">
            <span class="muted">Per-core utilisation</span>
            <button v-if="zoomedCharts[coreChart.id]" class="mini-btn" @click="resetChartZoom(coreChart.id)">
              <Icon name="reset" :size="12" />
              <span>Reset zoom</span>
            </button>
          </div>
          <Chart
            :ref="(inst) => setChartRef(coreChart!.id, inst)"
            :spec="coreChart"
            :data="data"
            :step="step"
            :band="band"
            :range="win"
            :height="156"
            @zoom-change="(z) => onZoomChange(coreChart!.id, z)"
          />
        </div>
      </div>
    </section>

    <p v-if="idleNets.length" class="muted idle">
      Hidden idle interfaces (&lt; 1 KB/s): <span class="mono">{{ idleNets.map((s) => s.id.slice(4)).join(', ') }}</span>
    </p>

    <section v-if="latest?.docker" class="panel">
      <div class="panel-head table-head">
        <div class="panel-title">
          <h2>Containers</h2>
          <span class="muted meta-count num">
            {{ allContainers.filter((c) => c.state === 'running').length }} / {{ allContainers.length }} running
          </span>
        </div>
        <div v-if="allContainers.length > 4" class="inline-search">
          <Icon name="search" :size="13" class="inline-ic" />
          <input v-model="containerQuery" type="search" placeholder="Filter containers" aria-label="Filter containers" />
        </div>
      </div>
      <DataTable
        :columns="containerCols"
        :rows="containers"
        :dim="(r) => r.state !== 'running'"
        initial-sort="name"
        empty-text="No matching containers."
      />
    </section>

    <section v-if="svc.total || servicesNote" class="panel">
      <div class="panel-head table-head">
        <div class="panel-title">
          <h2>Services</h2>
          <template v-if="svc.total">
            <span class="muted meta-count num">{{ runningServices }} / {{ scopedServices.length }} running</span>
            <span v-if="failedServices" class="badge crit num">{{ failedServices }} failed</span>
          </template>
        </div>

        <div class="table-controls">
          <div v-if="svc.total > 5" class="inline-search">
            <Icon name="search" :size="13" class="inline-ic" />
            <input v-model="serviceQuery" type="search" placeholder="Filter services" aria-label="Filter services" />
          </div>
          <div v-if="svc.scopes.length > 1" class="scope-seg" role="group" aria-label="Service scope">
            <button v-for="f in ['', ...svc.scopes]" :key="f" :class="{ act: scopeFilter === f }" @click="scopeFilter = f">
              {{ f === '' ? 'All' : f }}
            </button>
          </div>
        </div>
      </div>

      <p v-if="servicesNote" class="muted note">
        {{ svc.total ? 'Not everything could be read: ' : 'Could not read services: ' }}{{ servicesNote }}
      </p>
      <DataTable
        v-if="svc.total"
        :columns="serviceCols"
        :rows="services"
        :dim="(r) => r.active_state !== 'active'"
        initial-sort="order"
        :max-rows="10"
        :reset-key="`${name}:${scopeFilter}:${serviceQuery}`"
        empty-text="No matching services."
      />
    </section>

    <div v-if="disks.length || nets.length" class="two">
      <section v-if="disks.length" class="panel">
        <div class="panel-head table-head">
          <h2>Disks</h2>
        </div>
        <DataTable :columns="diskCols" :rows="disks" initial-sort="mount" />
      </section>
      <section v-if="nets.length" class="panel">
        <div class="panel-head table-head">
          <h2>Network</h2>
        </div>
        <DataTable :columns="netCols" :rows="nets" initial-sort="name" />
      </section>
    </div>

    <section v-if="isAdmin(store.session)" class="danger-zone">
      <div>
        <h3>Remove machine</h3>
        <p class="muted">Delete {{ name }} and all recorded history from this hub.</p>
      </div>
      <button class="btn-danger" @click="confirmingRemove = true">
        <Icon name="trash" :size="14" />
        <span>Remove machine</span>
      </button>
    </section>
  </div>
</template>

<style scoped>
.detail {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.head {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.head-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

.crumb-row {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
  flex-wrap: wrap;
}

.back {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  text-decoration: none;
  font-size: 13px;
  color: var(--muted);
  transition: color var(--t-fast);
}

.back:hover {
  color: var(--text);
}

.slash {
  color: var(--line-strong);
  font-size: 14px;
}

h1 {
  font-size: 22px;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0;
}

.dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  display: inline-block;
  flex: none;
}

.dot.on {
  background: var(--ok);
}

.dot.down {
  background: var(--faint);
}

.state-pill.off {
  font-size: 11px;
  font-weight: 500;
  color: var(--muted);
  background: var(--raised);
  border: 1px solid var(--line);
  border-radius: 999px;
  padding: 1px 8px;
}

.head-controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.switcher {
  height: 32px;
  padding: 0 10px;
  font-size: 13px;
  background: var(--panel);
  border-color: var(--line-strong);
}

.seg {
  display: inline-flex;
  padding: 2px;
  gap: 2px;
  background: var(--panel);
  border: 1px solid var(--line-strong);
  border-radius: var(--r-sm);
}

.seg a {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 26px;
  padding: 0 11px;
  text-decoration: none;
  color: var(--muted);
  font-size: 12px;
  font-weight: 500;
  border-radius: 4px;
  transition: color var(--t-fast), background-color var(--t-fast);
}

.seg a:hover {
  color: var(--text);
}

.seg a.act {
  background: var(--raised);
  color: var(--text);
}

.seg a.busy {
  opacity: 0.7;
}

.live-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--ok);
}

.meta {
  margin: 0;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 7px;
  flex-wrap: wrap;
}

.sep {
  color: var(--line-strong);
}

.kpi-strip {
  display: grid;
  grid-template-columns: repeat(var(--cols, 4), minmax(0, 1fr));
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: var(--r-md);
  overflow: hidden;
}

.kpi {
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: 14px 16px;
  border-right: 1px solid var(--line);
  min-width: 0;
}

.kpi:last-child {
  border-right: 0;
}

.kpi-lbl {
  font-size: 12px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.kpi-val {
  font-size: 22px;
  font-weight: 600;
  letter-spacing: -0.02em;
  line-height: 1.2;
}

.kpi-sub {
  font-size: 12px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.kpi.warn .kpi-val {
  color: var(--warn);
}

.kpi.crit .kpi-val {
  color: var(--crit);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 480px), 1fr));
  gap: 14px;
  transition: opacity var(--t-fast);
}

.grid.refreshing {
  opacity: 0.65;
}

.panel {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: var(--r-md);
  padding: 14px 16px;
  min-width: 0;
}

.panel-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 10px;
}

.panel-head.table-head {
  margin-bottom: 8px;
}

.panel-title {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
  flex-wrap: wrap;
}

.panel-right {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: auto;
}

h2 {
  font-size: 13px;
  font-weight: 600;
  margin: 0;
}

.hover-ts {
  font-size: 11px;
}

.cur {
  font-size: 14px;
  font-weight: 600;
}

.mini-btn {
  height: 24px;
  padding: 0 8px;
  font-size: 11px;
  color: var(--muted);
}

.mini-btn.act {
  background: var(--raised);
  color: var(--text);
  border-color: var(--muted);
}

.subchart {
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid var(--line);
}

.subchart-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
  font-size: 12px;
}

.meta-count {
  font-size: 12px;
}

.table-controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.inline-search {
  position: relative;
  display: flex;
  align-items: center;
}

.inline-ic {
  position: absolute;
  left: 9px;
  color: var(--faint);
  pointer-events: none;
}

.inline-search input {
  height: 28px;
  width: 190px;
  padding: 0 10px 0 28px;
  font-size: 12px;
}

.scope-seg {
  display: inline-flex;
  padding: 2px;
  gap: 2px;
  background: var(--bg);
  border: 1px solid var(--line-strong);
  border-radius: var(--r-sm);
}

.scope-seg button {
  height: 22px;
  padding: 0 8px;
  border: 0;
  background: transparent;
  color: var(--muted);
  font-size: 11px;
  border-radius: 4px;
}

.scope-seg button.act {
  background: var(--raised);
  color: var(--text);
}

.badge {
  font-size: 11px;
  font-weight: 500;
  border-radius: 999px;
  padding: 1px 8px;
}

.badge.crit {
  color: var(--crit);
  background: var(--crit-soft);
}

.two {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 420px), 1fr));
  gap: 14px;
  align-items: start;
}

.idle {
  font-size: 12px;
  margin: 0;
}

.note {
  font-size: 12px;
  margin: 0 0 8px;
  overflow-wrap: anywhere;
}

.err-box {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0;
  padding: 10px 14px;
  font-size: 13px;
  color: var(--crit);
  background: var(--crit-soft);
  border-radius: var(--r-md);
}

.empty-range {
  text-align: center;
  padding: 36px 16px;
}

.empty-range p {
  margin: 0;
  font-size: 13px;
}

.skel-card {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.skel-bar {
  background: var(--raised);
  border-radius: var(--r-sm);
}

.skel-bar.title {
  width: 140px;
  height: 16px;
}

.skel-bar.body {
  width: 100%;
  height: 176px;
}

.danger-zone {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  padding: 14px 16px;
  margin-top: 4px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: var(--r-md);
}

.danger-zone h3 {
  margin: 0;
  font-size: 13px;
  font-weight: 600;
}

.danger-zone p {
  margin: 2px 0 0;
  font-size: 12px;
}

.center {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  text-align: center;
  padding: 64px 16px;
}

.center h2 {
  font-size: 18px;
}

.center p {
  margin: 0 0 8px;
  font-size: 13px;
}

.back-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 32px;
  padding: 0 12px;
  border-radius: var(--r-sm);
  border: 1px solid var(--line-strong);
  background: var(--panel);
  text-decoration: none;
  font-size: 13px;
  font-weight: 500;
}

.back-btn:hover {
  background: var(--raised);
}

@media (max-width: 720px) {
  .kpi-strip {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .kpi {
    border-bottom: 1px solid var(--line);
  }
  .kpi:nth-child(2n) {
    border-right: 0;
  }
  .kpi:nth-last-child(-n + 2) {
    border-bottom: 0;
  }
  .inline-search input {
    width: 150px;
  }
}
</style>
