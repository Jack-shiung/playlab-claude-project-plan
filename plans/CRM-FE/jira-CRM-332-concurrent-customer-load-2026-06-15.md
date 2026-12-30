# CRM-332: Concurrent Customer Load per Agent Report

## Context
實作「每位 Agent 的並發客戶負載報表」頁面（Concurrent Customer Load per Agent）。  
此報表讓 Manager 了解每位客服在每小時內同時處理的最多客戶數，以熱力圖（Heatmap）形式呈現，並支援切換不同 Agent 查看各自數據。  
設計稿來源：NeraConnect.html（Chrome 設計稿）

---

## 設計稿解析（UI Structure）

```
1. Filter Bar（共用 SearchBar pattern）
   - All Merchants | All Teams | All Agents | Date Range | All Channels
   - Search（primary）+ Reset 按鈕

2. 搜尋後顯示——上下結構：
   ┌─ [selected agent name] · N days · 07 Jun '26 – 13 Jun '26 ─────────────┐
   │ ℹ️ How it's measured. Concurrent load = ... [bilingual info box]         │
   └──────────────────────────────────────────────────────────────────────────┘

3. AGENT IN FOCUS — CLICK TO SWITCH (14)
   [JD John Doe] [SS Sarah Smith] ... [HT Hana Tanaka ✓] ... [OM Olivia Martin]
   +4 more — use the Agent filter to narrow

4. Selected Agent Card
   [🔴 HT] Hana Tanaka
         A166  [GoldPlay] [BBY] [Live Chat A] [Live Chat B]

5. 3 Stats Cards（並排）
   ┌ 📊 16         ┐ ┌ 👤 6.3          ┐ ┌ 🕐 24            ┐
   │ PEAK CONCURRENT│ │ BUSY-HOUR AVERAGE│ │ HOURS AT CAPACITY│
   │ most customers │ │ mean while online│ │ ≥7 concurrent    │
   └ at once       ┘ └                 ┘ └ cap 8             ┘

6. Heatmap Card: "Concurrent customers — by hour & day"  [Export CSV]
   Shift: Night shift · 22:00–07:00 · per-agent capacity 8 · peak 16
   [HeartMap heatmap: Y = 24 hours, X = dates]
   Legend: 0 ░░▒▒▓▓██ 16+ at once
```

---

## 實作檔案清單

### 新建檔案
```
src/components/base/HeartMap.vue                            # 從 hourlyChatsReport 移出成共用元件

src/views/concurrentCustomerLoadReport/
├── index.vue                          # 主頁面
└── components/
    ├── AgentFocusSection.vue          # Agent pills switcher + selected agent card
    └── ConcurrentHeatmap.vue          # Heatmap wrapper（shift info + HeartMap + legend）
```

### 修改檔案
```
src/views/hourlyChatsReport/index.vue                      # 更新 HeartMap import 路徑
src/api/report.js                                          # 新增 API method
src/router/index.js                                        # 新增 route entry
```

---

## 詳細實作說明

### 0. 移動 `HeartMap.vue` 至共用位置

將 `src/views/hourlyChatsReport/components/HeartMap.vue` **複製**到：
- **新路徑：** `src/components/base/HeartMap.vue`

更新 `hourlyChatsReport/index.vue` 中的 import：
```javascript
// 舊
import HeartMap from './components/HeartMap.vue'
// 新
import HeartMap from '@/components/base/HeartMap.vue'
```

> `ColorLegend.vue`、`Card.vue`、`DailyTopThreeTable.vue` 仍保留在 hourlyChatsReport/components/，不需移動。

---

### 1. `src/api/report.js` — 新增 API method

在檔案末尾加入（仿照 `agentHourlyChats` 的 pattern）：

```javascript
export async function concurrentCustomerLoad(params) {
    return api.post(
        '/api/report/concurrentCustomerLoad/search',
        params,
        { baseURL: import.meta.env.VITE_BASE_JAVA_API }
    )
}
```

---

### 2. `src/router/index.js` — 新增 route

在 `reports` children 陣列最後一筆（transferPercentageReport）之後插入：

```javascript
{
    path: 'concurrent-customer-load-report',
    name: 'concurrentCustomerLoadReport',
    component: () => import('@/views/concurrentCustomerLoadReport/index.vue'),
    meta: {
        title: 'Concurrent Customer Load per Agent',
        roles: [ROLE_ID.MANAGER, ROLE_ID.SUPER_ADMIN],
        subKey: 'concurrentCustomerLoadReport'
    }
}
```

---

### 3. `index.vue` — 主頁面

**Template 結構：**
```html
<DataTable :show-dataTable="false" :show-pagination="false">
  <template #filters>
    <SearchBar @search="handleSearch" @reset="handleReset">
      <!-- merchant, team, agent (multi-select), date-range, channel -->
    </SearchBar>
  </template>
</DataTable>

<!-- Loading -->
<n-card v-show="loading"><n-spin /></n-card>

<!-- Ready to Search -->
<n-card v-show="!hasSearched && !loading">Ready to Search...</n-card>

<!-- Results -->
<template v-if="hasSearched && !loading && reportData.length">
  <div class="context-line">{{ focusedAgent.agentName }} · N days · date</div>

  <n-card class="info-box">
    ℹ️ <b>How it's measured.</b> Concurrent load = 每小時同時處理的最多客戶數...
  </n-card>

  <AgentFocusSection
    :agents="reportData"
    :selectedIndex="selectedAgentIndex"
    @select="handleAgentSelect"
  />

  <!-- 3 Stats -->
  <div class="grid grid-cols-3 gap-4">
    <n-card>📊 {{ focusedAgent.peakConcurrent }} PEAK CONCURRENT</n-card>
    <n-card>👤 {{ focusedAgent.busyHourAverage }} BUSY-HOUR AVERAGE</n-card>
    <n-card>🕐 {{ focusedAgent.hoursAtCapacity }} HOURS AT CAPACITY</n-card>
  </div>

  <ConcurrentHeatmap :agent="focusedAgent" />
</template>

<!-- No Data -->
<n-card v-show="hasSearched && !loading && !reportData.length">No Data Found</n-card>
```

**Script 關鍵 state：**
```javascript
const hasSearched = ref(false)
const loading = ref(false)
const reportData = ref([])           // array of agents from API
const selectedAgentIndex = ref(0)
const focusedAgent = computed(() => reportData.value[selectedAgentIndex.value])

const handleAgentSelect = (index) => { selectedAgentIndex.value = index }

const handleSearch = async () => {
  loading.value = true
  hasSearched.value = true
  selectedAgentIndex.value = 0
  try {
    const res = await concurrentCustomerLoad({ merchantCodes, teamIds, agentIds, startDate, endDate, channelTypes })
    reportData.value = res.data.agents
  } catch (e) {
    reportData.value = []
  } finally { loading.value = false }
}

const handleReset = () => {
  // reset all filters + clear results
  reportData.value = []
  hasSearched.value = false
  selectedAgentIndex.value = 0
}
```

---

### 4. `AgentFocusSection.vue`

Props: `agents: Array`, `selectedIndex: Number`  
Emit: `select(index)`

**Template 邏輯：**
```html
<!-- Header -->
<div>AGENT IN FOCUS — CLICK TO SWITCH ({{ agents.length }})</div>

<!-- Pills（最多顯示 10 個，其餘顯示 overflow 文字） -->
<div class="pills-row">
  <div
    v-for="(agent, i) in visibleAgents" :key="agent.agentId"
    class="agent-pill"
    :class="{ active: i === selectedIndex }"
    @click="emit('select', i)"
  >
    <span class="avatar" :style="{ backgroundColor: getAvatarColor(agent.agentName) }">
      {{ getInitial(agent.agentName) }}
    </span>
    <span>{{ agent.agentName }}</span>
  </div>
  <span v-if="hiddenCount > 0" class="overflow-text">
    +{{ hiddenCount }} more — use the Agent filter to narrow
  </span>
</div>

<!-- Selected agent card -->
<div class="agent-card">
  <div class="avatar large" :style="{ backgroundColor: getAvatarColor(agents[selectedIndex].agentName) }">
    {{ getInitial(agents[selectedIndex].agentName) }}
  </div>
  <div>
    <div class="name">{{ agents[selectedIndex].agentName }}</div>
    <div class="meta">
      {{ agents[selectedIndex].agentCode }}
      <n-tag v-for="m in agents[selectedIndex].merchants" type="warning" size="small">{{ m }}</n-tag>
      <n-tag v-for="c in agents[selectedIndex].channels" size="small">{{ c }}</n-tag>
    </div>
  </div>
</div>
```

**Script：**
```javascript
const MAX_VISIBLE = 10
const visibleAgents = computed(() => props.agents.slice(0, MAX_VISIBLE))
const hiddenCount = computed(() => Math.max(0, props.agents.length - MAX_VISIBLE))
const { getInitial, getAvatarColor } = useAvatar()
```

**Reuse:** `useAvatar` from `@/composables/useAvatar.js`

---

### 5. `ConcurrentHeatmap.vue`

Props: `agent: Object`

**Template：**
```html
<n-card>
  <template #header>
    <div class="flex justify-between">
      <span>📊 Concurrent customers — by hour & day</span>
      <n-button @click="handleExportCSV">↓ Export CSV</n-button>
    </div>
  </template>

  <!-- Shift info -->
  <div class="shift-info">
    Shift:
    <span class="highlight">{{ agent.shiftName }} · {{ agent.shiftStart }}–{{ agent.shiftEnd }}</span>
    · per-agent capacity
    <span class="highlight">{{ agent.agentCapacity }}</span> concurrent
    · peak this period
    <span class="highlight">{{ agent.peakThisPeriod }}</span>
  </div>

  <!-- Heatmap -->
  <HeartMap
    :tableData="heatmapTableData"
    :columns="heatmapColumns"
    :maxValue="agent.peakThisPeriod"
    darkColor="#2c2774"
    lightColor="#eff3f8"
  />

  <!-- Color legend -->
  <div class="legend-row">
    <span>0</span>
    <div class="legend-cells">
      <div v-for="i in 8" :key="i" class="legend-cell" :style="legendCellStyle(i, 8)" />
    </div>
    <span>{{ agent.peakThisPeriod }}+ at once</span>
  </div>
</n-card>
```

**Import:** `HeartMap` from `@/components/base/HeartMap.vue`

**Data transformation（同 hourlyChatsReport pattern）：**
```javascript
const hourMap = { 0: '12:00 am', 1: '1:00 am', ..., 23: '11:00 pm' }

const heatmapTableData = computed(() => {
  if (!props.agent?.dailyData?.length) return []
  return props.agent.dailyData.reduce((arr, dayData) => {
    if (!arr.length) {
      return dayData.hourlyData.map(e => ({
        time: hourMap[new Date(e.hourStart).getHours()],
        [dayData.timestamp]: e.concurrentCount,
      }))
    }
    dayData.hourlyData.forEach((e, index) => {
      arr[index][dayData.timestamp] = e.concurrentCount
    })
    return arr
  }, [])
})

const heatmapColumns = computed(() => {
  if (!props.agent?.dailyData?.length) return []
  return [
    { key: 'time', title: '', align: 'right', width: 100, fixed: 'left' },
    ...props.agent.dailyData.map(d => ({
      key: d.timestamp,
      title: timestampUtil.format(d.timestamp, 'DD/MM'),
      align: 'center',
    }))
  ]
})
```

**Export CSV：**
```javascript
const handleExportCSV = () => {
  const data = [
    heatmapColumns.value.map(c => c.title),
    ...heatmapTableData.value.map(row => heatmapColumns.value.map(c => row[c.key] ?? ''))
  ]
  const ws = XLSX.utils.aoa_to_sheet(data)
  const wb = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(wb, ws, 'Concurrent Load')
  XLSX.writeFile(wb, `concurrent-load-${props.agent.agentName}.xlsx`)
}
```

---

## Expected API Response Shape

```javascript
// POST /api/report/concurrentCustomerLoad/search
{
  agents: [
    {
      agentId: 1,
      agentName: "Hana Tanaka",
      agentCode: "A166",
      merchants: ["GoldPlay", "BBY"],
      channels: ["Live Chat A", "Live Chat B"],
      peakConcurrent: 16,
      busyHourAverage: 6.3,
      hoursAtCapacity: 24,
      agentCapacity: 8,
      shiftName: "Night shift",
      shiftStart: "22:00",
      shiftEnd: "07:00",
      peakThisPeriod: 16,
      dailyData: [
        {
          timestamp: 1749225600000,
          hourlyData: [
            { hourStart: 1749225600000, concurrentCount: 5 },
            // ... 24 entries (one per hour)
          ]
        }
        // ... one entry per selected day
      ]
    }
    // ... more agents
  ]
}
```

> ⚠️ 若 API 結構與上述不同，需根據後端實際回傳調整 data transformation 邏輯。

---

## 可複用資源（Reuse Map）

| 元件/工具 | 路徑 | 用途 |
|-----------|------|------|
| `HeartMap.vue` | `@/components/base/HeartMap.vue`（移至共用） | 核心熱力圖 |
| `DataTable` | `@/components/base/dataTable.vue` | Filter bar 容器 |
| `SearchBar` | `@/components/searchBar/index.vue` | 篩選欄 |
| `useAvatar` | `@/composables/useAvatar.js` | Agent 頭像色彩/縮寫 |
| `DraggableScroll` | `@/components/base/draggableScroll.vue` | HeartMap 內部使用 |
| `timestampUtil` | `@/utils/timestamp` | 日期格式化 |
| `listMerchantDropdown` | `@/api/merchant` | Merchant 下拉 |
| `listTeamDropdown` | `@/api/team` | Team 下拉 |
| `listAgentDropdownByFilter` | `@/api/agent` | Agent 下拉 |
| `XLSX` | `xlsx` package | CSV export |

**Naive UI:** `n-card`, `n-select`, `n-date-picker`, `n-tag`, `n-spin`, `n-button`  
**Icons (@vicons/ionicons5):** `BarChartOutline` (peak), `PeopleOutline` (avg), `TimeOutline` (capacity)

---

## 驗證步驟

1. `npm run dev` 啟動開發伺服器
2. 側邊欄 Reports 確認出現「Concurrent Customer Load per Agent」選項
3. 搜尋後確認：info box、agent pills、stats cards、heatmap 皆正確顯示
4. 點擊 Agent pill 切換，確認 stats 和 heatmap 即時更新
5. 點擊 Export CSV，確認下載包含正確日期/時間/數值
6. `hourlyChatsReport` 頁面測試確認更新 import 後仍正常運作
