# CRM-332 UI Diff: NeraConnect vs CRM Implementation

## 差異對比截圖說明

比對來源：
- **設計稿**：NeraConnect.html（Chrome tab 487981581）
- **CRM 實作**：http://localhost:5173/reports/concurrent-customer-load-report（tab 487981677）

---

## 發現的差異清單

### 差異 1 — Heatmap 日期欄 format 錯誤（高優先）

| | 設計稿 | CRM 實作 |
|---|---|---|
| 欄位標題 | `07 Jun` `08 Jun` ... | `2026/6/9` `2026/6/10` ... |

**根因**：`ConcurrentHeatmap.vue` 的 `heatmapColumns` 用 `timestampUtil.format(d.timestamp, 'DD/MM')`，但 timestampUtil 格式字串不支援 `DD/MM`，導致輸出為原始格式。

**修正檔案**：`src/views/concurrentCustomerLoadReport/components/ConcurrentHeatmap.vue`

**修正方式**：改用原生 JS 日期格式化：
```javascript
const formatDayHeader = (ts) => {
  const d = new Date(ts)
  return d.toLocaleDateString('en-GB', { day: '2-digit', month: 'short' })
  // → "07 Jun"
}
```

---

### 差異 2 — Context line 日期格式與分隔符（中優先）

| | 設計稿 | CRM 實作 |
|---|---|---|
| 格式 | `Hana Tanaka · 7 days · 07 Jun '26 – 13 Jun '26` | `Hana Tanaka · 8 days · 2026/6/9 → 2026/6/15` |
| 分隔符 | en dash `–` | 箭頭 `→` |

**根因**：`index.vue` 的 `formattedDateRange` computed 使用 `timestampUtil.format()` 格式字串不正確，且分隔符用 `→`。

**修正檔案**：`src/views/concurrentCustomerLoadReport/index.vue`

**修正方式**：
```javascript
const formatContextDate = (ts) => {
  const d = new Date(ts)
  const day = String(d.getDate()).padStart(2, '0')
  const month = d.toLocaleString('en', { month: 'short' })
  const year = String(d.getFullYear()).slice(-2)
  return `${day} ${month} '${year}`
  // → "07 Jun '26"
}

const formattedDateRange = computed(() => {
  if (!dateRange.value?.[0] || !dateRange.value?.[1]) return ''
  return `${formatContextDate(dateRange.value[0])} – ${formatContextDate(dateRange.value[1])}`
})
```

---

### 差異 3 — Filter bar：All Channels 換行到第二行（中優先）

| | 設計稿 | CRM 實作 |
|---|---|---|
| 排列 | 全部 5 個 filter 在同一行 | All Channels 換行到第二行 |

**根因**：SearchBar 預設 `cols=4`，只放 4 個欄位，第 5 個（All Channels）換行。

**修正檔案**：`src/views/concurrentCustomerLoadReport/index.vue`

**修正方式**：在 `<search-bar>` 加上 `:cols="5"`：
```html
<search-bar :cols="5" @search="handleSearch" @reset="handleReset">
```

---

### 差異 4 — Export CSV 按鈕樣式（低優先）

| | 設計稿 | CRM 實作 |
|---|---|---|
| 樣式 | 明顯 outlined 邊框，圓角矩形 `↓ Export CSV` | secondary 樣式，無明顯邊框 |

**修正檔案**：`src/views/concurrentCustomerLoadReport/components/ConcurrentHeatmap.vue`

**修正方式**：
```html
<n-button size="small" tertiary @click="handleExportCSV">
  ↓ {{ t('Export CSV') }}
</n-button>
```

---

### 差異 5 — Agent pills 順序（低優先，mock data 問題）

| | 設計稿 | CRM 實作 |
|---|---|---|
| 排序 | John Doe 第一，Hana Tanaka 在中間 | Hana Tanaka 第一 |

**根因**：`mock.js` 中 Hana Tanaka 是第一筆（agentId: 1）。

**修正檔案**：`src/views/concurrentCustomerLoadReport/mock.js`

**修正方式**：調整 `AGENT_PROFILES` 陣列順序，把 John Doe 排第一，Hana Tanaka 排第六。

---

## 不需修改（已對齊設計稿）

- Agent pills active 狀態（橙色邊框 + 橙色文字）✓
- AgentFocusSection 結構（pills + selected agent card + dashed divider）✓
- 3 Stats cards（數值、icon 顏色、label、sub-label）✓
- Heatmap 色彩梯度（深紫藍漸層 #2c2774 → #eff3f8）✓
- 色彩 legend "0 ... 16+ at once" ✓
- Shift info 行（Night shift · 22:00–07:00 · per-agent capacity 8 ...）✓
- Info box 說明文字位置與樣式 ✓
- 側邊欄「Concurrent Customer Load per Agent」選單項目 ✓

---

## 修正檔案清單

| 優先 | 檔案 | 修改內容 |
|------|------|---------|
| 高 | `components/ConcurrentHeatmap.vue` | heatmapColumns 日期 format |
| 中 | `index.vue` | context line 日期格式 + en dash、`:cols="5"` |
| 低 | `components/ConcurrentHeatmap.vue` | Export CSV 按鈕 tertiary 樣式 |
| 低 | `mock.js` | Agent 順序調整 |

---

## 驗證步驟

1. Heatmap 欄位顯示 "09 Jun"、"10 Jun" 格式
2. Context line 顯示 "07 Jun '26 – 13 Jun '26"（en dash）
3. Filter bar 全部 5 個 filter 排在同一行
4. Export CSV 按鈕有明顯外框
5. Agent pills 中 John Doe 排第一
