<script setup>
import { onBeforeUnmount, reactive, ref, shallowRef } from 'vue'
import { errorMessage } from '../../../utils/http'
import { getModelGridSource, MODEL_GRID_SOURCES } from '../../../utils/modelGridSources.js'

const props = defineProps({
  serviceName: {
    type: String,
    default: '倾斜摄影网格化入库服务'
  },
  functionName: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['close', 'showPoint', 'showGrid', 'get-view-bounds'])

// ==================== 模型网格化 ====================
const osgbForm = reactive({
  inputFolder: '/app/data/osgbData',
  format: 'osgb',
  source: 'osgb',
  level: 14,
})
const osgbLoading = ref(false)
const osgbError = ref('')
const osgbResult = ref(null)

// ==================== OSGB 网格化聚合入库 ====================
const aggregationForm = reactive({
  source: 'osgb',
  format: 'auto',
  osgbFolder: '/app/data/osgbData',
  level: 9,
  minLevel: 0,
})
const aggregationLoading = ref(false)
const aggregationError = ref('')
const aggregationResult = ref(null)

// ==================== 模型网格查询 ====================
const triangleGridForm = reactive({
  level: 18,
  source: 'osgb',
})

// 网格层级快选选项
const levelOptions = [
  { value: 1, label: '层级 1' },
  { value: 2, label: '层级 2' },
  { value: 3, label: '层级 3' },
  { value: 4, label: '层级 4' },
  { value: 5, label: '层级 5' },
  { value: 6, label: '层级 6' },
  { value: 7, label: '层级 7' },
  { value: 8, label: '层级 8' },
  { value: 9, label: '层级 9' },
  { value: 10, label: '层级 10' },
  { value: 11, label: '层级 11' },
  { value: 12, label: '层级 12' },
  { value: 13, label: '层级 13' },
  { value: 14, label: '层级 14' },
  { value: 15, label: '层级 15' },
  { value: 16, label: '层级 16' },
  { value: 17, label: '层级 17' },
  { value: 18, label: '层级 18' },
  { value: 19, label: '层级 19' },
  { value: 20, label: '层级 20' },
  { value: 21, label: '层级 21' },
]

// osgb网格化（同步入库）的层级选项
const osgbLevelOptions = [
  { value: 9, label: '层级 9' },
  { value: 14, label: '层级 14' },
]

// osgb网格化聚合入库的层级选项
const aggregationLevelOptions = [
  { value: 9, label: '层级 9' },
  { value: 14, label: '层级 14' },
]

// 最小层级选项（0-5级）
const minLevelOptions = [
  { value: 0, label: '层级 0' },
  { value: 1, label: '层级 1' },
  { value: 2, label: '层级 2' },
  { value: 3, label: '层级 3' },
  { value: 4, label: '层级 4' },
  { value: 5, label: '层级 5' },
]

// 模型网格查询层级选择
function onLevelQuickSelect(event) {
  const value = Number(event.target.value)
  if (!isNaN(value)) {
    triangleGridForm.level = value
  }
}

function onModelSourceChange() {
  triangleGridForm.level = getModelGridSource(triangleGridForm.source).queryLevel
}

// osgb网格化层级选择
function onOsgbLevelSelect(event) {
  const value = Number(event.target.value)
  if (!isNaN(value)) {
    osgbForm.level = value
  }
}

// osgb网格化聚合入库层级选择
function onAggregationLevelSelect(event) {
  const value = Number(event.target.value)
  if (!isNaN(value)) {
    aggregationForm.level = value
  }
}

// osgb网格化聚合入库最小层级选择
function onAggregationMinLevelSelect(event) {
  const value = Number(event.target.value)
  if (!isNaN(value)) {
    aggregationForm.minLevel = value
  }
}

const triangleGridLoading = ref(false)
const triangleGridError = ref('')
const triangleGridResult = ref(null)
const queryStats = ref(null)
const gridsData = ref([])
const queryBounds = ref(null)
// 保留原查询几何，聚合仅替换显示，不覆盖原始查询结果。
const originalGridDisplay = shallowRef(null)
const modelAggregationMinLevel = ref(1)
const modelAggregationLoading = ref(false)
const modelAggregationError = ref('')
const aggregatedCellCount = ref(null)
const maxAggregationCodes = 100000
let modelGridRequest = null

function cancelModelGridRequest() {
  modelGridRequest?.abort()
  modelGridRequest = null
  triangleGridLoading.value = false
  modelAggregationLoading.value = false
}

onBeforeUnmount(cancelModelGridRequest)

function resetForm() {
  if (props.functionName === '模型网格化（直接入库）') {
    osgbError.value = ''
    osgbResult.value = null
  }
  if (props.functionName === 'osgb网格化聚合入库') {
    aggregationError.value = ''
    aggregationResult.value = null
  }
  if (props.functionName === '模型网格查询') {
    clearGrids()
    queryBounds.value = null
  }
}

function setPointFromMap(lon, lat, height) {
  // 模型网格查询暂不支持地图点选
}

function setViewBounds(bounds) {
  queryBounds.value = bounds
}

defineExpose({ resetForm, setPointFromMap, setViewBounds })

// ==================== 模型网格化提交 ====================
async function submitOsgbGrid() {
  osgbError.value = ''
  osgbResult.value = null
  osgbLoading.value = true

  try {
    const payload = {
      inputFolder: String(osgbForm.inputFolder || '').trim(),
      format: osgbForm.format,
      source: osgbForm.source,
      level: Number(osgbForm.level),
    }
    if (!payload.inputFolder) throw new Error('请先填写模型文件目录')
    if (Number.isNaN(payload.level)) throw new Error('请先填写网格层级 level（0-21）')

    const resp = await fetch('/api/multiSource/triangleGrid/modelToGridJson', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
    })

    if (!resp.ok) throw new Error(await errorMessage(resp, `请求失败，状态码 ${resp.status}`))

    const data = await resp.json()
    osgbResult.value = data
  } catch (err) {
    osgbError.value = err?.message || '请求失败，请稍后重试'
  } finally {
    osgbLoading.value = false
  }
}

// ==================== OSGB 网格化聚合入库提交 ====================
async function submitAggregation() {
  aggregationError.value = ''
  aggregationResult.value = null
  aggregationLoading.value = true

  try {
    if (!aggregationForm.osgbFolder || !aggregationForm.osgbFolder.trim()) {
      throw new Error('请先填写 OSGB 文件目录')
    }
    if (!aggregationForm.level || aggregationForm.level < 0) {
      throw new Error('请输入有效的网格层级')
    }

    const payload = {
      osgbFolder: String(aggregationForm.osgbFolder || '').trim(),
      source: aggregationForm.source,
      format: aggregationForm.format,
      level: Number(aggregationForm.level),
      minLevel: Number(aggregationForm.minLevel) || 0,
    }

    console.log('[osgb网格化聚合入库] 发送 payload:', payload)

    const resp = await fetch('/api/multiSource/triangleGrid/osgbToGridAggregation', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
    })

    if (!resp.ok) {
      throw new Error(await errorMessage(resp, `请求失败，状态码 ${resp.status}`))
    }

    const data = await resp.json()
    console.log('[osgb网格化聚合入库] 原始返回:', data)
    aggregationResult.value = data
  } catch (err) {
    console.error('[osgb网格化聚合入库] 请求错误:', err)
    aggregationError.value = err?.message || '请求失败，请稍后重试'
  } finally {
    aggregationLoading.value = false
  }
}

// ==================== 模型网格查询提交 ====================
async function submitTriangleGridQuery() {
  cancelModelGridRequest()
  originalGridDisplay.value = null
  gridsData.value = []
  modelAggregationError.value = ''
  aggregatedCellCount.value = null
  triangleGridError.value = ''
  triangleGridResult.value = null
  queryStats.value = null

  if (!triangleGridForm.level || triangleGridForm.level < 0) {
    triangleGridError.value = '请输入有效的层级'
    return
  }

  queryBounds.value = null
  emit('get-view-bounds')
  if (!queryBounds.value) {
    triangleGridError.value = '无法获取当前地图视野范围'
    return
  }

  triangleGridLoading.value = true
  const request = new AbortController()
  modelGridRequest = request

  try {
    const payload = {
      level: Number(triangleGridForm.level),
      source: triangleGridForm.source,
      minLon: queryBounds.value.west,
      maxLon: queryBounds.value.east,
      minLat: queryBounds.value.south,
      maxLat: queryBounds.value.north,
    }

    const sourceConfig = getModelGridSource(payload.source)
    console.log('[模型网格查询] 发送 payload:', payload)

    const t0 = performance.now()
    const resp = await fetch('/api/multiSource/triangleGrid/queryOsgbGrid', {
      signal: request.signal,
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
    })

    if (!resp.ok) {
      throw new Error(await errorMessage(resp, `请求失败，状态码 ${resp.status}`))
    }

    const data = await resp.json()
    if (modelGridRequest !== request) return
    const runtime = performance.now() - t0
    console.log('[模型网格查询] 原始返回:', data)
    if (data?.status === 'error') throw new Error(data.message || '模型网格查询失败')
    triangleGridResult.value = data

    // 解析返回数据
    let parsedCount = 0
    if (data?.data) {
      if (Array.isArray(data.data)) {
        console.log('[模型网格查询] data.data 是数组，长度:', data.data.length)
        console.log('[模型网格查询] 第一个元素:', JSON.stringify(data.data[0]))
        gridsData.value = data.data
        parsedCount = data.data.length
      } else if (typeof data.data === 'object') {
        console.log('[模型网格查询] data.data 是对象，keys:', Object.keys(data.data))
        gridsData.value = data.data.grids || data.data.cells || data.data.features || data.data.items || []
        parsedCount = gridsData.value.length
      }
    } else {
      console.log('[模型网格查询] data.data 为空或不存在，尝试从其他字段解析')
      if (Array.isArray(data.grids)) {
        gridsData.value = data.grids
        parsedCount = gridsData.value.length
      } else if (Array.isArray(data.cells)) {
        gridsData.value = data.cells
        parsedCount = gridsData.value.length
      } else if (Array.isArray(data.features)) {
        gridsData.value = data.features
        parsedCount = gridsData.value.length
      } else if (Array.isArray(data.items)) {
        gridsData.value = data.items
        parsedCount = gridsData.value.length
      }
    }

    console.log('[模型网格查询] 最终解析的 gridsData 长度:', parsedCount)

    if (!Array.isArray(gridsData.value)) throw new Error('模型网格响应格式不正确')
    queryStats.value = {
      total: Number(data?.data?.count ?? parsedCount),
      status: data?.status || 'unknown',
      sourceLabel: sourceConfig.label,
      dataSource: data?.data?.data_source || data?.data_source || '',
      hasMore: data?.data?.hasMore === true,
    }

    // 首次查询始终直接渲染原始格元，只有点击聚合按钮才请求聚合接口。
    const cells = modelGridCells(gridsData.value, sourceConfig, payload.level)
    originalGridDisplay.value = {
      cells,
      level: payload.level,
      runtime,
      modelSource: sourceConfig.value,
      modelSourceLabel: sourceConfig.label,
      legendTitle: `${sourceConfig.label}网格`,
    }
    emit('showGrid', originalGridDisplay.value)
  } catch (err) {
    if (modelGridRequest !== request || err?.name === 'AbortError') return
    console.error('[模型网格查询] 请求错误:', err)
    triangleGridError.value = err?.message || '请求失败，请稍后重试'
  } finally {
    if (modelGridRequest === request) {
      modelGridRequest = null
      triangleGridLoading.value = false
    }
  }
}

function modelGridCells(cells, sourceConfig, fallbackLevel) {
  return cells.map(cell => ({
    ...cell,
    code: cell.code ?? cell.gridCode ?? cell.grid_code,
    level: Number(cell.level ?? fallbackLevel),
    bounds: cell.bounds || {
      north: cell.maxlat,
      south: cell.minlat,
      east: cell.maxlon,
      west: cell.minlon,
      top: cell.top ?? cell.center?.[2] ?? 0,
      bottom: cell.bottom ?? 0,
    },
    color: sourceConfig.color,
    modelSource: sourceConfig.value,
    modelSourceLabel: sourceConfig.label,
  }))
}

async function aggregateQueriedGrids() {
  const original = originalGridDisplay.value
  if (!original?.cells.length || triangleGridLoading.value || modelAggregationLoading.value) return
  modelAggregationError.value = ''
  if (original.cells.length > maxAggregationCodes) {
    modelAggregationError.value = '本次结果超过 10 万个网格，请缩小地图范围后重新查询再聚合'
    return
  }
  const gridCodes = original.cells.map(cell => cell.code)
  if (gridCodes.some(code => typeof code !== 'string' || !/^[0-7]{1,21}$/.test(code))) {
    modelAggregationError.value = '查询结果含无效的局部三维网格编码，请重新查询'
    return
  }

  const minLevel = Number(modelAggregationMinLevel.value)
  if (!Number.isInteger(minLevel) || minLevel < 1 || minLevel > 21 ||
      gridCodes.some(code => code.length < minLevel)) {
    modelAggregationError.value = '最小聚合层级必须为 1-21 的整数，且不能大于输入网格的最粗层级'
    return
  }

  const request = new AbortController()
  modelGridRequest = request
  modelAggregationLoading.value = true
  try {
    const t0 = performance.now()
    const resp = await fetch('/api/multiSource/basicGrid/aggregateGrids', {
      signal: request.signal,
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ gridCodes, minLevel, experimentalMixedResolution: true }),
    })
    if (!resp.ok) throw new Error(await errorMessage(resp, `聚合失败，状态码 ${resp.status}`))
    const data = await resp.json()
    if (modelGridRequest !== request) return
    if (data?.status !== 'success') throw new Error(data?.message || '网格聚合失败')
    const cells = data?.data?.cells
    if (!Array.isArray(cells) || !cells.length || cells.some(cell =>
      typeof cell?.code !== 'string' || !/^[0-7]{1,21}$/.test(cell.code) ||
      cell.level !== cell.code.length || cell.level < minLevel ||
      ![cell.minlon, cell.maxlon, cell.minlat, cell.maxlat, cell.bottom, cell.top].every(Number.isFinite) ||
      cell.minlon >= cell.maxlon || cell.minlat >= cell.maxlat || cell.bottom >= cell.top)) {
      throw new Error('聚合网格响应缺少有效的编码、层级或几何信息')
    }
    // 每个格元沿用接口返回的实际层级，不能套用原查询的统一层级。
    emit('showGrid', {
      ...original,
      cells: modelGridCells(cells, getModelGridSource(original.modelSource)),
      level: undefined,
      runtime: performance.now() - t0,
      legendTitle: `${original.modelSourceLabel}聚合网格`,
    })
    aggregatedCellCount.value = cells.length
  } catch (err) {
    if (modelGridRequest !== request || err?.name === 'AbortError') return
    modelAggregationError.value = err?.message || '网格聚合失败，请稍后重试'
  } finally {
    if (modelGridRequest === request) {
      modelGridRequest = null
      modelAggregationLoading.value = false
    }
  }
}

function restoreOriginalGrids() {
  cancelModelGridRequest()
  if (originalGridDisplay.value) emit('showGrid', originalGridDisplay.value)
  aggregatedCellCount.value = null
  modelAggregationError.value = ''
}

function clearGrids() {
  cancelModelGridRequest()
  emit('showGrid', { cells: [] })
  triangleGridResult.value = null
  triangleGridError.value = ''
  queryStats.value = null
  gridsData.value = []
  originalGridDisplay.value = null
  modelAggregationError.value = ''
  aggregatedCellCount.value = null
}
</script>

<template>
  <div class="tilt-photogrammetry">
    <!-- ==================== 模型网格化（直接入库） ==================== -->
    <template v-if="functionName === '模型网格化（直接入库）'">
      <!-- 模型目录 -->
      <div class="form-group">
        <div class="group-title">模型目录</div>
        <input
          v-model="osgbForm.inputFolder"
          type="text"
          class="full-input"
          placeholder="/app/data/osgbData 或 /app/data/lod13_3dtiles"
        >
      </div>

      <div class="form-group">
        <div class="group-title">输入格式</div>
        <select v-model="osgbForm.format" class="level-select full-input">
          <option value="osgb">OSGB</option>
          <option value="3dtiles">3D Tiles</option>
          <option value="auto">自动识别</option>
        </select>
      </div>

      <div class="form-group">
        <div class="group-title">业务来源</div>
        <select v-model="osgbForm.source" class="level-select full-input">
          <option v-for="source in MODEL_GRID_SOURCES" :key="source.value" :value="source.value">{{ source.label }}</option>
        </select>
      </div>

      <!-- 层级 -->
      <div class="form-group">
        <div class="group-title">网格层级</div>
        <select
          class="level-select full-input"
          :value="osgbForm.level"
          @change="onOsgbLevelSelect"
        >
          <option
            v-for="opt in osgbLevelOptions"
            :key="opt.value"
            :value="opt.value"
          >{{ opt.label }}</option>
        </select>
      </div>

      <!-- 操作按钮 -->
      <div class="btn-row">
        <button class="btn-query" @click="submitOsgbGrid" :disabled="osgbLoading">
          <span>{{ osgbLoading ? '网格化中...' : '开始网格化' }}</span>
        </button>
      </div>

      <!-- 错误提示 -->
      <div v-if="osgbError" class="error-box">{{ osgbError }}</div>

      <!-- 查询结果 -->
      <div v-if="osgbResult" class="result-box">
        <div class="result-row">
          <span class="result-label">处理状态</span>
          <span class="result-status" :class="osgbResult.status">
            {{ osgbResult.status === 'success' ? '成功' : osgbResult.status }}
          </span>
        </div>
        <div v-if="osgbResult.data?.total_triangles_processed !== undefined" class="result-row">
          <span class="result-label">三角形数</span>
          <span class="result-num">{{ osgbResult.data.total_triangles_processed }}</span>
        </div>
        <div v-if="osgbResult.data?.total_grid_count !== undefined" class="result-row">
          <span class="result-label">网格总数</span>
          <span class="result-num">{{ osgbResult.data.total_grid_count }}</span>
        </div>
      </div>
    </template>

    <!-- ==================== osgb网格化聚合入库 ==================== -->
    <template v-if="functionName === 'osgb网格化聚合入库'">
      <div class="form-group">
        <div class="group-title">业务来源</div>
        <select v-model="aggregationForm.source" class="level-select full-input">
          <option v-for="source in MODEL_GRID_SOURCES" :key="source.value" :value="source.value">{{ source.label }}</option>
        </select>
      </div>
      <div class="form-group">
        <div class="group-title">输入格式</div>
        <select v-model="aggregationForm.format" class="level-select full-input">
          <option value="auto">自动识别</option>
          <option value="3dtiles">3D Tiles</option>
          <option value="osgb">OSGB</option>
        </select>
      </div>
      <!-- OSGB目录 -->
      <div class="form-group">
        <div class="group-title">OSGB目录</div>
        <input
          v-model="aggregationForm.osgbFolder"
          type="text"
          class="full-input"
          placeholder="/app/data/osgbData"
        >
      </div>

      <!-- 网格层级 -->
      <div class="form-group">
        <div class="group-title">网格层级</div>
        <select
          class="level-select full-input"
          :value="aggregationForm.level"
          @change="onAggregationLevelSelect"
        >
          <option
            v-for="opt in aggregationLevelOptions"
            :key="opt.value"
            :value="opt.value"
          >{{ opt.label }}</option>
        </select>
      </div>

      <!-- 最小层级 -->
      <div class="form-group">
        <div class="group-title">最小层级</div>
        <select
          class="level-select full-input"
          :value="aggregationForm.minLevel"
          @change="onAggregationMinLevelSelect"
        >
          <option
            v-for="opt in minLevelOptions"
            :key="opt.value"
            :value="opt.value"
          >{{ opt.label }}</option>
        </select>
      </div>

      <!-- 操作按钮 -->
      <div class="btn-row">
        <button class="btn-query" @click="submitAggregation" :disabled="aggregationLoading">
          <span>{{ aggregationLoading ? '聚合入库中...' : '开始聚合入库' }}</span>
        </button>
      </div>

      <!-- 错误提示 -->
      <div v-if="aggregationError" class="error-box">{{ aggregationError }}</div>

      <!-- 聚合入库结果统计 -->
      <div v-if="aggregationResult" class="result-box">
        <div class="result-row">
          <span class="result-label">处理状态</span>
          <span class="result-status" :class="aggregationResult.status">
            {{ aggregationResult.status === 'success' ? '成功' : aggregationResult.status }}
          </span>
        </div>
        <div v-if="aggregationResult.data?.total_triangles_processed !== undefined" class="result-row">
          <span class="result-label">三角形数</span>
          <span class="result-num">{{ aggregationResult.data.total_triangles_processed }}</span>
        </div>
        <div v-if="aggregationResult.data?.total_grid_count_before !== undefined" class="result-row">
          <span class="result-label">聚合前网格</span>
          <span class="result-num">{{ aggregationResult.data.total_grid_count_before }}</span>
        </div>
        <div v-if="aggregationResult.data?.total_grid_count_after !== undefined" class="result-row">
          <span class="result-label">聚合后网格</span>
          <span class="result-num">{{ aggregationResult.data.total_grid_count_after }}</span>
        </div>
      </div>

      <!-- 聚合效果说明 -->
      <div v-if="aggregationResult?.data?.total_grid_count_before && aggregationResult?.data?.total_grid_count_after" class="aggregation-effect">
        <div class="effect-title">聚合效果</div>
        <div class="effect-detail">
          网格从 <strong>{{ aggregationResult.data.total_grid_count_before }}</strong> 减少到
          <strong>{{ aggregationResult.data.total_grid_count_after }}</strong>，
          减少 <strong>{{ aggregationResult.data.total_grid_count_before - aggregationResult.data.total_grid_count_after }}</strong> 个
          （约 {{ Math.round((1 - aggregationResult.data.total_grid_count_after / aggregationResult.data.total_grid_count_before) * 100) }}%）
        </div>
      </div>
    </template>

    <!-- ==================== 模型网格查询 ==================== -->
    <template v-if="functionName === '模型网格查询'">
      <!-- 数据来源 -->
      <div class="form-group">
        <div class="group-title">数据来源</div>
        <select v-model="triangleGridForm.source" class="level-select full-input" @change="onModelSourceChange">
          <option v-for="source in MODEL_GRID_SOURCES" :key="source.value" :value="source.value">{{ source.label }}（{{ source.value }}）</option>
        </select>
      </div>

      <!-- 层级 -->
      <div class="form-group">
        <div class="group-title">网格层级</div>
        <select
          class="level-select full-input"
          :value="triangleGridForm.level"
          @change="onLevelQuickSelect"
        >
          <option
            v-for="opt in levelOptions"
            :key="opt.value"
            :value="opt.value"
          >{{ opt.label }}</option>
        </select>
      </div>

      <!-- 操作按钮 -->
      <div class="btn-row">
        <button class="btn-query" @click="submitTriangleGridQuery" :disabled="triangleGridLoading">
          <span>{{ triangleGridLoading ? '查询中...' : '开始查询' }}</span>
        </button>
        <button class="btn-clear" @click="clearGrids" :disabled="!triangleGridResult">
          <span>清除结果</span>
        </button>
      </div>

      <div class="form-group">
        <label class="group-title" for="model-aggregation-min-level">最小聚合层级</label>
        <input id="model-aggregation-min-level" v-model.number="modelAggregationMinLevel" type="number" min="1" max="21" step="1"
          class="full-input" :disabled="triangleGridLoading || modelAggregationLoading || aggregatedCellCount !== null">
        <div>默认 1；完整兄弟网格持续合并，达到此层级或无法合并时停止。</div>
      </div>

      <div class="btn-row">
        <button class="btn-query" @click="aggregateQueriedGrids"
          :disabled="!originalGridDisplay?.cells.length || triangleGridLoading || modelAggregationLoading || aggregatedCellCount !== null || originalGridDisplay.cells.length > maxAggregationCodes">
          <span>{{ modelAggregationLoading ? '聚合中...' : '聚合网格（试验）' }}</span>
        </button>
        <button v-if="aggregatedCellCount !== null" class="btn-query" @click="restoreOriginalGrids">
          恢复原始网格
        </button>
      </div>
      <div v-if="originalGridDisplay?.cells.length > maxAggregationCodes" class="query-warning">
        本次返回超过 10 万个网格，请缩小地图范围后重新查询再聚合。
      </div>

      <!-- 错误提示 -->
      <div v-if="triangleGridError" class="error-box">{{ triangleGridError }}</div>
      <div v-if="modelAggregationError" class="error-box">{{ modelAggregationError }}；当前网格显示保留。</div>

      <!-- 查询结果统计 -->
      <div v-if="queryStats" class="result-box">
        <div class="result-row">
          <span class="result-label">设施来源</span>
          <span class="result-status success">{{ queryStats.sourceLabel }}</span>
        </div>
        <div class="result-row">
          <span class="result-label">查询网格数量</span>
          <span class="result-num">{{ queryStats.total }}</span>
        </div>
        <div v-if="aggregatedCellCount !== null" class="result-row">
          <span class="result-label">聚合后显示数量</span>
          <span class="result-num">{{ aggregatedCellCount }}</span>
        </div>
        <div class="result-row">
          <span class="result-label">查询状态</span>
          <span class="result-status" :class="queryStats.status">
            {{ queryStats.status === 'success' ? '成功' : queryStats.status }}
          </span>
        </div>
        <div v-if="queryStats.dataSource" class="result-row">
          <span class="result-label">查询存储</span>
          <span class="result-status success">{{ queryStats.dataSource === 'clickhouse' ? 'ClickHouse' : queryStats.dataSource }}</span>
        </div>
        <div v-if="queryStats.hasMore" class="query-warning">
          当前视野命中数量超过单次返回上限，仅渲染和聚合本次返回的网格，请缩小地图范围后重试。
        </div>
      </div>

      <!-- 无数据提示 -->
      <div v-if="triangleGridResult?.data && gridsData.length === 0" class="empty-box">
        未查询到网格数据
      </div>
    </template>
  </div>
</template>

<style scoped>
.tilt-photogrammetry {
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

.full-input {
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

.full-input::placeholder {
  color: #999;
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
  gap: 8px;
  padding: 8px;
  border: 1px solid #ddd;
  background: #f9f9f9;
  border-radius: 8px;
}

.result-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.result-label {
  font-size: 14px;
  color: #64748b;
}

.result-num {
  font-size: 16px;
  font-weight: 600;
  color: #334155;
}

.result-status {
  font-size: 14px;
  font-weight: 600;
}

.result-status.success {
  color: #060;
}

.query-warning {
  padding: 8px 10px;
  border-radius: 6px;
  background: #fff7ed;
  color: #c2410c;
  font-size: 13px;
  line-height: 1.5;
}

.result-status:not(.success) {
  color: #c00;
}

/* 聚合效果说明 */
.aggregation-effect {
  margin-top: 10px;
  padding: 12px;
  border: 1px solid #bbf7d0;
  border-radius: 8px;
  background: #f0fdf4;
}

.effect-title {
  font-size: 14px;
  font-weight: 600;
  color: #166534;
  margin-bottom: 6px;
}

.effect-detail {
  font-size: 13px;
  color: #334155;
  line-height: 1.5;
}

.effect-detail strong {
  color: #166534;
  font-weight: 600;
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

/* 层级下拉选择 */
.level-select {
  width: 100%;
  height: 34px;
  padding: 0 10px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: #fff;
  color: #334155;
  font-size: 14px;
  cursor: pointer;
  box-sizing: border-box;
}

.level-select:focus {
  outline: none;
  border-color: #5b9fd4;
  box-shadow: 0 0 0 2px rgba(91, 159, 212, 0.2);
}
</style>
