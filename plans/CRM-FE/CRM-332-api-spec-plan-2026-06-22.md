# CRM-333 API Spec Alignment — Concurrent Customer Load per Agent

## Context

後端（CRM-333, assignee: LK Lim）在 comment 中提供了正式 API spec（含 request/response 結構）。
當前 `mock.js` 是早期自定義結構，欄位命名與 response shape 與後端不符。
需對齊 spec 並更新 mock，讓前端可直接切換 API 時不需再改 component 邏輯。

---

## Real API Response Shape（來自 CRM-333 comment）

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "pagination": {
      "per_page": 2,
      "current_page": 0,
      "total_pages": 2,
      "total": 3
    },
    "totalDays": 2,
    "agents": [
      {
        "agentId": 101,
        "agentName": "Alice",
        "highestHourlyConcurrentCount": 5,
        "dailyData": [
          {
            "dayStart": 1748793600000,
            "hourlyData": [
              { "hourStart": 1748793600000, "concurrentCount": 0 }
            ]
          }
        ]
      }
    ]
  }
}
```

**Request params**: `{ page, size, merchantCodes, teamIds, agentIds, startDate, endDate, channelTypes }`

---

## 差異對照表

| 欄位 | 現有 mock | 真實 API | 動作 |
|------|----------|---------|------|
| response wrapper | `{ data: { agents } }` | `{ code, msg, data: { pagination, totalDays, agents } }` | 新增 |
| daily key | `timestamp` | `dayStart` | 改名 |
| 峰值 | `peakConcurrent` / `peakThisPeriod` | `highestHourlyConcurrentCount` | 改名 |
| `agentCode` | 有 | 無 | 移除 |
| `merchants` | 有 | 無 | 移除 |
| `channels` | 有 | 無 | 移除 |
| `busyHourAverage` | 有 | 無 | 前端自算 |
| `hoursAtCapacity` | 有 | 無 | 前端自算 |
| `agentCapacity` | 有 | 無 | 移除 |
| `shiftName/Start/End` | 有 | 無 | 移除 ConcurrentHeatmap shift info 行 |
| `pagination` | 無 | 有 | mock 支援，前端目前一次載全部 |
| `totalDays` | 前端算 | 後端提供 | 從 response 讀取 |

---

## 修改計畫

### 1. `mock.js` — 對齊 API response shape

- 移除的 agent 欄位：`agentCode`, `merchants`, `channels`, `busyHourAverage`, `hoursAtCapacity`, `agentCapacity`, `shiftName`, `shiftStart`, `shiftEnd`, `peakConcurrent`, `peakThisPeriod`
- 新增欄位：`highestHourlyConcurrentCount`（沿用原 `peakConcurrent` 數值）
- `dailyData` 每筆的 key 從 `timestamp` 改為 `dayStart`
- Response 包含 `code: "0"`, `msg: "success"`, `data.pagination`, `data.totalDays`
- 支援 `params.page`（default 0）與 `params.size`（default 20）分頁

### 2. `ConcurrentHeatmap.vue` — 欄位改名 + 移除 shift info

- `d.timestamp` → `d.dayStart`（`heatmapColumns` computed 中的 key）
- `agent.peakThisPeriod` → `agent.highestHourlyConcurrentCount`（`maxValue` prop 與 legend label）
- 移除 shift info 行整個 `<div v-if="hasData" class="shift-info">` block（欄位不再有值）

### 3. `index.vue` — response 解析 + stats 計算

- `handleSearch` 解析新增：`totalDays.value = res.data.totalDays ?? dayCount.value`
- `dayCount` computed 改為優先用 `totalDays` ref
- Stat card PEAK：`focusedAgent?.peakConcurrent` → `focusedAgent?.highestHourlyConcurrentCount`
- Stat card BUSY-HOUR AVERAGE 與 HOURS AT CAPACITY：改用 `focusedAgentStats` computed 從 `dailyData` 自算：

```javascript
const focusedAgentStats = computed(() => {
  const agent = focusedAgent.value
  if (!agent?.dailyData?.length) return { busyHourAverage: '—', hoursAtCapacity: '—', threshold: 1 }
  const allHours = agent.dailyData.flatMap(d => d.hourlyData)
  const busyHours = allHours.filter(h => h.concurrentCount > 0)
  const busyHourAverage = busyHours.length
    ? (busyHours.reduce((s, h) => s + h.concurrentCount, 0) / busyHours.length).toFixed(1)
    : '—'
  const threshold = Math.max(1, Math.ceil((agent.highestHourlyConcurrentCount ?? 8) * 0.75))
  const hoursAtCapacity = allHours.filter(h => h.concurrentCount >= threshold).length
  return { busyHourAverage, hoursAtCapacity, threshold }
})
```

- Stat card sub-label：移除 `agentCapacity` 參照，改為 `≥ {{ focusedAgentStats.threshold }} concurrent`

### 4. `AgentFocusSection.vue` — 移除不存在的欄位

- 移除 `<span class="agent-code">{{ focusedAgent.agentCode }}</span>`
- 移除 `merchants` 的 `n-tag` v-for loop
- 移除 `channels` 的 `n-tag` v-for loop
- `agent-meta` div 若無內容保留空 div 即可（不影響 layout）

---

## 修改檔案清單

| 檔案 | 修改內容 |
|------|---------|
| `src/views/concurrentCustomerLoadReport/mock.js` | 對齊 API response shape，改名欄位，加 pagination/totalDays |
| `src/views/concurrentCustomerLoadReport/components/ConcurrentHeatmap.vue` | `dayStart`, `highestHourlyConcurrentCount`, 移除 shift info |
| `src/views/concurrentCustomerLoadReport/index.vue` | totalDays ref, stats 前端自算, agentCapacity 移除 |
| `src/views/concurrentCustomerLoadReport/components/AgentFocusSection.vue` | 移除 agentCode / merchants / channels |

---

## 驗證步驟

1. Heatmap 欄位仍正確顯示（`dayStart` 替換後 key 對齊，渲染不斷）
2. Stats cards 三張都顯示數值（PEAK 來自 API 欄位，另兩張前端自算）
3. AgentFocusSection agent card 只顯示名字，無 code / tags（不報錯、不顯示 undefined）
4. Shift info 行不顯示
5. `console.log(res)` 印出 `{ code: "0", msg: "success", data: { pagination, totalDays, agents } }`
