<script setup>
import HelpTooltip from '../HelpTooltip.vue'
import { runChartProgressiveSession } from "../../../utils/chartProgressiveSession.js"
import { progressiveChartEnabled } from "../../../utils/chartProgressiveScheduler.js"
import { chartGridSourceMask } from '../../../utils/chartGridSources.js'
import { isDailyWeatherField } from '../../../utils/weatherField.js'
import { computed, onMounted, onBeforeUnmount, reactive, ref, shallowRef, watch } from 'vue'
import { availableGridAttributeGroups, loadGridAttributeCatalog as fetchGridAttributeCatalog, loadActiveAttributeDatasets, GRID_ATTRIBUTE_CATALOG_CHANGED } from '../../../utils/gridAttributeCatalog.js'
import { ZoomIn, Loader2 } from 'lucide-vue-next'
import ChartDatasetTreeNode from './ChartDatasetTreeNode.vue'
import ChartLegend from './ChartLegend.vue'
import { errorMessage } from '../../../utils/http'
import { getGridVisualStyle } from '../../../utils/cesium/gridVisualStyle'
import {
  TRUE_ALTITUDE_QUERY_MODE,
  buildTrueAltitudeRegionPayload,
  compactMixedDisplayCells,
  toAirspaceMapCells,
  trueAltitudeQueryOptions,
} from '../../../utils/trueAltitudeGrid'
import {
  GRID_ATTRIBUTE_TOPICS,
  gridAttributeLodAggregation,
  gridAttributeLodAggregationLabel,
  keepGridAttributeLodEnabled,
  noiseGridColor,
} from '../../../utils/noiseGrid'
import {
  LOD13_BUILDING_DATASET_ID,
  buildChartDatasetTree,
  chartFeatureColor,
  chartDisplayClasses,
  chartFeatureDimensionLabel,
  chartFeatureDimensionMode,
  chartFeatureLabel,
  chartThemeLabel,
  featuresByGrid,
  horizontalGridCode,
  loadAvailableChartDatasets,
  queryChartFeatures,
  queryChartSourcePages,
} from '../../../utils/staticFeatures'

const props = defineProps({
  serviceName: {
    type: String,
    default: '空域网格化入库/查询服务'
  },
  functionName: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['close', 'showPoint', 'showGrid', 'get-view-bounds'])
const chartMode = computed(() => props.functionName === '航图要素网格查询')
const simplifiedChartQuery = ref(false)
const progressiveChartQuery = ref(false)
const progressiveSourceStatus = ref({})
const trueAltitudeMode = computed(() => props.functionName === '真高空域网格查询')
const trueAltitudeDatasetMode = computed(() => trueAltitudeMode.value || chartMode.value)

/** 高度快选：100, 200, 300, 400, 500, 600 */
const heightPresetOptions = [100, 200, 300, 400, 500, 600]
const airspaceOptions = [
  'Changsha_AIRSPACE',
  'Xiangtan_AIRSPACE',
  'Zhuzhou_AIRSPACE',
  'ZheJiang_AIRSPACE',
  'Deqing_Airspace',
]

const boundaryPresets = [
  {
    id: 'deqing-county',
    label: '德清县全县',
    bounds: {
      minLon: 119.75647058,
      maxLon: 120.33912664,
      minLat: 30.42811742,
      maxLat: 30.69754115,
    },
  },
  {
    id: 'core-area',
    label: '核心区',
    bounds: {
      minLon: 119.93881443,
      maxLon: 119.99562059,
      minLat: 30.50793512,
      maxLat: 30.55905185,
    },
  },
]

function onBottomPresetChange(event) {
  const val = event.target.value
  if (val !== '') {
    airspaceGridForm.bottom = Number(val)
  }
  event.target.selectedIndex = 0
}

function onTopPresetChange(event) {
  const val = event.target.value
  if (val !== '') {
    airspaceGridForm.top = Number(val)
  }
  event.target.selectedIndex = 0
}

function onMinAglPresetChange(event) {
  const val = event.target.value
  if (val !== '') airspaceGridForm.minAgl = Number(val)
  event.target.selectedIndex = 0
}

function onMaxAglPresetChange(event) {
  const val = event.target.value
  if (val !== '') airspaceGridForm.maxAgl = Number(val)
  event.target.selectedIndex = 0
}

const airspaceGridForm = reactive({
  level: 12,
  minLon: null,
  maxLon: null,
  minLat: null,
  maxLat: null,
  top: 600,
  bottom: 0,
  airspaceId: '',
  datasetId: '',
  minAgl: 0,
  maxAgl: 600,
})

const loading = ref(false)
const datasetLoading = ref(false)
const datasetError = ref('')
const trueAltitudeDatasets = ref([])
const error = ref('')
const result = ref(null)
const queryStats = ref(null)
const selectedGridAttributeCode = ref('')
const selectedAttributeLodAggregation = computed(() => gridAttributeLodAggregation(selectedGridAttributeCode.value))
const selectedAttributeLodAggregationLabel = computed(() => gridAttributeLodAggregationLabel(selectedGridAttributeCode.value))
const attributeCatalogItems = ref([])
const attributeCatalogLoading = ref(false)
const attributeCatalogError = ref('')
const attributeCatalogNotice = ref('')
let attributeCatalogController = null
let attributeCatalogPromise = null
const gridAttributeTopicGroups = computed(() => availableGridAttributeGroups(
  attributeCatalogItems.value, selectedTrueAltitudeDataset.value,
))

function stopAttributeCatalogLoad() {
  attributeCatalogController?.abort()
  attributeCatalogController = null
  attributeCatalogPromise = null
  attributeCatalogLoading.value = false
}

async function refreshQueryCatalog() {
  if (!chartMode.value) return false
  if (attributeCatalogPromise) return attributeCatalogPromise
  const controller = new AbortController()
  attributeCatalogController = controller
  attributeCatalogLoading.value = true
  attributeCatalogError.value = ''
  attributeCatalogPromise = (async () => {
    try {
      const [items, datasets] = await Promise.all([
        fetchGridAttributeCatalog({ signal: controller.signal }),
        loadActiveAttributeDatasets({ signal: controller.signal }),
      ])
      if (controller.signal.aborted || attributeCatalogController !== controller) return false
      attributeCatalogItems.value = items
      // 同步活动版本信息，保留用户已经填写的查询高度范围。
      trueAltitudeDatasets.value = datasets
      datasetError.value = ''
      if (!airspaceGridForm.datasetId) airspaceGridForm.datasetId = datasets[0]?.datasetId || ''
      return true
    } catch (err) {
      if (err?.name === 'AbortError' || attributeCatalogController !== controller) return false
      attributeCatalogError.value = (err?.message || '查询内容目录加载失败')
        + (attributeCatalogItems.value.length ? '；已保留上次成功加载的选项，查询前仍需重新验证目录。' : '')
      return false
    } finally {
      if (attributeCatalogController === controller) {
        attributeCatalogLoading.value = false
        attributeCatalogController = null
        attributeCatalogPromise = null
      }
    }
  })()
  return attributeCatalogPromise
}

onMounted(() => {
  window.addEventListener('focus', refreshQueryCatalog)
  window.addEventListener(GRID_ATTRIBUTE_CATALOG_CHANGED, refreshQueryCatalog)
})
onBeforeUnmount(() => {
  stopAttributeCatalogLoad()
  resetResultAggregation()
  chartDatasetRequest?.abort()
  cancelManualQuery()
  abortController?.abort()
  window.removeEventListener('focus', refreshQueryCatalog)
  window.removeEventListener(GRID_ATTRIBUTE_CATALOG_CHANGED, refreshQueryCatalog)
})
const weatherSurfaceTopic = computed(() => isDailyWeatherField(selectedGridAttributeCode.value))
const projectWeatherToAllHeights = ref(false)
const attributeTopicMode = computed(() => chartMode.value && Boolean(selectedGridAttributeCode.value))
const overlayChartEnabled = ref(false)
const overlayPaddingOptions = [0, 200, 500, 1000]
const overlayPaddingMeters = ref(500)
const overlayChartActive = computed(() => attributeTopicMode.value && overlayChartEnabled.value)
const chartSelectionRequired = computed(() => chartMode.value && (!attributeTopicMode.value || overlayChartActive.value))
const overlayStats = ref(null)
const overlayStatusLabels = { pending: '等待查询', loading: '查询中', success: '已完成', empty: '无结果', error: '查询失败', cancelled: '已取消' }

function overlaySelectionError() {
  if (!overlayChartActive.value) return ''
  if (!selectedDatasetIds.value.length) return '请至少勾选一种叠加的航图要素'
  if (!overlayPaddingOptions.includes(Number(overlayPaddingMeters.value))) return '请选择有效的静态要素外围扩展距离'
  const bottom = Number(airspaceGridForm.bottom)
  const top = Number(airspaceGridForm.top)
  if (!Number.isFinite(bottom) || !Number.isFinite(top) || bottom < 0 || bottom > top) {
    return '静态要素海拔范围必须满足 0 ≤ 最低海拔 ≤ 最高海拔'
  }
  return ''
}
// 米制距离近似换算为经纬度矩形外扩；不改变原格元及场属性查询范围。
function buildOverlayChartPolygon(polygon, paddingMeters) {
  if (!Number.isFinite(paddingMeters) || paddingMeters < 0 || paddingMeters > 1000) {
    throw new Error('静态要素外围扩展距离必须在 0–1000 米之间')
  }
  if (!Array.isArray(polygon) || polygon.length < 3 || polygon.some(point =>
    !Array.isArray(point) || point.length !== 2 || !point.every(Number.isFinite)
      || Math.abs(point[0]) > 180 || Math.abs(point[1]) > 90)) {
    throw new Error('查询范围必须包含有效的经纬度坐标')
  }
  const west = Math.min(...polygon.map(point => point[0]))
  const east = Math.max(...polygon.map(point => point[0]))
  const south = Math.min(...polygon.map(point => point[1]))
  const north = Math.max(...polygon.map(point => point[1]))
  if (west >= east || south >= north) throw new Error('查询范围必须具有有效面积')
  if (paddingMeters === 0) return polygon.map(point => [...point])
  const latitudePadding = paddingMeters / 6378137 * 180 / Math.PI
  const edgeLatitude = Math.max(Math.abs(south), Math.abs(north)) + latitudePadding
  if (edgeLatitude >= 90) throw new Error('外扩后的查询范围不能跨越极点')
  const longitudePadding = latitudePadding / Math.cos(edgeLatitude * Math.PI / 180)
  if (west - longitudePadding < -180 || east + longitudePadding > 180) {
    throw new Error('外扩后的查询范围不能跨越国际日期变更线')
  }
  return [
    [west - longitudePadding, south - latitudePadding],
    [east + longitudePadding, south - latitudePadding],
    [east + longitudePadding, north + latitudePadding],
    [west - longitudePadding, north + latitudePadding],
    [west - longitudePadding, south - latitudePadding],
  ]
}
const trueAltitudeQueryMode = computed(() => trueAltitudeMode.value || attributeTopicMode.value)
const trueAltitudeResolutionMode = ref(TRUE_ALTITUDE_QUERY_MODE.LOD)
const trueAltitudeLodEnabled = computed(
  () => trueAltitudeResolutionMode.value === TRUE_ALTITUDE_QUERY_MODE.LOD,
)
// 试验开关默认关闭；整个分页查询固定一次选择，避免中途改变算法。
const experimentalMixedResolution = ref(false)
// 属性 LOD 聚合是独立试验路径，默认关闭并保留权威层原值查询。
const attributeLodEnabled = ref(false)
const attributeLodLevelMode = ref('auto')
const attributeLodActive = computed(() => attributeTopicMode.value
  && attributeLodEnabled.value
  && !weatherSurfaceTopic.value
  && Boolean(selectedAttributeLodAggregation.value))
const gridsData = ref([])
const chartSummary = ref(null)
const chartDatasets = ref([])
const chartDatasetLoading = ref(false)
const chartDatasetError = ref('')
const chartDatasetTree = computed(() => buildChartDatasetTree(chartDatasets.value))
const selectedDatasetIds = ref([])
let chartDatasetRequest = null
let totalCount = 0

function selectAllDatasets() {
  selectedDatasetIds.value = chartDatasets.value.map(dataset => dataset.id)
}

function clearDatasetSelection() {
  selectedDatasetIds.value = []
}

function setDatasetIdsSelected(ids, checked) {
  const selected = new Set(selectedDatasetIds.value)
  ids.forEach(id => checked ? selected.add(id) : selected.delete(id))
  selectedDatasetIds.value = chartDatasets.value.filter(dataset => selected.has(dataset.id)).map(dataset => dataset.id)
}

async function loadChartDatasets() {
  if (!chartMode.value) return
  chartDatasetRequest?.abort()
  const controller = new AbortController()
  chartDatasetRequest = controller
  chartDatasetLoading.value = true
  chartDatasetError.value = ''
  try {
    const datasets = await loadAvailableChartDatasets({ signal: controller.signal, onModelSourceError: error => {
      if (!controller.signal.aborted) chartDatasetError.value = `静态要素目录仍可使用；建筑物查询可用性未确认：${error.message}`
    } })
    if (controller.signal.aborted) return
    const availableIds = new Set(datasets.map(dataset => dataset.id))
    const retainedIds = selectedDatasetIds.value.filter(id => availableIds.has(id))
    chartDatasets.value = datasets
    selectedDatasetIds.value = retainedIds.length
      ? retainedIds
      : datasets.slice(0, 4).map(dataset => dataset.id)
    if (datasets.length === 0) chartDatasetError.value = '当前没有已激活且可查询的航图要素'
  } catch (err) {
    if (err?.name === 'AbortError') return
    chartDatasets.value = []
    selectedDatasetIds.value = []
    chartDatasetError.value = err?.message || '航图要素列表加载失败'
  } finally {
    if (chartDatasetRequest === controller) {
      chartDatasetLoading.value = false
      chartDatasetRequest = null
    }
  }
}

watch(chartMode, (active) => {
  if (!active) {
    stopAttributeCatalogLoad()
    attributeCatalogItems.value = []
    attributeCatalogError.value = ''
    attributeCatalogNotice.value = ''
    selectedGridAttributeCode.value = ''
    overlayChartEnabled.value = false
    chartDatasetRequest?.abort()
    return
  }
  airspaceGridForm.level = 17
  loadChartDatasets()
  refreshQueryCatalog()
}, { immediate: true })

const selectedTrueAltitudeDataset = computed(() =>
  trueAltitudeDatasets.value.find(dataset => dataset.datasetId === airspaceGridForm.datasetId) || null,
)

function applyTrueAltitudeDataset(dataset) {
  if (!dataset) return
  // 数据集层级只作为默认值；航图模式允许用户按实际 Feature 层级调整。
  airspaceGridForm.level = Number(dataset.activeLevel)
  if (Number.isFinite(Number(dataset.minAgl))) airspaceGridForm.minAgl = Number(dataset.minAgl)
  if (Number.isFinite(Number(dataset.maxAgl))) airspaceGridForm.maxAgl = Number(dataset.maxAgl)
}

async function loadTrueAltitudeDatasets() {
  if (datasetLoading.value) return
  datasetLoading.value = true
  datasetError.value = ''
  try {
    const datasets = await loadActiveAttributeDatasets()
    trueAltitudeDatasets.value = datasets
    const hasSelectedDataset = trueAltitudeDatasets.value.some(
      dataset => dataset.datasetId === airspaceGridForm.datasetId,
    )
    if (!hasSelectedDataset && (!chartMode.value || !airspaceGridForm.datasetId)) {
      airspaceGridForm.datasetId = trueAltitudeDatasets.value[0]?.datasetId || ''
    }
    applyTrueAltitudeDataset(selectedTrueAltitudeDataset.value)
    if (datasets.length === 0) {
      datasetError.value = '当前暂无已激活且层级有效的真高数据集'
    }
  } catch (err) {
    datasetError.value = err?.message || '真高数据集加载失败'
  } finally {
    datasetLoading.value = false
  }
}

watch(() => airspaceGridForm.datasetId, () => {
  applyTrueAltitudeDataset(selectedTrueAltitudeDataset.value)
})

watch(selectedGridAttributeCode, code => {
  attributeLodEnabled.value = !isDailyWeatherField(code) && keepGridAttributeLodEnabled(attributeLodEnabled.value, code)
  projectWeatherToAllHeights.value = false
  if (code) attributeCatalogNotice.value = ''
  if (code) experimentalMixedResolution.value = false
})

watch(trueAltitudeResolutionMode, mode => {
  if (mode !== TRUE_ALTITUDE_QUERY_MODE.LOD) experimentalMixedResolution.value = false
})

watch(trueAltitudeDatasetMode, (active) => {
  if (active) loadTrueAltitudeDatasets()
}, { immediate: true })

function uniqueFeatureCount(features) {
  return new Set(features.map(feature => feature.featureUid)).size
}

function escapeHtml(value) {
  return String(value ?? '')
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&#039;')
}

function toMapCells(rawGrids) {
  return toAirspaceMapCells(rawGrids)
}

function featureDescription(cell, features) {
  const themes = [...new Set(features.map(feature => feature.theme).filter(Boolean))]
  const rows = features.slice(0, 8).map(feature =>
    `<li>${escapeHtml(chartFeatureLabel(feature))}（${escapeHtml(chartFeatureDimensionLabel(feature))}）</li>`,
  ).join('')
  return `<b>航图要素网格</b><br>编码：${escapeHtml(cell.code)}<br>` +
    `高度：${cell.bounds.bottom.toFixed(2)}–${cell.bounds.top.toFixed(2)} m<br>` +
    `主题：${escapeHtml(themes.map(chartThemeLabel).join('、'))}<br>关联要素：${features.length}<ul>${rows}</ul>`
}

async function buildDisplayedCells(rawGrids, signal, { updateSummary = true, renderOnly = false } = {}) {
  const cells = toMapCells(rawGrids)
  if (updateSummary) chartSummary.value = null
  if (!chartMode.value || cells.length === 0) return cells

  // 批量渲染只保留实例化绘制所需的边界和颜色。完整要素属性在点击网格时再查询，
  // 避免为数十万个格元构造 description、features 和 chartFeatures 对象。
  if (renderOnly) {
    return cells.flatMap(cell => {
      if (cell.displayOnly) {
        const classes = chartDisplayClasses(cell)
        if (!classes.length) return []
        return [{
          code: cell.code, level: cell.level, bounds: cell.bounds,
          displayOnly: true, displayClasses: classes,
          chartSourceMask: chartGridSourceMask(cell),
          color: chartFeatureColor(classes[0], cell.bounds),
        }]
      }
      const features = cell.features || []
      if (features.length === 0) return []
      const primaryFeature = features.find(feature => feature.dimensionMode === '3D') || features[0]
      const chartSourceMask = chartGridSourceMask(cell)
      return [{
        code: cell.code,
        level: cell.level,
        x: cell.x,
        y: cell.y,
        z: cell.z,
        bounds: cell.bounds,
        gridType: cell.gridType,
        chartSourceMask,
        color: chartFeatureColor(primaryFeature, cell.bounds),
      }]
    })
  }

  const embeddedFeatures = cells.flatMap(cell => cell.features || [])
  const { features2D, features3D } = embeddedFeatures.length
    ? {
        features2D: embeddedFeatures.filter(feature => feature.dimensionMode !== '3D'),
        features3D: embeddedFeatures.filter(feature => feature.dimensionMode === '3D'),
      }
    : await queryChartFeatures(cells, { signal })
  const grouped = featuresByGrid(features2D, features3D)
  const datasets = new Map()
  const displayed = cells.flatMap(cell => {
    const features = cell.features || grouped.get(horizontalGridCode(cell.code)) || []
    if (features.length === 0) return []
    features.forEach(feature => datasets.set(feature.datasetId, {
      id: feature.datasetId,
      label: chartFeatureLabel(feature),
      color: chartFeatureColor(feature),
      dimensionMode: chartFeatureDimensionMode(feature),
    }))
    const primaryFeature = features.find(feature => feature.dimensionMode === '3D') || features[0]
    const chartFeatures = [...new Map(features.map(feature => {
      const type = feature.datasetId || feature.featureType
      return [type, {
        type,
        label: chartFeatureLabel(feature),
        theme: feature.theme,
        color: chartFeatureColor(feature),
        dimensionMode: chartFeatureDimensionMode(feature),
        verticalMode: feature.verticalMode,
      }]
    })).values()]
    return [{
      ...cell,
      color: chartFeatureColor(primaryFeature, cell.bounds),
      description: featureDescription(cell, features),
      features,
      chartFeatures,
    }]
  })
  const summary = {
    grids: displayed.length,
    features2D: uniqueFeatureCount(features2D),
    features3D: uniqueFeatureCount(features3D),
    datasets: [...datasets.values()],
  }
  if (updateSummary) chartSummary.value = summary
  return displayed
}

// ====== 动态缩放模式 ======
const dynamicZoomEnabled = ref(false)   // 动态缩放开关
const dynamicRuntime = ref(0)            // 动态缩放最近一次耗时(ms)
const dynamicLoading = ref(false)        // 动态缩放加载状态
let abortController = null               // 动态缩放：取消上一次未完成的请求
let manualAbortController = null         // 手动查询：取消当前请求
let manualTimeoutId = null               // 手动查询：超时定时器
let manualTimedOut = false               // 手动查询：是否因超时而中止
const TRUE_ALTITUDE_PAGE_SIZE = 50000
const TRUE_ALTITUDE_RENDER_TARGET = 100000

watch(gridAttributeTopicGroups, groups => {
  const selected = selectedGridAttributeCode.value
  if (!selected || groups.some(group => group.topics.some(item => item.code === selected))) return
  selectedGridAttributeCode.value = ''
  resetForm()
  attributeCatalogNotice.value = '原选中属性已停用、删除或未绑定当前活动版本，请重新选择查询内容。'
  emit('showGrid', { cells: [], level: Number(airspaceGridForm.level) })
}, { flush: 'post' })


/// 新路径不进入原分页去重及水位合并逻辑。
async function queryAndRenderProgressiveChart(basePayload, controller, options = {}) {
  const startedAt = performance.now()
  const active = () => !controller.signal.aborted
  const payload = { ...basePayload, datasetIds: [...basePayload.datasetIds], displayOnly: true }
  const emitGrid = value => { if (active()) emit('showGrid', value) }
  progressiveSourceStatus.value = {}
  chartSummary.value = null
  result.value = null
  queryStats.value = { total: 0, rendered: 0, complete: false, status: "loading" }
  const outcome = await runChartProgressiveSession(payload, {
    signal: controller.signal,
    onStart: id => emitGrid({ progressiveChart: { id, operation: 'start' }, cells: [] }),
    onStatus: status => {
      if (active()) progressiveSourceStatus.value = { ...progressiveSourceStatus.value, [status.source]: status }
    },
    onBatch: async batch => {
      if (!active()) return
      const cells = toMapCells(batch.cells).map(cell => ({
        ...cell, datasetId: cell.datasetId ?? basePayload.datasetId,
        datasetVersion: cell.datasetVersion ?? batch.data.datasetVersion,
        displayOnly: true, displayClasses: chartDisplayClasses(cell),
        color: chartFeatureColor(chartDisplayClasses(cell)[0], cell.bounds),
      }))
      const datasets = batch.summary.datasets.map(item => ({
        ...item, label: chartFeatureLabel(item), color: chartFeatureColor(item),
        dimensionMode: chartFeatureDimensionMode(item),
      }))
      chartSummary.value = { ...batch.summary, datasets, truncated: false,
        baseDatasetId: basePayload.datasetId, baseDatasetVersion: batch.data.datasetVersion }
      queryStats.value = { total: batch.summary.grids, rendered: batch.summary.grids,
        pages: batch.pages, complete: false, status: 'loading' }
      result.value = { status: 'success', data: { ...batch.data, cells: batch.cells, hasMore: true } }
      emitGrid({
        progressiveChart: { id: batch.id, operation: 'upsert' },
        cells, level: Number(payload.level), runtime: performance.now() - startedAt,
        total: batch.summary.grids, skipFlyTo: true,
        chartLayers: datasets.map(item => ({ ...item, type: item.id })),
        ...getGridVisualStyle(batch.summary.grids, false),
      })
      await new Promise(resolve => setTimeout(resolve, 0))
    },
  })
  if (!active()) return null
  const message = outcome.failures.map(item => item.source + '：' + item.message).join('；')
  if (message) error.value = '部分来源查询失败：' + message
  queryStats.value = { total: outcome.summary.grids, rendered: outcome.summary.grids,
    pages: outcome.pages, complete: outcome.complete, status: outcome.complete ? 'success' : 'error' }
  if (result.value?.data) Object.assign(result.value.data, { hasMore: false,
    complete: outcome.complete, sourceErrors: outcome.failures })
  gridsData.value = []
  return { total: outcome.summary.grids, displayed: outcome.summary.grids,
    runtime: performance.now() - startedAt, complete: outcome.complete }
}

function queryChartPagesForSelection(payload, controller, options = {}) {
  if (progressiveChartEnabled({ chartMode: chartMode.value, simplified: simplifiedChartQuery.value,
    progressive: progressiveChartQuery.value, overlay: overlayChartActive.value })) {
    return queryAndRenderProgressiveChart(payload, controller, options)
  }
  return queryAndRenderChartPages(payload, controller, options)
}

async function queryAndRenderChartPages(basePayload, controller, options = {}) {
  // 一次查询固定模式，切换勾选仅影响下一次请求。
  basePayload = { ...basePayload, displayOnly: simplifiedChartQuery.value }
  const emitGrid = options.emitGrid || (payload => emit('showGrid', payload))
  let lastStats
  const setStats = stats => {
    lastStats = stats
    if (options.setStats) options.setStats(stats)
    else queryStats.value = stats
  }
  const startedAt = performance.now()
  const feature2DIds = new Set()
  const feature3DIds = new Set()
  const datasets = new Map()
  let pageCount = 0
  let rendered = 0
  let mappings = 0
  let lod13Grids = 0
  let display2DGrids = 0
  let display3DGrids = 0
  let lastData = null

  // 立即清除上一次查询结果；后续页面即使因高度过滤暂时为空，也不会残留旧网格。
  emitGrid({
    cells: [],
    level: Number(basePayload.level),
    runtime: 0,
    skipFlyTo: true,
  })

  await queryChartSourcePages(basePayload, {
    signal: controller.signal,
    onPage: async (page) => {
      if (controller.signal.aborted) return
      // 分页器已按编码归并去重，并按游标边界输出互不重叠的批次。
      // 不再保存整次查询的编码 Set，避免其随总格元数增长触及引擎上限。
      const rawCells = page?.data?.cells || []
      const cells = await buildDisplayedCells(rawCells, controller.signal, {
        updateSummary: false,
        renderOnly: true,
      })
      cells.forEach((cell) => {
        cell.datasetId ??= page?.data?.datasetId || basePayload.datasetId
        cell.datasetVersion ??= page?.data?.datasetVersion
      })
      // 精简响应仅有分类信息；图层元数据必须从分类恢复，不能依赖完整要素。
      const pageFeatures = rawCells.flatMap(cell => {
        if (!basePayload.displayOnly) return cell.features || []
        const classes = chartDisplayClasses(cell)
        // 每个格元按维度计数，不累计保存整次查询的网格编码。
        if (classes.some(category => chartFeatureDimensionMode(category) === '2D')) display2DGrids += 1
        if (classes.some(category => chartFeatureDimensionMode(category) === '3D')) display3DGrids += 1
        return classes
      })
      for (const feature of pageFeatures) {
        if (!basePayload.displayOnly) {
          const id = `${feature.datasetId || ''}\u0000${feature.featureUid || ''}`
          if (chartFeatureDimensionMode(feature) === '3D') feature3DIds.add(id)
          else feature2DIds.add(id)
        }
        const dataset = datasets.get(feature.datasetId) || {
          id: feature.datasetId,
          label: chartFeatureLabel(feature),
          color: chartFeatureColor(feature),
          dimensionMode: chartFeatureDimensionMode(feature),
          count: 0,
        }
        dataset.count += 1
        datasets.set(feature.datasetId, dataset)
      }
      mappings += pageFeatures.length
      lod13Grids += rawCells.filter(cell => (basePayload.displayOnly
        ? chartDisplayClasses(cell) : cell.features || []).some(
        feature => feature.datasetId === LOD13_BUILDING_DATASET_ID)).length
      rendered += cells.length
      lastData = { ...page, data: { ...page.data, cells: rawCells,
        matchedCount: rawCells.length, mappingCount: basePayload.displayOnly ? null : pageFeatures.length,
        hasMore: page?.data?.hasMore === true, truncated: page?.data?.truncated === true,
        complete: page?.data?.hasMore !== true } }
      result.value = lastData
      totalCount = rendered
      setStats({
        total: rendered,
        rendered,
        pages: pageCount + 1,
        complete: page?.data?.hasMore !== true,
        status: 'loading',
      })
      chartSummary.value = {
        grids: rendered,
        features2D: basePayload.displayOnly ? display2DGrids : feature2DIds.size,
        features3D: basePayload.displayOnly ? display3DGrids : feature3DIds.size,
        datasets: [...datasets.values()],
        displayOnly: basePayload.displayOnly,
        baseDatasetId: page?.data?.datasetId || basePayload.datasetId,
        baseDatasetVersion: page?.data?.datasetVersion,
        mappings,
        lod13Grids,
        truncated: page?.data?.truncated === true,
      }

      if (cells.length > 0) {
        const visualStyle = getGridVisualStyle(rendered, false)
        emitGrid({
          cells,
          level: Number(basePayload.level),
          runtime: performance.now() - startedAt,
          renderer: 'instanced',
          fillAlpha: visualStyle.fillAlpha,
          outlineAlpha: visualStyle.outlineAlpha,
          distanceFadeMinAlpha: visualStyle.distanceFadeMinAlpha,
          detailBeginPx: visualStyle.detailBeginPx,
          detailEndPx: visualStyle.detailEndPx,
          minorFarAlpha: visualStyle.minorFarAlpha,
          minorNearAlpha: visualStyle.minorNearAlpha,
          primaryFarAlpha: visualStyle.primaryFarAlpha,
          primaryNearAlpha: visualStyle.primaryNearAlpha,
          primaryStep: visualStyle.primaryStep,
          farBrightness: visualStyle.farBrightness,
          denseOutline: rendered >= 3000,
          chartLayers: [...datasets.values()].map(dataset => ({
            ...dataset,
            type: dataset.id,
            enabled: true,
          })),
          append: pageCount > 0,
          skipFlyTo: options.skipFlyTo === true || pageCount > 0,
        })
      }
      pageCount += 1
      await new Promise(resolve => setTimeout(resolve, 0))
    },
  })

  if (pageCount === 0) {
    emitGrid({
      cells: [],
      level: Number(basePayload.level),
      runtime: performance.now() - startedAt,
      skipFlyTo: options.skipFlyTo === true,
    })
  }
  if (controller.signal.aborted) return null
  if (lastStats) setStats({ ...lastStats, complete: true, status: 'success' })
  gridsData.value = []
  return {
    data: lastData,
    complete: true,
    total: rendered,
    displayed: rendered,
    runtime: performance.now() - startedAt,
    pageCount,
  }
}

// 查询后手动聚合：只缓存接口允许的数量，不截取分页结果冒充完整输入。
const aggregationOriginalDisplay = shallowRef(null)
const aggregationInputCount = ref(0)
const resultAggregationMinLevel = ref(1)
const resultAggregationLoading = ref(false)
const resultAggregationError = ref('')
const resultAggregationCount = ref(null)
const MAX_RESULT_AGGREGATION_CODES = 100000
let resultAggregationController = null
const canAggregateResult = computed(() => trueAltitudeMode.value
  && !loading.value && !dynamicLoading.value && !dynamicZoomEnabled.value
  && queryStats.value?.complete === true && queryStats.value?.status === 'success'
  && Boolean(aggregationOriginalDisplay.value?.cells.length)
  && resultAggregationCount.value === null && !resultAggregationLoading.value)

function resetResultAggregation() {
  resultAggregationController?.abort()
  resultAggregationController = null
  resultAggregationLoading.value = false
  resultAggregationError.value = ''
  resultAggregationCount.value = null
  aggregationOriginalDisplay.value = null
  aggregationInputCount.value = 0
}

function showTrueAltitudeGrid(display) {
  if (trueAltitudeMode.value) {
    const count = (display.append ? aggregationInputCount.value : 0) + display.cells.length
    aggregationInputCount.value = count
    if (count <= MAX_RESULT_AGGREGATION_CODES) {
      const cells = display.append
        ? [...(aggregationOriginalDisplay.value?.cells || []), ...display.cells]
        : display.cells
      aggregationOriginalDisplay.value = { ...display, cells, append: false, skipFlyTo: true }
    } else {
      aggregationOriginalDisplay.value = null
    }
  }
  emit('showGrid', display)
}

async function aggregateTrueAltitudeResult() {
  if (!canAggregateResult.value) return
  const original = aggregationOriginalDisplay.value
  const gridCodes = original.cells.map(cell => cell.code)
  if (gridCodes.some(code => typeof code !== 'string' || !/^[0-7]{1,21}$/.test(code))) {
    resultAggregationError.value = '查询结果含无效的局部三维网格编码，请重新查询'
    return
  }
  const minLevel = Number(resultAggregationMinLevel.value)
  if (!Number.isInteger(minLevel) || minLevel < 1 || minLevel > 21 ||
      gridCodes.some(code => code.length < minLevel)) {
    resultAggregationError.value = '最小聚合层级必须为 1-21 的整数，且不能大于输入网格的最粗层级'
    return
  }

  const controller = new AbortController()
  resultAggregationController = controller
  resultAggregationLoading.value = true
  resultAggregationError.value = ''
  try {
    const startedAt = performance.now()
    const response = await fetch('/api/multiSource/basicGrid/aggregateGrids', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ gridCodes, minLevel, experimentalMixedResolution: true }),
      signal: controller.signal,
    })
    if (!response.ok) throw new Error(await errorMessage(response, `聚合失败，状态码 ${response.status}`))
    const data = await response.json()
    if (controller.signal.aborted || resultAggregationController !== controller) return
    if (data?.status !== 'success') throw new Error(data?.message || '网格聚合失败')
    const cells = data?.data?.cells
    if (!Array.isArray(cells) || !cells.length || cells.some(cell =>
      typeof cell?.code !== 'string' || !/^[0-7]{1,21}$/.test(cell.code) ||
      cell.level !== cell.code.length || cell.level < minLevel ||
      ![cell.minlon, cell.maxlon, cell.minlat, cell.maxlat, cell.bottom, cell.top].every(Number.isFinite) ||
      cell.minlon >= cell.maxlon || cell.minlat >= cell.maxlat || cell.bottom >= cell.top)) {
      throw new Error('聚合网格响应缺少有效的编码、层级或几何信息')
    }
    emit('showGrid', {
      ...original,
      cells: toMapCells(cells),
      level: undefined,
      append: false,
      enablePicking: false,
      runtime: performance.now() - startedAt,
      legendTitle: '真高空域聚合网格',
    })
    resultAggregationCount.value = cells.length
  } catch (err) {
    if (controller.signal.aborted || resultAggregationController !== controller || err?.name === 'AbortError') return
    resultAggregationError.value = err?.message || '网格聚合失败，请稍后重试'
  } finally {
    if (resultAggregationController === controller) {
      resultAggregationController = null
      resultAggregationLoading.value = false
    }
  }
}

function restoreTrueAltitudeResult() {
  resultAggregationController?.abort()
  resultAggregationController = null
  resultAggregationLoading.value = false
  resultAggregationError.value = ''
  resultAggregationCount.value = null
  if (aggregationOriginalDisplay.value) emit('showGrid', aggregationOriginalDisplay.value)
}

async function queryAndRenderTrueAltitudePages(basePayload, controller, options = {}) {
  const emitGrid = options.emitGrid || showTrueAltitudeGrid
  const setStats = options.setStats || (stats => { queryStats.value = stats })
  let cursor
  let pageIndex = 0
  let total = 0
  let displayed = 0
  let mixedDisplayCells = []
  let displayCoarsened = false
  let lastData = null
  let datasetVersion = basePayload.datasetVersion
  const attributeCode = attributeTopicMode.value ? selectedGridAttributeCode.value : ''
  const attributeHasStyle = GRID_ATTRIBUTE_TOPICS.some(item => item.code === attributeCode)
  const attributeLodAggregation = attributeCode ? basePayload.attributeLodAggregation : ''
  const requestedLod = basePayload.renderTargetCells != null
  const mixed = !attributeCode && basePayload.experimentalMixedResolution === true
  const levels = new Set()
  const startedAt = performance.now()

  do {
    const payload = buildTrueAltitudeRegionPayload({
      ...basePayload,
      datasetVersion,
      pageSize: TRUE_ALTITUDE_PAGE_SIZE,
      renderTargetCells: basePayload.renderTargetCells,
      attributeCode,
      attributeLodAggregation,
      attributeLodLevel: basePayload.attributeLodLevel,
      experimentalMixedResolution: mixed,
      cursor,
    })
    const response = await fetch('/api/true-altitude-airspace/grid/region', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
      signal: controller.signal,
    })
    if (!response.ok) throw new Error(await errorMessage(response, `请求失败，状态码 ${response.status}`))
    const data = await response.json()
    if (controller.signal.aborted) return null
    if (mixed && (data?.data?.mixedResolution !== true || data?.data?.countExact !== true)) {
      throw new Error('当前后端不支持混合多粒度试验，请更新后端或关闭试验开关')
    }
    if (attributeLodAggregation && data?.data?.lod === true
      && data?.data?.attributeAggregation !== attributeLodAggregation) {
      throw new Error('当前后端未按请求策略返回属性 LOD 聚合结果，请更新后端或关闭聚合开关')
    }
    if (basePayload.attributeLodLevel != null
      && Number(data?.data?.renderLevel) !== Number(basePayload.attributeLodLevel)) {
      throw new Error('后端未返回请求的固定 LOD 层级，请更新后端或改用自动选层')
    }
    datasetVersion ??= data?.data?.datasetVersion

    const rawCells = Array.isArray(data?.data?.cells) ? data.data.cells : []
    const pageCells = toMapCells(rawCells).map(cell => attributeCode ? {
      ...cell,
      color: attributeHasStyle ? noiseGridColor(attributeCode, cell.attributeValue) : '#64748b',
      attributeGrid: true,
      attributeId: data?.data?.attributeId,
      attributeProperties: data?.data?.attributeProperties || {},
      classificationCode: data?.data?.classificationCode ?? null,
    } : cell)
    let cells = pageCells
    if (mixed) {
      const compacted = compactMixedDisplayCells(
        mixedDisplayCells,
        pageCells,
        TRUE_ALTITUDE_RENDER_TARGET,
      )
      mixedDisplayCells = compacted.cells
      displayCoarsened ||= compacted.coarsened
      cells = mixedDisplayCells
    }
    if (mixed) levels.clear()
    for (const cell of cells) levels.add(Number(cell.level))
    const runtime = performance.now() - startedAt
    const pageSourceCount = Number(data?.data?.sourceCellCount)
    total += Number.isFinite(pageSourceCount)
      ? pageSourceCount
      : pageCells.reduce((sum, cell) => sum + (Number(cell.sourceCellCount) || 1), 0)
    displayed = mixed ? cells.length : displayed + cells.length
    lastData = data
    result.value = data
    setStats({
      total,
      displayed,
      rendered: displayed,
      pages: pageIndex + 1,
      sourceLevel: data?.data?.sourceLevel,
      renderLevel: data?.data?.renderLevel,
      lod: data?.data?.lod === true,
      requestedLod,
      mixedResolution: data?.data?.mixedResolution === true,
      countExact: data?.data?.countExact === true,
      levels: [...levels].sort((a, b) => a - b).map(level => `L${level}`).join(' / '),
      displayCoarsened,
      complete: data?.data?.hasMore !== true,
      status: data?.success === true ? 'success' : (data?.status || 'unknown'),
      attributeCode: data?.data?.attributeCode,
      attributeAggregation: data?.data?.attributeAggregation,
      sourceMetadata: data?.data?.sourceMetadata,
      dimensionMode: data?.data?.dimensionMode,
    })

    if (cells.length > 0) {
      const visualStyle = getGridVisualStyle(displayed, data?.data?.lod === true)
      emitGrid({
        cells,
        level: Number(data?.data?.renderLevel ?? basePayload.level),
        runtime,
        renderer: 'instanced',
        fillAlpha: visualStyle.fillAlpha,
        outlineAlpha: visualStyle.outlineAlpha,
        distanceFadeMinAlpha: visualStyle.distanceFadeMinAlpha,
        detailBeginPx: visualStyle.detailBeginPx,
        detailEndPx: visualStyle.detailEndPx,
        minorFarAlpha: visualStyle.minorFarAlpha,
        minorNearAlpha: visualStyle.minorNearAlpha,
        primaryFarAlpha: visualStyle.primaryFarAlpha,
        primaryNearAlpha: visualStyle.primaryNearAlpha,
        primaryStep: visualStyle.primaryStep,
        farBrightness: visualStyle.farBrightness,
        denseOutline: displayed >= 3000,
        enablePicking: Boolean(attributeCode),
        append: mixed ? false : pageIndex > 0,
        skipFlyTo: options.skipFlyTo === true || pageIndex > 0,
      })
    } else if (pageIndex === 0) {
      emitGrid({ cells: [], level: Number(basePayload.level), runtime })
    }

    const nextCursor = data?.data?.nextCursor
    const hasMore = data?.data?.hasMore === true
    if (!hasMore) break
    if (!nextCursor || nextCursor === cursor) throw new Error('真高网格分页游标无效')
    cursor = nextCursor
    pageIndex++
    // 将控制权交还浏览器，避免连续解析和 GPU 提交阻塞界面。
    await new Promise(resolve => setTimeout(resolve, 0))
  } while (!controller.signal.aborted)

  if (controller.signal.aborted) return null
  gridsData.value = []
  totalCount = total
  return {
    data: lastData,
    total,
    displayed,
    rendered: displayed,
    runtime: performance.now() - startedAt,
  }
}

// 两类数据共用一次清空和取消控制，空页不能清除另一类已经绘制的结果。
async function queryAndRenderOverlayPages(basePayload, controller, options = {}) {
  const selectionError = overlaySelectionError()
  if (selectionError) throw new Error(selectionError)
  if (controller.signal.aborted) return null
  const chartPolygon = buildOverlayChartPolygon(basePayload.polygon, Number(overlayPaddingMeters.value))
  const startedAt = performance.now()
  const stats = reactive({
    field: { total: 0, rendered: 0, status: 'pending' },
    chart: { total: 0, rendered: 0, status: 'pending' },
  })
  overlayStats.value = stats
  chartSummary.value = null
  let attributeRendered = 0
  const failures = []
  // MSL 参数单独构造，不能把场属性的 AGL 范围直接传给航图接口。
  const chartPayload = {
    datasetId: basePayload.datasetId,
    polygon: chartPolygon,
    level: basePayload.level,
    bottom: Number(airspaceGridForm.bottom),
    top: Number(airspaceGridForm.top),
    datasetIds: [...selectedDatasetIds.value],
    maxCells: 50000,
    maxMappings: 50000,
    renderOnly: true,
    exactLevelOnly: Number(basePayload.level) === 17,
  }
  emit('showGrid', {
    cells: [],
    skipFlyTo: options.skipFlyTo === true,
    overlayRegion: { fieldPolygon: basePayload.polygon, chartPolygon },
  })
  try {
    await Promise.allSettled([
      ['field', '场属性', queryAndRenderTrueAltitudePages, basePayload],
      ['chart', '航图要素', queryAndRenderChartPages, chartPayload],
    ].map(async ([kind, label, query, payload]) => {
      if (controller.signal.aborted) return
      stats[kind].status = 'loading'
      try {
        const pageResult = await query(payload, controller, {
          skipFlyTo: options.skipFlyTo,
          setStats: value => {
            if (controller.signal.aborted) return
            stats[kind] = { ...value, status: 'loading' }
            overlayStats.value = { ...stats }
          },
          emitGrid: page => {
            if (controller.signal.aborted || !page.cells?.length) return
            if (kind === 'field') attributeRendered += page.cells.length
            emit('showGrid', {
              ...page,
              append: true,
              skipFlyTo: true,
              overlay: true,
              attributeRendered,
              legendTitle: '场属性与航图要素',
              fillAlpha: kind === 'field' ? Math.min(page.fillAlpha ?? 0.3, 0.3) : 0.08,
              outlineAlpha: kind === 'chart' ? 0.9 : page.outlineAlpha,
            })
          },
        })
        if (controller.signal.aborted) return
        stats[kind] = { ...stats[kind], complete: true, status: pageResult?.total ? 'success' : 'empty' }
      } catch (err) {
        if (controller.signal.aborted) return
        stats[kind] = { ...stats[kind], complete: false, status: 'error' }
        failures.push(`${label}查询失败：${err?.message || '请求失败'}`)
      }
      overlayStats.value = { ...stats }
    }))
    if (controller.signal.aborted) return null
    error.value = failures.join('；')
    queryStats.value = {
      complete: failures.length === 0,
      status: failures.length ? 'error' : 'success',
    }
    return { runtime: performance.now() - startedAt }
  } finally {
    if (controller.signal.aborted) {
      for (const value of Object.values(stats)) {
        if (value.status === 'pending' || value.status === 'loading') value.status = 'cancelled'
      }
      // 新查询已经接管统计时，旧请求不能覆盖新状态。
      if (overlayStats.value?.field === stats.field) overlayStats.value = { ...stats }
    }
  }
}

/**
 * 核心：视图边界变化时（由 CesiumMap 400ms debounce 后触发）
 * 只在 dynamicZoomEnabled=true 时自动查询
 * 使用用户手动设置的 level，不做自动映射（避免用户设 level=10 被覆盖成 17）
 */
async function onViewBoundsChanged(bounds) {
  if (!dynamicZoomEnabled.value) return
  if (!bounds) return
  const selectionError = overlaySelectionError()
  if (selectionError) { error.value = selectionError; return }
  if (chartSelectionRequired.value && selectedDatasetIds.value.length === 0) return
  if (trueAltitudeDatasetMode.value && !airspaceGridForm.datasetId) return

  resetResultAggregation()

  // 1. 取消上一次未完成的请求（避免旧响应覆盖新响应）
  if (abortController) {
    abortController.abort()
    abortController = null
  }
  const controller = new AbortController()
  abortController = controller

  // 2. 使用用户手动设置的层级（不做自动映射，尊重用户选择）
  const queryLevel = Number(airspaceGridForm.level)

  dynamicLoading.value = true
  overlayStats.value = null
  error.value = ''
  queryStats.value = { total: 0, rendered: 0, pages: 0, complete: false, status: 'loading' }

  try {
    const minLon = Number(bounds.west)
    const maxLon = Number(bounds.east)
    const minLat = Number(bounds.south)
    const maxLat = Number(bounds.north)

    const polygon = [
      [minLon, minLat],
      [maxLon, minLat],
      [maxLon, maxLat],
      [minLon, maxLat],
      [minLon, minLat],
    ]

    // 航图单页保留资源保护阈值；查询层通过网格编码游标继续加载并逐页渲染全部结果。
    const payload = trueAltitudeQueryMode.value ? buildTrueAltitudeRegionPayload({
      datasetId: airspaceGridForm.datasetId,
      polygon,
      minAgl: Number(airspaceGridForm.minAgl),
      maxAgl: Number(airspaceGridForm.maxAgl),
      level: queryLevel,
      attributeCode: attributeTopicMode.value ? selectedGridAttributeCode.value : '',
      ...(weatherSurfaceTopic.value ? { project2DToAllHeights: projectWeatherToAllHeights.value } : {}),
      ...(attributeLodActive.value ? {
        renderTargetCells: TRUE_ALTITUDE_RENDER_TARGET,
        attributeLodAggregation: selectedAttributeLodAggregation.value,
        ...(attributeLodLevelMode.value === 'fixed14' ? { attributeLodLevel: 14 } : {}),
      } : {}),
      ...(trueAltitudeMode.value ? trueAltitudeQueryOptions(trueAltitudeResolutionMode.value, {
        renderTargetCells: TRUE_ALTITUDE_RENDER_TARGET,
        experimentalMixedResolution: experimentalMixedResolution.value,
      }) : {}),
    }) : {
      ...(chartMode.value
        ? { datasetId: airspaceGridForm.datasetId }
        : { airspaceId: airspaceGridForm.airspaceId.trim() }),
      polygon,
      bottom: chartMode.value ? Math.max(Number(airspaceGridForm.bottom) || 0, 0) : (Number(airspaceGridForm.bottom) || 0),
      top: Number(airspaceGridForm.top) || 600,
      level: queryLevel,
      maxCells: chartMode.value ? 50000 : 200000,
      query_concurrency: 4,
      ...(chartMode.value ? {
        datasetIds: selectedDatasetIds.value,
        maxMappings: 50000,
        renderOnly: true,
        exactLevelOnly: queryLevel === 17,
      } : {}),
    }

    if (overlayChartActive.value) {
      const pagedResult = await queryAndRenderOverlayPages(payload, controller, { skipFlyTo: true })
      if (pagedResult && !controller.signal.aborted) dynamicRuntime.value = pagedResult.runtime
      return
    }
    if (trueAltitudeQueryMode.value) {
      if (attributeTopicMode.value) chartSummary.value = null
      const pagedResult = await queryAndRenderTrueAltitudePages(payload, controller, { skipFlyTo: true })
      if (!pagedResult || controller.signal.aborted) return
      dynamicRuntime.value = pagedResult.runtime
      if (pagedResult.total === 0) queryStats.value = { total: 0, status: 'empty' }
      return
    }
    if (chartMode.value) {
      const pagedResult = await queryChartPagesForSelection(payload, controller, { skipFlyTo: true })
      if (!pagedResult || controller.signal.aborted) return
      dynamicRuntime.value = pagedResult.runtime
      if (pagedResult.total === 0 && pagedResult.complete !== false) queryStats.value = { total: 0, status: 'empty' }
      return
    }

    const t0 = performance.now()
    const data = await (async () => {
          const endpoint = trueAltitudeQueryMode.value
            ? '/api/true-altitude-airspace/grid/region'
            : '/api/multiSource/airSpaceDB/grid/region'
          const resp = await fetch(endpoint, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
            signal: controller.signal,
          })
          if (!resp.ok) throw new Error(await errorMessage(resp, `状态码 ${resp.status}`))
          return resp.json()
        })()
    const runtime = Math.round(performance.now() - t0)

    // 如果 controller 已被取消，说明有更新的请求在路上了，直接丢弃本次结果
    if (controller.signal.aborted) return

    dynamicRuntime.value = runtime

    // 解析 cells
    let rawGrids = null
    if (data?.data?.cells && data.data.cells.length > 0) rawGrids = data.data.cells
    else if (data?.data?.grids && data.data.grids.length > 0) rawGrids = data.data.grids

    if (rawGrids && rawGrids.length > 0) {
      const cells = await buildDisplayedCells(rawGrids, controller.signal)

      gridsData.value = rawGrids
      totalCount = rawGrids.length
      queryStats.value = {
        total: chartMode.value ? cells.length : totalCount,
        status: data?.success === true ? 'success' : (data?.status || 'unknown'),
      }
      if (chartMode.value) {
        chartSummary.value = {
          ...chartSummary.value,
          baseDatasetId: data?.data?.datasetId || airspaceGridForm.datasetId,
          baseDatasetVersion: data?.data?.datasetVersion,
          mappings: Number(data?.data?.mappingCount) || 0,
          lod13Grids: Number(data?.data?.lod13Count) || 0,
          truncated: data?.data?.truncated === true,
        }
      }
      emit('showGrid', { cells, level: queryLevel, runtime, skipFlyTo: true })
    } else {
      gridsData.value = []
      totalCount = 0
      queryStats.value = { total: 0, status: 'empty' }
      emit('showGrid', { cells: [], level: queryLevel, runtime, skipFlyTo: true })
    }
  } catch (err) {
    if (err?.name === 'AbortError') return // 被取消的请求静默忽略
    console.warn('[空域网格查询] 动态缩放请求失败:', err?.message)
    // 动态缩放失败不弹窗打扰用户，只在控制台提示
  } finally {
    if (controller.signal.aborted) return
    dynamicLoading.value = false
  }
}

function toggleDynamicZoom() {
  const selectionError = !dynamicZoomEnabled.value && overlaySelectionError()
  if (selectionError) { error.value = selectionError; return }
  if (!dynamicZoomEnabled.value && chartSelectionRequired.value && selectedDatasetIds.value.length === 0) {
    error.value = '请至少勾选一种航图要素'
    return
  }
  if (!dynamicZoomEnabled.value && trueAltitudeDatasetMode.value && !airspaceGridForm.datasetId) {
    error.value = '请选择已激活的真高数据集'
    return
  }
  dynamicZoomEnabled.value = !dynamicZoomEnabled.value
  if (dynamicZoomEnabled.value) {
    resetResultAggregation()
    // 开启时立即触发一次查询
    emit('get-view-bounds')
  } else {
    // 关闭时取消未完成的请求
    dynamicLoading.value = false
    if (abortController) {
      abortController.abort()
      abortController = null
    }
  }
}

function resetForm() {
  resetResultAggregation()
  dynamicLoading.value = false
  cancelManualQuery()
  loading.value = false
  error.value = ''
  result.value = null
  queryStats.value = null
  overlayStats.value = null
  gridsData.value = []
  chartSummary.value = null
  dynamicZoomEnabled.value = false
  dynamicLoading.value = false
  dynamicRuntime.value = 0
  if (abortController) {
    abortController.abort()
    abortController = null
  }
}

function setPointFromMap(lon, lat, height) {
  // 空域网格查询暂不支持地图点选
}

// 获取视图边界
function requestViewBounds() {
  emit('get-view-bounds')
}

function applyBoundaryPreset(bounds) {
  airspaceGridForm.minLon = bounds.minLon
  airspaceGridForm.maxLon = bounds.maxLon
  airspaceGridForm.minLat = bounds.minLat
  airspaceGridForm.maxLat = bounds.maxLat
  error.value = ''
}

/**
 * 估算查询区域在指定层级下的格网数量（用于提前预警）
 * GeoSOT level n 格子边长 ≈ 360° / 2^n
 */
function estimateCellCount(minLon, maxLon, minLat, maxLat, level) {
  const cellSize = 360 / Math.pow(2, level) // 度
  const lonCells = Math.ceil((maxLon - minLon) / cellSize)
  const latCells = Math.ceil((maxLat - minLat) / cellSize)
  return lonCells * latCells
}

/**
 * 取消当前手动查询请求
 */
function cancelManualQuery() {
  manualTimedOut = false
  if (manualAbortController) {
    manualAbortController.abort()
    manualAbortController = null
  }
  if (manualTimeoutId) {
    clearTimeout(manualTimeoutId)
    manualTimeoutId = null
  }
  loading.value = false
}

// 设置视图边界
function setViewBounds(bounds) {
  airspaceGridForm.minLon = Number(bounds.west.toFixed(4))
  airspaceGridForm.maxLon = Number(bounds.east.toFixed(4))
  airspaceGridForm.minLat = Number(bounds.south.toFixed(4))
  airspaceGridForm.maxLat = Number(bounds.north.toFixed(4))
}

defineExpose({ resetForm, setPointFromMap, setViewBounds, onViewBoundsChanged })

async function submitAirspaceGridQuery() {
  resetResultAggregation()
  error.value = ''
  result.value = null
  queryStats.value = null
  overlayStats.value = null
  if (chartMode.value && selectedGridAttributeCode.value) {
    const selected = selectedGridAttributeCode.value
    const datasetId = airspaceGridForm.datasetId
    const refreshed = await refreshQueryCatalog()
    if (!chartMode.value || airspaceGridForm.datasetId !== datasetId) return
    if (!refreshed) {
      error.value = attributeCatalogError.value || '查询内容目录尚未加载成功，请刷新后重试'
      return
    }
    if (selectedGridAttributeCode.value !== selected) {
      error.value = attributeCatalogNotice.value || '所选属性已不可用，请重新选择'
      return
    }
  }

  const selectionError = overlaySelectionError()
  if (selectionError) { error.value = selectionError; return }

  // 验证层级
  if (!Number.isInteger(Number(airspaceGridForm.level)) || airspaceGridForm.level < 0) {
    error.value = '请输入有效的层级'
    return
  }
  if (chartMode.value && (Number(airspaceGridForm.level) < 1 || Number(airspaceGridForm.level) > 21)) {
    error.value = '航图查询层级必须在 1–21 之间'
    return
  }

  // 验证边界参数
  if (airspaceGridForm.minLon === null || airspaceGridForm.maxLon === null ||
      airspaceGridForm.minLat === null || airspaceGridForm.maxLat === null) {
    error.value = '请先在地图上框选查询区域，或手动输入边界参数'
    return
  }

  if (trueAltitudeDatasetMode.value && !airspaceGridForm.datasetId) {
    error.value = '请选择已激活的真高数据集'
    return
  }
  // 只有旧版普通空域查询继续使用 airspaceId。
  if (!trueAltitudeDatasetMode.value && (!airspaceGridForm.airspaceId || airspaceGridForm.airspaceId.trim() === '')) {
    error.value = '请输入空域ID'
    return
  }
  if (chartSelectionRequired.value && selectedDatasetIds.value.length === 0) {
    error.value = '请至少勾选一种航图要素'
    return
  }

  const minLon = Number(airspaceGridForm.minLon)
  const maxLon = Number(airspaceGridForm.maxLon)
  const minLat = Number(airspaceGridForm.minLat)
  const maxLat = Number(airspaceGridForm.maxLat)

  if (minLon >= maxLon || minLat >= maxLat) {
    error.value = '边界参数不合法：minLon < maxLon, minLat < maxLat'
    return
  }
  if (trueAltitudeQueryMode.value) {
    const minAgl = Number(airspaceGridForm.minAgl)
    const maxAgl = Number(airspaceGridForm.maxAgl)
    if (!Number.isFinite(minAgl) || !Number.isFinite(maxAgl) || minAgl < 0 || maxAgl < minAgl) {
      error.value = '真高范围必须满足 0 ≤ 最低真高 ≤ 最高真高'
      return
    }
  } else {
    const bottom = Number(airspaceGridForm.bottom)
    const top = Number(airspaceGridForm.top)
    if (!Number.isFinite(bottom) || !Number.isFinite(top) || bottom > top) {
      error.value = '海拔范围必须满足最低高度 ≤ 最高高度'
      return
    }
  }

  // 估算格网数量，超过阈值时预警
  const queryLevel = Number(airspaceGridForm.level)
  const estimatedCells = estimateCellCount(minLon, maxLon, minLat, maxLat, queryLevel)
  const WARN_THRESHOLD = 50000
  if (!chartMode.value && !trueAltitudeMode.value && estimatedCells > WARN_THRESHOLD) {
    const ok = window.confirm(
      `当前区域在 level ${queryLevel} 下预估约 ${estimatedCells.toLocaleString()} 个格网，` +
      `查询可能较慢。是否继续？\n\n（建议缩小区域或降低层级）`
    )
    if (!ok) return
  }

  // 取消上一次未完成的手动查询
  cancelManualQuery()

  loading.value = true
  queryStats.value = { total: 0, rendered: 0, pages: 0, complete: false, status: 'loading' }

  try {
    // 构建 polygon：顺时针闭合多边形顶点数组 [lon, lat]
    const polygon = [
      [minLon, minLat],
      [maxLon, minLat],
      [maxLon, maxLat],
      [minLon, maxLat],
      [minLon, minLat],
    ]

    // 航图单批次保留保护阈值；达到阈值后由查询层自动空间分批并合并全部结果。
    const payload = trueAltitudeQueryMode.value ? buildTrueAltitudeRegionPayload({
      datasetId: airspaceGridForm.datasetId,
      polygon: polygon,
      minAgl: Number(airspaceGridForm.minAgl),
      maxAgl: Number(airspaceGridForm.maxAgl),
      level: queryLevel,
      attributeCode: attributeTopicMode.value ? selectedGridAttributeCode.value : '',
      ...(weatherSurfaceTopic.value ? { project2DToAllHeights: projectWeatherToAllHeights.value } : {}),
      ...(attributeLodActive.value ? {
        renderTargetCells: TRUE_ALTITUDE_RENDER_TARGET,
        attributeLodAggregation: selectedAttributeLodAggregation.value,
        ...(attributeLodLevelMode.value === 'fixed14' ? { attributeLodLevel: 14 } : {}),
      } : {}),
      ...(trueAltitudeMode.value ? trueAltitudeQueryOptions(trueAltitudeResolutionMode.value, {
        renderTargetCells: TRUE_ALTITUDE_RENDER_TARGET,
        experimentalMixedResolution: experimentalMixedResolution.value,
      }) : {}),
    }) : {
      ...(chartMode.value
        ? { datasetId: airspaceGridForm.datasetId }
        : { airspaceId: airspaceGridForm.airspaceId.trim() }),
      polygon: polygon,
      bottom: chartMode.value ? Math.max(Number(airspaceGridForm.bottom) || 0, 0) : (Number(airspaceGridForm.bottom) || 0),
      top: Number(airspaceGridForm.top) || 600,
      level: queryLevel,
      maxCells: chartMode.value ? 50000 : 200000,
      query_concurrency: 4,
      ...(chartMode.value ? {
        datasetIds: selectedDatasetIds.value,
        maxMappings: 50000,
        renderOnly: true,
        exactLevelOnly: queryLevel === 17,
      } : {}),
    }

    console.log('[空域网格查询] 发送 payload:', payload, `预估格网约 ${estimatedCells} 个`)

    // 创建 AbortController 支持取消
    const controller = new AbortController()
    manualAbortController = controller

    // 航图大区域返回量较大，给聚合查询更充足的响应时间。
    manualTimedOut = false
    // 航图采用可取消的游标分页；不再用固定总时限截断完整加载。
    const timeoutMs = (trueAltitudeMode.value || chartMode.value) ? 0 : 60000
    const timeoutSeconds = timeoutMs / 1000
    if (timeoutMs > 0) {
      manualTimeoutId = setTimeout(() => {
        manualTimedOut = true
        controller.abort()
        console.warn(`[空域网格查询] 请求超时（${timeoutSeconds}s），已取消前端等待`)
      }, timeoutMs)
    }

    if (overlayChartActive.value) {
      await queryAndRenderOverlayPages(payload, controller)
      return
    }
    if (trueAltitudeQueryMode.value) {
      if (attributeTopicMode.value) chartSummary.value = null
      const pagedResult = await queryAndRenderTrueAltitudePages(payload, controller)
      if (!pagedResult || controller.signal.aborted) return
      if (pagedResult.total === 0) {
        error.value = attributeTopicMode.value ? '未查询到专题属性网格数据' : '未查询到空域网格数据'
        queryStats.value = { total: 0, status: 'empty' }
      }
      return
    }
    if (chartMode.value) {
      const pagedResult = await queryChartPagesForSelection(payload, controller)
      if (!pagedResult || controller.signal.aborted) return
      if (pagedResult.total === 0 && pagedResult.complete !== false) {
        error.value = '未查询到航图网格数据'
        queryStats.value = { total: 0, status: 'empty' }
      }
      return
    }

    const t0 = performance.now()
    const data = await (async () => {
          const endpoint = trueAltitudeQueryMode.value
            ? '/api/true-altitude-airspace/grid/region'
            : '/api/multiSource/airSpaceDB/grid/region'
          const resp = await fetch(endpoint, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
            signal: controller.signal,
          })
          if (!resp.ok) throw new Error(await errorMessage(resp, `请求失败，状态码 ${resp.status}`))
          return resp.json()
        })()
    const runtime = performance.now() - t0
    result.value = data
    console.log('[空域网格查询] 原始返回:', data)
    if (chartMode.value) {
      console.info('[航图专题网格诊断]', {
        datasetId: data?.data?.datasetId,
        datasetVersion: data?.data?.datasetVersion,
        matchedCount: data?.data?.matchedCount,
        mappingCount: data?.data?.mappingCount,
        truncated: data?.data?.truncated,
        returnedCells: data?.data?.cells?.length,
      })
    }

    // 解析返回数据
    let rawGrids = null
    if (data?.data?.grids && data.data.grids.length > 0) {
      rawGrids = data.data.grids
    } else if (data?.data?.cells && data.data.cells.length > 0) {
      rawGrids = data.data.cells
    } else if (data?.data?.features && data.data.features.length > 0) {
      rawGrids = data.data.features
    } else if (data?.data?.airspace && Array.isArray(data.data.airspace) && data.data.airspace.length > 0) {
      // 新接口返回格式：data.data.airspace[]
      rawGrids = data.data.airspace
    } else if (Array.isArray(data?.data)) {
      rawGrids = data.data
    } else if (data?.airspace && Array.isArray(data.airspace)) {
      // 备用格式：data.airspace[]
      rawGrids = data.airspace
    }

    if (!rawGrids || rawGrids.length === 0) {
      error.value = '未查询到空域网格数据'
      totalCount = 0
    } else {
      gridsData.value = rawGrids
      totalCount = rawGrids.length
    }

    queryStats.value = {
      total: totalCount,
      status: data?.success === true ? 'success' : (data?.status || 'unknown'),
    }

    // 如果返回了格网数据，通知地图组件显示
    if (gridsData.value.length > 0) {
      const cells = await buildDisplayedCells(gridsData.value, controller.signal)

      queryStats.value.total = chartMode.value ? cells.length : totalCount
      if (chartMode.value) {
        chartSummary.value = {
          ...chartSummary.value,
          baseDatasetId: data?.data?.datasetId || airspaceGridForm.datasetId,
          baseDatasetVersion: data?.data?.datasetVersion,
          mappings: Number(data?.data?.mappingCount) || 0,
          lod13Grids: Number(data?.data?.lod13Count) || 0,
          truncated: data?.data?.truncated === true,
        }
      }

      console.log('[空域网格查询] 转换后的 cells 前3条:', JSON.stringify(cells.slice(0, 3)))
      emit('showGrid', { cells, level: queryLevel, runtime })
    }
  } catch (err) {
    if (err?.name === 'AbortError') {
      error.value = manualTimedOut
        ? `请求超时（${timeoutSeconds}s），请缩小查询区域或收紧专题条件后重试`
        : '查询已取消'
      console.warn('[空域网格查询] 请求被中止:', manualTimedOut ? '超时' : '用户取消')
      queryStats.value = {
        ...(queryStats.value || { total: 0 }),
        complete: false,
        status: manualTimedOut ? 'timeout' : 'cancelled',
      }
    } else {
      console.error('[空域网格查询] 请求错误:', err)
      error.value = err?.message || '请求失败，请稍后重试'
      queryStats.value = {
        ...(queryStats.value || { total: 0 }),
        complete: false,
        status: 'error',
      }
    }
  } finally {
    // 清理超时定时器和 controller 引用
    if (manualTimeoutId) {
      clearTimeout(manualTimeoutId)
      manualTimeoutId = null
    }
    manualAbortController = null
    loading.value = false
  }
}

function clearGrids() {
  resetForm()
  resetResultAggregation()
  cancelManualQuery()
  abortController?.abort()
  abortController = null
  dynamicLoading.value = false
  emit('showGrid', { cells: [] })
}
</script>

<template>
  <div class="airspace-grid-query">
    <template v-if="trueAltitudeMode || functionName === '空域网格查询' || chartMode">
      <!-- 层级设置 -->
      <div class="form-group">
        <div class="group-title">层级设置</div>
        <div class="level-row">
          <div v-if="trueAltitudeMode || chartMode" class="fixed-level">
            {{ chartMode ? 'Level 17（航图统一层级）' : (selectedTrueAltitudeDataset ? `Level ${airspaceGridForm.level}（活动版本固定层级）` : '请先选择数据集') }}
          </div>
          <select
            v-else
            id="agq-level"
            v-model.number="airspaceGridForm.level"
            class="level-select"
          >
            <option :value="null" disabled>选择层级</option>
            <option v-for="lvl in 22" :key="lvl - 1" :value="lvl - 1">{{ lvl - 1 }}</option>
          </select>
        </div>
      </div>

      <!-- 真高数据集 -->
      <div v-if="trueAltitudeDatasetMode" class="form-group">
        <div class="dataset-title-row">
          <div class="group-title">{{ chartMode ? '真高空域基底' : '真高数据集' }}</div>
          <button type="button" class="dataset-refresh" :disabled="datasetLoading" @click="loadTrueAltitudeDatasets">
            {{ datasetLoading ? '加载中...' : '刷新' }}
          </button>
        </div>
        <input
          v-if="chartMode"
          v-model.trim="airspaceGridForm.datasetId"
          list="true-altitude-dataset-options"
          type="text"
          class="airspace-id-input"
          placeholder="选择或输入真高空域 datasetId"
        >
        <datalist v-if="chartMode" id="true-altitude-dataset-options">
          <option v-for="dataset in trueAltitudeDatasets" :key="dataset.datasetId" :value="dataset.datasetId">
            v{{ dataset.activeVersion }} · L{{ dataset.activeLevel }}
          </option>
        </datalist>
        <select v-else v-model="airspaceGridForm.datasetId" class="level-select" :disabled="datasetLoading">
          <option value="" disabled>{{ datasetLoading ? '正在加载数据集' : '选择已激活数据集' }}</option>
          <option v-for="dataset in trueAltitudeDatasets" :key="dataset.datasetId" :value="dataset.datasetId">
            {{ dataset.datasetId }} · v{{ dataset.activeVersion }} · L{{ dataset.activeLevel }}
          </option>
        </select>
        <div v-if="selectedTrueAltitudeDataset" class="dataset-hint">
          活动版本 v{{ selectedTrueAltitudeDataset.activeVersion }}；权威层 L{{ selectedTrueAltitudeDataset.activeLevel }}；可用真高
          {{ selectedTrueAltitudeDataset.minAgl ?? 0 }}–{{ selectedTrueAltitudeDataset.maxAgl ?? '—' }} m
        </div>
        <template v-if="trueAltitudeMode">
          <div class="dataset-title-row attribute-layer-row">
            <div class="group-title">查询精度</div>
          </div>
          <select
            v-model="trueAltitudeResolutionMode"
            class="level-select"
            :disabled="loading || dynamicZoomEnabled"
          >
            <option :value="TRUE_ALTITUDE_QUERY_MODE.LOD">LOD 查询（大范围自动降级）</option>
            <option :value="TRUE_ALTITUDE_QUERY_MODE.HIGHEST_RESOLUTION">最高精度直查（原始权威层）</option>
          </select>
          <div class="dataset-hint">
            <template v-if="trueAltitudeLodEnabled">
              按 100,000 个显示节点预算选择预生成层级；小范围无需降级时仍返回权威层。
            </template>
            <template v-else>
              固定查询权威层 L{{ selectedTrueAltitudeDataset?.activeLevel ?? airspaceGridForm.level }}，逐页显示全部原始格元，不使用 LOD；大范围查询可能显著增加耗时和显存占用。
            </template>
          </div>
        </template>
        <div v-if="datasetError" class="error-box dataset-error">{{ datasetError }}</div>
        <HelpTooltip target="input[list=&quot;true-altitude-dataset-options&quot;]" v-if="chartMode && !trueAltitudeDatasets.length">
          未加载到数据集清单时仍可手动输入 datasetId。
        </HelpTooltip>
        <template v-if="chartMode">
          <div class="dataset-title-row attribute-layer-row">
            <div class="group-title">查询内容</div>
            <button type="button" class="dataset-refresh" :disabled="attributeCatalogLoading" @click="refreshQueryCatalog">
              {{ attributeCatalogLoading ? '加载中...' : '刷新目录' }}
            </button>
          </div>
          <select v-model="selectedGridAttributeCode" class="level-select" :disabled="loading || dynamicZoomEnabled || (attributeCatalogLoading && !attributeCatalogItems.length)">
            <option value="">航图实体要素</option>
            <optgroup v-for="group in gridAttributeTopicGroups" :key="group.label" :label="group.label">
              <option
                v-for="attribute in group.topics"
                :key="attribute.code"
                :value="attribute.code"
                :disabled="attribute.disabled === true"
              >
                {{ attribute.label }}
              </option>
            </optgroup>
          </select>
          <div v-if="attributeCatalogError" class="error-box dataset-error">{{ attributeCatalogError }}</div>
          <div v-else-if="attributeCatalogNotice" class="dataset-hint">{{ attributeCatalogNotice }}</div>
          <div v-else-if="!attributeCatalogLoading && !gridAttributeTopicGroups.length" class="dataset-hint">
            {{ selectedTrueAltitudeDataset ? '当前活动空域版本暂无已启用并绑定的场属性。' : '选择已激活的空域数据集后显示可用场属性。' }}
          </div>
          <label v-if="selectedGridAttributeCode" class="dataset-hint">
            <input v-model="overlayChartEnabled" type="checkbox" :disabled="loading || dynamicZoomEnabled" />
            叠加航图实体要素
          </label>
          <ChartLegend v-if="selectedGridAttributeCode" :attribute-code="selectedGridAttributeCode" />
          <div v-if="selectedGridAttributeCode" class="dataset-hint">
            <template v-if="attributeLodActive">
              {{ attributeLodLevelMode === 'fixed14' ? '固定使用 L14 聚合网格' : '按显示预算自动选择 LOD 网格' }}，属性采用“{{ selectedAttributeLodAggregationLabel }}”聚合；边界覆盖及命中数是概略值。
            </template>
            <template v-else>
              专题属性按原始 L17 网格查询并逐页渲染，不使用粗层 LOD 聚合。
            </template>
          </div>
          <label v-if="selectedGridAttributeCode && selectedAttributeLodAggregation && !weatherSurfaceTopic" class="dataset-hint">
            <input v-model="attributeLodEnabled" type="checkbox" :disabled="loading || dynamicZoomEnabled" />
            LOD 聚合网格显示（试验，默认关闭）
          </label>
          <div v-if="attributeLodActive" class="dataset-hint">
            <label for="attribute-lod-level">聚合显示层级</label>
            <select id="attribute-lod-level" v-model="attributeLodLevelMode" :disabled="loading || dynamicZoomEnabled">
              <option value="auto">自动选层（约 10 万格预算）</option>
              <option value="fixed14">固定 L14</option>
            </select>
            <div>固定 L14 仍需实时聚合原始属性；范围过大时请缩小区域或真高区间。</div>
          </div>
          <div v-if="selectedGridAttributeCode && !selectedAttributeLodAggregation && !weatherSurfaceTopic" class="dataset-hint">
            当前属性尚未定义安全的 LOD 聚合策略，只能显示原始格元。
          </div>
          <div v-if="weatherSurfaceTopic" class="dataset-hint">
            <label><input v-model="projectWeatherToAllHeights" type="checkbox" :disabled="loading || dynamicZoomEnabled" />将二维气象参考值关联到全部高度</label>
            <div>默认显示最低离地带；全高度关联仍是同一地表日统计量，不代表各飞行高度实况。</div>
            <div v-if="chartSummary?.sourceMetadata">源日期：{{ chartSummary.sourceMetadata.sourceDate }}；源变量：{{ chartSummary.sourceMetadata.sourceVariable }}；单位：{{ chartSummary.sourceMetadata.unit }}</div>
          </div>
          <HelpTooltip target="select.level-select:has(option[value=&quot;&quot;])" v-if="GRID_ATTRIBUTE_TOPICS.find(item => item.code === selectedGridAttributeCode)?.kind === 'emf'">
            颜色表示信号覆盖强度：数值越大，信号越好；红色表示较弱，黄色表示中间档，绿色表示较强。
            请先完成对应属性的入库和激活；无结果时请核对场数据目录、空域绑定及查询范围。
          </HelpTooltip>
        </template>
        <label v-if="trueAltitudeMode && trueAltitudeLodEnabled" class="dataset-hint">
          <input v-model="experimentalMixedResolution" type="checkbox" :disabled="loading || dynamicZoomEnabled || Boolean(selectedGridAttributeCode)" />
          混合多粒度网格（试验，默认关闭）
        </label>
        <div v-if="trueAltitudeMode && trueAltitudeLodEnabled && experimentalMixedResolution" class="dataset-hint">
          内部粗网格、边界细网格；精确统计继续分页，最多绘制 100,000 个显示网格。关闭可回退原查询。
        </div>
      </div>

      <!-- 普通空域ID -->
      <div v-else class="form-group">
        <div class="group-title">空域ID</div>
        <input
          v-model="airspaceGridForm.airspaceId"
          list="airspace-options"
          type="text"
          class="airspace-id-input"
          placeholder="选择或输入空域ID"
        >
        <datalist id="airspace-options">
          <option v-for="airspaceId in airspaceOptions" :key="airspaceId" :value="airspaceId" />
        </datalist>
      </div>

      <div v-if="chartSelectionRequired" class="form-group">
        <label class="dataset-hint">
          <input v-model="simplifiedChartQuery" type="checkbox" :disabled="loading || dynamicLoading"
            aria-describedby="simplified-chart-query-hint chart-query-options-hint" />
          按需加载详情（精简查询）
        </label>
        <HelpTooltip target="label:has(input[aria-describedby~=&quot;simplified-chart-query-hint&quot;])" id="simplified-chart-query-hint">勾选后，先显示网格及要素类别，点击地图中的网格时再加载该网格的完整关联属性，减少首次查询的数据量。不勾选则在查询时一并加载详情。</HelpTooltip>
        <label class="dataset-hint">
          <input v-model="progressiveChartQuery" type="checkbox"
            aria-describedby="progressive-chart-query-hint chart-query-options-hint"
            :disabled="!simplifiedChartQuery || !chartMode || overlayChartActive || loading || dynamicLoading" />
          边加载边显示（渐进加载）
        </label>
        <HelpTooltip target="label:has(input[aria-describedby~=&quot;progressive-chart-query-hint&quot;])" id="progressive-chart-query-hint">勾选后，各数据来源每返回一批网格就显示一批，无需等待其他来源；加载期间，网格的要素类别和颜色可能继续更新。需先勾选“按需加载详情”，叠加查询时不可用。</HelpTooltip>
        <HelpTooltip target="label:has(input[aria-describedby~=&quot;chart-query-options-hint&quot;])" id="chart-query-options-hint">以上选项修改后，在下次查询时生效。</HelpTooltip>
        <div v-if="progressiveChartQuery && simplifiedChartQuery && chartMode && !overlayChartActive" class="dataset-hint">
          <div v-for="status in Object.values(progressiveSourceStatus)" :key="status.source">
            {{ status.source }}：{{ status.status === 'error' ? status.message : status.status === 'success' ? '已完成' : '加载中' }}
            （{{ status.pages }} 页）
          </div>
        </div>
        <div class="dataset-title-row">
          <div class="group-title">查询要素（已选 {{ selectedDatasetIds.length }}）</div>
          <div class="dataset-actions">
            <button type="button" :disabled="chartDatasetLoading" @click="loadChartDatasets">刷新</button>
            <button type="button" :disabled="chartDatasetLoading || !chartDatasets.length" @click="selectAllDatasets">全选</button>
            <button type="button" :disabled="chartDatasetLoading || !selectedDatasetIds.length" @click="clearDatasetSelection">清空</button>
          </div>
        </div>
        <div v-if="chartDatasetLoading" class="dataset-hint">正在读取当前活动要素…</div>
        <div v-else-if="chartDatasetError" class="dataset-hint dataset-error">{{ chartDatasetError }}</div>
        <div v-if="!chartDatasetLoading && chartDatasets.length" class="dataset-tree">
          <ChartDatasetTreeNode
            v-for="node in chartDatasetTree"
            :key="node.id"
            :node="node"
            :selected-dataset-ids="selectedDatasetIds"
            @toggle="setDatasetIdsSelected"
          />
        </div>
        <template v-if="overlayChartActive">
          <label class="dataset-hint">
            静态要素外围扩展距离
            <select v-model.number="overlayPaddingMeters" class="level-select" :disabled="loading || dynamicZoomEnabled">
              <option v-for="meters in overlayPaddingOptions" :key="meters" :value="meters">{{ meters === 0 ? '不扩展（与场属性同范围）' : `向四周各扩展约 ${meters} 米` }}</option>
            </select>
          </label>
          <div class="group-title">静态要素海拔范围（MSL，米）</div>
          <div class="height-grid">
            <label class="coord-line">最低<input v-model.number="airspaceGridForm.bottom" type="number" min="0" step="10" class="airspace-id-input" :disabled="loading || dynamicZoomEnabled" /></label>
            <label class="coord-line">最高<input v-model.number="airspaceGridForm.top" type="number" min="0" step="10" class="airspace-id-input" :disabled="loading || dynamicZoomEnabled" /></label>
          </div>
          <HelpTooltip target=".height-grid, select:has(option[value=&quot;0&quot;])">场属性保留原查询边界，静态要素向四周外扩。两类数据同时查询，分别使用 AGL 真高与 MSL 海拔范围，格网单元保持原样。</HelpTooltip>
        </template>
        <HelpTooltip target=".dataset-title-row, .dataset-tree">静态要素来自已有 Feature 和网格映射的活动 Dataset；建筑物来自后端已入库模型格网，不依赖本地模型文件。仅查询已勾选项。</HelpTooltip>
      </div>

      <!-- 查询边界 -->
      <div class="form-group">
        <div class="group-title">{{ overlayChartActive ? '场属性查询边界' : '查询边界' }}</div>
        <div class="boundary-presets" aria-label="查询边界预设">
          <button
            v-for="preset in boundaryPresets"
            :key="preset.id"
            type="button"
            :disabled="loading"
            @click="applyBoundaryPreset(preset.bounds)"
          >
            {{ preset.label }}
          </button>
        </div>
        <div class="coord-grid">
          <div class="coord-line">
            <span class="coord-label">西</span>
            <input
              v-model.number="airspaceGridForm.minLon"
              type="number"
              step="0.0001"
              placeholder="经度"
            >
            <span class="coord-label">东</span>
            <input
              v-model.number="airspaceGridForm.maxLon"
              type="number"
              step="0.0001"
              placeholder="经度"
            >
          </div>
          <div class="coord-line">
            <span class="coord-label">南</span>
            <input
              v-model.number="airspaceGridForm.minLat"
              type="number"
              step="0.0001"
              placeholder="纬度"
            >
            <span class="coord-label">北</span>
            <input
              v-model.number="airspaceGridForm.maxLat"
              type="number"
              step="0.0001"
              placeholder="纬度"
            >
          </div>
        </div>
        <button class="btn-view" @click="requestViewBounds" :disabled="loading">
          获取当前视图
        </button>
        <!-- 动态缩放开关 -->
        <button
          class="btn-dynamic-zoom"
          :class="{ active: dynamicZoomEnabled }"
          @click="toggleDynamicZoom"
          :disabled="loading"
          type="button"
        >
          <ZoomIn :size="14" />
          <span>{{ dynamicZoomEnabled ? '关闭视野联动' : '开启视野联动' }}</span>
          <Loader2 v-if="dynamicLoading" :size="12" class="spin" />
        </button>
      </div>

      <!-- 高程/真高参数 -->
      <div class="form-group">
        <div class="group-title">{{ trueAltitudeQueryMode ? '真高范围（AGL）' : (chartMode ? '海拔范围（MSL）' : '高程参数') }}</div>
        <div class="height-grid">
          <div class="coord-line">
            <span class="coord-label">{{ trueAltitudeQueryMode ? '最低' : '底' }}</span>
            <div class="param-input-combo">
              <input
                v-if="trueAltitudeQueryMode"
                v-model.number="airspaceGridForm.minAgl"
                type="number"
                step="10"
                min="0"
                class="height-input"
                placeholder="输入值"
              >
              <input
                v-else
                v-model.number="airspaceGridForm.bottom"
                type="number"
                step="10"
                min="0"
                class="height-input"
                placeholder="输入值"
              >
              <select
                class="param-preset-select"
                @change="trueAltitudeQueryMode ? onMinAglPresetChange($event) : onBottomPresetChange($event)"
              >
                <option value="">快选</option>
                <option v-for="h in heightPresetOptions" :key="`bottom-${h}`" :value="h">{{ h }}</option>
              </select>
            </div>
          </div>
          <div class="coord-line">
            <span class="coord-label">{{ trueAltitudeQueryMode ? '最高' : '顶' }}</span>
            <div class="param-input-combo">
              <input
                v-if="trueAltitudeQueryMode"
                v-model.number="airspaceGridForm.maxAgl"
                type="number"
                step="10"
                min="0"
                class="height-input"
                placeholder="输入值"
              >
              <input
                v-else
                v-model.number="airspaceGridForm.top"
                type="number"
                step="10"
                min="0"
                class="height-input"
                placeholder="输入值"
              >
              <select
                class="param-preset-select"
                @change="trueAltitudeQueryMode ? onMaxAglPresetChange($event) : onTopPresetChange($event)"
              >
                <option value="">快选</option>
                <option v-for="h in heightPresetOptions" :key="`top-${h}`" :value="h">{{ h }}</option>
              </select>
            </div>
          </div>
        </div>
      </div>

      <!-- 操作按钮 -->
      <div class="btn-row">
        <button
          class="btn-query"
          @click="submitAirspaceGridQuery"
          :disabled="loading || dynamicZoomEnabled || datasetLoading || (chartSelectionRequired && !selectedDatasetIds.length) || (trueAltitudeDatasetMode && !airspaceGridForm.datasetId)"
        >
          <span>{{ loading ? '查询中...' : (overlayChartActive ? '查询并叠加展示' : attributeTopicMode ? '查询并展示专题属性' : (chartMode ? '查询并展示航图要素' : (trueAltitudeMode ? '查询真高网格' : '查询'))) }}</span>
        </button>
        <button v-if="loading" class="btn-cancel" @click="cancelManualQuery" type="button">
          <span>取消</span>
        </button>
        <button v-else class="btn-clear" @click="clearGrids" :disabled="!result">
          <span>清除网格</span>
        </button>
      </div>

      <template v-if="trueAltitudeMode">
        <div class="form-group">
          <label class="group-title" for="true-altitude-aggregation-min-level">最小聚合层级</label>
          <input id="true-altitude-aggregation-min-level" v-model.number="resultAggregationMinLevel"
            type="number" min="1" max="21" step="1" class="airspace-id-input"
            :disabled="loading || dynamicLoading || dynamicZoomEnabled || resultAggregationLoading || resultAggregationCount !== null">
        </div>
        <div class="btn-row result-aggregation-controls">
          <button class="btn-query" @click="aggregateTrueAltitudeResult" :disabled="!canAggregateResult">
            {{ resultAggregationLoading ? '聚合中...' : '聚合网格（试验）' }}
          </button>
          <button v-if="resultAggregationCount !== null" class="btn-query" @click="restoreTrueAltitudeResult">
            恢复查询网格
          </button>
        </div>
        <HelpTooltip target=".result-aggregation-controls button">
          查询完成后可聚合本次显示的网格，命中统计保持不变；LOD 查询聚合的是本次 LOD 格元。
          最小聚合层级默认为 1，完整兄弟网格合并至该层级或无法继续合并时停止。
        </HelpTooltip>
        <div v-if="dynamicZoomEnabled" class="dataset-hint">请先关闭动态缩放，再聚合查询结果。</div>
        <div v-if="aggregationInputCount > MAX_RESULT_AGGREGATION_CODES" class="dataset-hint">
          本次显示超过 10 万个网格，请缩小查询范围后重试；不会截取部分网格提交聚合。
        </div>
        <div v-if="resultAggregationError" class="error-box">{{ resultAggregationError }}；当前网格显示保留。</div>
      </template>

      <!-- 错误提示 -->
      <div v-if="error" class="error-box">{{ error }}</div>

      <!-- 查询结果 -->
      <div v-if="overlayStats" class="result-box">
        <div v-for="(label, kind) in { field: '场属性', chart: '航图要素' }" :key="kind">
          <div class="result-row">
            <span class="result-label">{{ label }}{{ overlayStats[kind].lod ? ' LOD 覆盖' : '网格' }}</span>
            <span class="result-num">{{ Number(overlayStats[kind].total).toLocaleString() }}</span>
          </div>
          <div class="result-meta">
            {{ overlayStatusLabels[overlayStats[kind].status] }}
            <span v-if="overlayStats[kind].lod"> · 显示节点 {{ overlayStats[kind].displayed }}（概略覆盖）</span>
          </div>
        </div>
        <div class="dataset-hint">两类结果可能覆盖相同网格，数量分别统计，不相加。</div>
      </div>
      <div v-else-if="queryStats" class="result-box">
        <div class="result-row">
          <span class="result-label">{{ queryStats.countExact ? (queryStats.complete ? '精确命中' : '累计命中') : (queryStats.lod ? 'LOD 覆盖' : '原始命中') }}</span>
          <span class="result-num">{{ Number(queryStats.total).toLocaleString() }}</span>
        </div>
        <div v-if="trueAltitudeMode && resultAggregationCount !== null" class="result-row">
          <span class="result-label">聚合后显示节点</span>
          <span class="result-num">{{ resultAggregationCount.toLocaleString() }}</span>
        </div>
        <div v-if="queryStats.lod" class="result-row">
          <span class="result-label">{{ trueAltitudeMode && resultAggregationCount !== null ? '聚合前显示节点' : '显示节点' }}</span>
          <span class="result-num">{{ Number(queryStats.displayed).toLocaleString() }}</span>
        </div>
        <div v-if="queryStats.lod" class="result-meta">{{ queryStats.mixedResolution ? queryStats.levels : `预生成 L${queryStats.renderLevel}` }} · 权威层 L{{ queryStats.sourceLevel }}</div>
        <div v-if="trueAltitudeMode && queryStats.status !== 'loading'" class="result-meta">
          查询精度：{{ queryStats.requestedLod ? (queryStats.lod ? 'LOD' : 'LOD（本次使用最高精度）') : '最高精度直查' }}
        </div>
        <div v-if="queryStats.displayCoarsened" class="dataset-hint">显示节点已按父层级合并到预算内；区域保持完整概略覆盖，精确命中数仍按 L17 统计。</div>
        <div class="result-row">
          <span class="result-label">状态</span>
          <span
            class="result-status"
            :class="{
              success: !loading && !dynamicLoading && queryStats.status === 'success',
              querying: loading || dynamicLoading || queryStats.status === 'loading',
            }"
          >
            {{
              loading || dynamicLoading || queryStats.status === 'loading'
                ? `查询中${queryStats.pages ? `（已加载 ${queryStats.pages} 页）` : '…'}`
                : queryStats.status === 'success'
                  ? '已完成'
                  : queryStats.status === 'empty'
                    ? '已完成（无结果）'
                    : queryStats.status === 'cancelled'
                      ? '已取消'
                      : queryStats.status === 'timeout'
                        ? '已超时'
                        : queryStats.status === 'error'
                          ? '查询失败'
                          : queryStats.status
            }}
          </span>
        </div>
        <!-- 动态缩放耗时 -->
        <div v-if="dynamicZoomEnabled && dynamicRuntime > 0" class="result-row runtime-row">
          <span class="result-label">缩放耗时</span>
          <span class="result-num runtime-num" :class="{ slow: dynamicRuntime > 1000 }">{{ dynamicRuntime }} ms</span>
        </div>
      </div>

      <div v-if="chartMode && chartSummary" class="chart-summary">
        <div class="chart-summary-title">航图要素</div>
        <div v-if="chartSummary.baseDatasetId" class="result-meta">
          真高基底 {{ chartSummary.baseDatasetId }}<span v-if="chartSummary.baseDatasetVersion != null"> · v{{ chartSummary.baseDatasetVersion }}</span>
        </div>
        <div class="chart-summary-counts">
          <span>要素网格 <b>{{ chartSummary.grids }}</b></span>
          <span>{{ chartSummary.displayOnly ? '二维覆盖格元' : '二维要素' }} <b>{{ chartSummary.features2D }}</b></span>
          <span>{{ chartSummary.displayOnly ? '三维覆盖格元' : '三维要素' }} <b>{{ chartSummary.features3D }}</b></span>
          <span v-if="chartSummary.lod13Grids">LOD1.3网格 <b>{{ chartSummary.lod13Grids }}</b></span>
          <span v-if="!chartSummary.displayOnly">关联映射 <b>{{ chartSummary.mappings }}</b></span>
        </div>
        <div v-if="chartSummary.truncated" class="chart-warning">航图数据未完整加载，当前统计仅代表已加载部分。请缩小区域或检查查询提示。</div>
        <ChartLegend v-if="chartSummary.datasets.length" :items="chartSummary.datasets" />
      </div>

      <!-- 动态缩放提示 -->
      <div v-if="dynamicZoomEnabled" class="dynamic-zoom-hint">
        <Loader2 v-if="dynamicLoading" :size="12" class="spin" />
        <span>{{ dynamicLoading ? '正在根据视图加载...' : (chartMode ? '移动/缩放地图即可刷新航图要素网格' : '移动/缩放地图即可自动刷新格网') }}</span>
      </div>

      <!-- 无数据 -->
      <div v-if="result?.data && queryStats?.total === 0" class="empty-box">
        该区域未查询到网格数据
      </div>
    </template>
  </div>
</template>

<style scoped>
.airspace-grid-query {
  padding: 0;
  width: 100%;
  box-sizing: border-box;
  position: relative;
}

/* 表单组 */
.form-group {
  margin-bottom: 12px;
}

.group-title {
  font-size: 15px;
  font-weight: 600;
  color: #334155;
  margin-bottom: 8px;
}

.dataset-title-row,
.dataset-actions,
.dataset-option {
  display: flex;
  align-items: center;
}

.dataset-title-row {
  justify-content: space-between;
}

.dataset-title-row .group-title {
  margin-bottom: 0;
}

.dataset-actions {
  gap: 4px;
}

.dataset-actions button {
  padding: 2px 7px;
  border: 1px solid #bae6fd;
  border-radius: 4px;
  background: #f0f9ff;
  color: #0369a1;
  cursor: pointer;
}

.dataset-actions button:disabled {
  cursor: not-allowed;
  opacity: 0.55;
}

.dataset-refresh {
  padding: 2px 7px;
  border: 1px solid #bae6fd;
  border-radius: 4px;
  background: #f0f9ff;
  color: #0369a1;
  cursor: pointer;
}

.dataset-refresh:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.dataset-error {
  margin-top: 8px;
  margin-bottom: 0;
  color: #dc2626;
}

.dataset-tree {
  height: clamp(240px, 36dvh, 380px);
  margin-top: 8px;
  overflow-y: auto;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #fff;
}

.tree-group > summary,
.tree-theme > summary {
  padding: 6px 8px;
  color: #1e3a5f;
  cursor: pointer;
  font-size: 13px;
  font-weight: 600;
}

.tree-theme > summary {
  padding-left: 20px;
  color: #475569;
  font-size: 12px;
  font-weight: 500;
}

.tree-group > summary input,
.tree-theme > summary input {
  margin: 0 6px 0 0;
}

.dataset-option {
  gap: 7px;
  padding: 6px 8px;
  color: #334155;
  font-size: 12px;
  cursor: pointer;
  padding-left: 42px;
}

.dataset-option:hover {
  background: #f8fafc;
}

.dataset-option i {
  width: 10px;
  height: 10px;
  flex: 0 0 10px;
  border-radius: 2px;
}

.dataset-option span {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.dataset-dimension {
  flex: 0 0 auto;
  padding: 1px 4px;
  border-radius: 4px;
  background: #e2e8f0;
  color: #475569;
  font-size: 10px;
  font-weight: 600;
}

.dataset-dimension.is-3d {
  background: #fee2e2;
  color: #b91c1c;
}

.dataset-hint {
  margin-top: 5px;
  color: #64748b;
  font-size: 11px;
}

/* 层级选择 */
.level-row {
  display: flex;
  align-items: center;
}

.fixed-level {
  width: 100%;
  padding: 9px 10px;
  border: 1px solid #bae6fd;
  border-radius: 6px;
  background: #f0f9ff;
  color: #0369a1;
  font-size: 14px;
  box-sizing: border-box;
}

.level-select {
  flex: 1;
  height: 34px;
  padding: 0 10px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #fff;
  color: #334155;
  font-size: 14px;
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='10' viewBox='0 0 24 24' fill='none' stroke='%2364748b' stroke-width='2'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
}

.level-select:focus {
  outline: none;
  border-color: #7db8e0;
  box-shadow: 0 0 0 3px rgba(91, 159, 212, 0.15);
}

.airspace-id-input {
  width: 100%;
  height: 34px;
  padding: 0 10px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #fff;
  color: #334155;
  font-size: 14px;
  box-sizing: border-box;
}

.airspace-id-input::placeholder {
  color: #999;
}

.airspace-id-input:focus {
  outline: none;
  border-color: #7db8e0;
  box-shadow: 0 0 0 3px rgba(91, 159, 212, 0.15);
}

/* 坐标网格 */
.boundary-presets {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 6px;
  margin-bottom: 8px;
}

.boundary-presets button {
  min-width: 0;
  height: 30px;
  padding: 0 8px;
  border: 1px solid #bae6fd;
  border-radius: 6px;
  background: #f0f9ff;
  color: #0369a1;
  font-size: 13px;
  cursor: pointer;
}

.boundary-presets button:hover:not(:disabled) {
  border-color: #7dd3fc;
  background: #e0f2fe;
}

.boundary-presets button:disabled {
  cursor: not-allowed;
  opacity: 0.55;
}

.coord-grid {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.coord-line {
  display: flex;
  align-items: center;
  gap: 4px;
}

.coord-label {
  width: 22px;
  font-size: 14px;
  color: #334155;
  text-align: center;
  flex-shrink: 0;
}

.coord-line input {
  flex: 1;
  min-width: 0;
  height: 34px;
  padding: 0 10px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #fff;
  color: #334155;
  font-size: 14px;
}

.coord-line input::placeholder {
  color: #999;
}

.coord-line input:focus {
  outline: none;
  border-color: #7db8e0;
  box-shadow: 0 0 0 3px rgba(91, 159, 212, 0.15);
}

/* 高程参数 */
.height-grid {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.param-input-combo {
  flex: 1;
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 6px;
}

.height-input {
  flex: 1;
  min-width: 0;
  height: 34px;
  padding: 0 10px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #fff;
  color: #334155;
  font-size: 14px;
  box-sizing: border-box;
}

.height-input:focus {
  outline: none;
  border-color: #7db8e0;
  box-shadow: 0 0 0 3px rgba(91, 159, 212, 0.15);
}

.height-input::placeholder {
  color: #999;
}

.param-preset-select {
  flex: 0 0 56px;
  height: 34px;
  padding: 0 6px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #f5f3f0;
  color: #475569;
  font-size: 13px;
  cursor: pointer;
  box-sizing: border-box;
}

.param-preset-select:focus {
  outline: none;
  border-color: #7db8e0;
  box-shadow: 0 0 0 3px rgba(91, 159, 212, 0.15);
}

/* 获取视图按钮 */
.btn-view {
  width: 100%;
  height: 36px;
  margin-top: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: #f5f3f0;
  color: #334155;
  font-size: 14px;
  cursor: pointer;
}

.btn-view:hover:not(:disabled) {
  background: #e8e8e8;
}

.btn-view:disabled {
  color: #999;
  cursor: not-allowed;
}

/* 动态缩放按钮 */
.btn-dynamic-zoom {
  width: 100%;
  height: 36px;
  margin-top: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: #f5f3f0;
  color: #334155;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.15s ease;
}

.btn-dynamic-zoom:hover:not(:disabled) {
  background: #e8f0fe;
  border-color: #7db8e0;
}

.btn-dynamic-zoom.active {
  background: linear-gradient(135deg, #7db8e0, #5b9fd4);
  border-color: #5b9fd4;
  color: #fff;
}

.btn-dynamic-zoom.active:hover {
  background: linear-gradient(135deg, #6aa8d4, #4a8fc4);
}

.btn-dynamic-zoom:disabled {
  color: #999;
  cursor: not-allowed;
}

/* 动态缩放耗时 */
.result-row.runtime-row {
  flex: 0 0 auto;
  min-width: 100px;
}

.runtime-num {
  font-variant-numeric: tabular-nums;
  color: #059669;
}

.runtime-num.slow {
  color: #dc2626;
}

/* 动态缩放提示 */
.dynamic-zoom-hint {
  margin-top: 8px;
  padding: 8px 10px;
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: #5b9fd4;
  background: #eef6fc;
  border: 1px solid #cfe3f4;
  border-radius: 6px;
}

.spin {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* 按钮行 */
.btn-row {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
}

.btn-query {
  flex: 1;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  background: linear-gradient(135deg, #7db8e0, #5b9fd4);
  border: none;
  color: #fff;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
}

.btn-query:hover:not(:disabled) {
  background: linear-gradient(135deg, #6aa8d4, #4a8fc4);
}

.btn-query:disabled {
  background: #e2e8f0;
  color: #94a3b8;
  cursor: not-allowed;
}

.btn-clear {
  width: 88px;
  white-space: nowrap;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #475569;
  font-size: 15px;
  cursor: pointer;
}

.btn-clear:hover:not(:disabled) {
  background: #e8e8e8;
}

.btn-clear:disabled {
  color: #999;
  cursor: not-allowed;
}

/* 取消按钮 */
.btn-cancel {
  width: 88px;
  white-space: nowrap;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  background: #fff;
  border: 1px solid #fca5a5;
  color: #dc2626;
  font-size: 15px;
  cursor: pointer;
}

.btn-cancel:hover {
  background: #fef2f2;
}

/* 错误提示 */
.error-box {
  padding: 10px 12px;
  border: 1px solid #fca5a5;
  border-radius: 8px;
  background: #fef2f2;
  font-size: 14px;
  color: #dc2626;
  margin-bottom: 10px;
}

/* 结果区 */
.result-box {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 10px 12px;
  border: 1px solid #dbe4ec;
  border-radius: 8px;
  background: #f8fafc;
}

.result-row {
  display: grid;
  grid-template-columns: minmax(88px, auto) minmax(0, 1fr);
  align-items: baseline;
  gap: 12px;
}

.result-label {
  font-size: 13px;
  color: #64748b;
  white-space: nowrap;
}

.result-num {
  min-width: 0;
  font-size: 16px;
  font-weight: 600;
  color: #334155;
  text-align: right;
  font-variant-numeric: tabular-nums;
  word-break: keep-all;
}

.result-meta {
  color: #64748b;
  font-size: 12px;
  line-height: 1.5;
  text-align: right;
  white-space: normal;
  word-break: keep-all;
}

.result-status {
  font-size: 15px;
  font-weight: 600;
  color: #c00;
  text-align: right;
}

.result-status.success {
  color: #060;
}

.result-status.querying {
  color: #2563eb;
}

.chart-summary {
  margin-top: 10px;
  padding: 10px;
  border: 1px solid #bae6fd;
  border-radius: 8px;
  background: #f0f9ff;
}

.chart-summary-title {
  margin-bottom: 8px;
  color: #0c4a6e;
  font-size: 14px;
  font-weight: 600;
}

.chart-warning {
  margin-top: 8px;
  padding: 6px 8px;
  border-radius: 6px;
  background: #fff7ed;
  color: #c2410c;
  font-size: 12px;
  line-height: 1.5;
}

.chart-summary-counts {
  display: flex;
  flex-wrap: wrap;
  gap: 6px 12px;
  color: #475569;
  font-size: 12px;
}

.attribute-layer-row {
  margin-top: 12px;
}

/* 空状态 */
.empty-box {
  padding: 16px;
  text-align: center;
  color: #64748b;
  font-size: 14px;
  border: 1px dashed #d4c9b8;
  border-radius: 8px;
}
</style>
