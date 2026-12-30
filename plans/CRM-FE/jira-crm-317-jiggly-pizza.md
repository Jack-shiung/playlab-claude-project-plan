# CRM-317: Chat Satisfaction Report

## Context

新增「Chat Satisfaction」報表頁面，顯示客服滿意度統計。根據設計稿，頁面包含：
- 篩選列（Merchant / Team / Agent / 日期區間 / Channel）
- 搜尋前顯示 "Ready to Search" 空白狀態
- 搜尋後顯示：摘要說明列、資訊橫幅、滿意度概覽卡片（甜甜圈圖 + 3 stat box + 長條圖）、日期明細表格（含 Export CSV）、Top Agents 排行表

---

## 元件架構

```
src/views/chatSatisfactionReport/
├── index.vue                           # 主頁：篩選 + 資料載入 + 版面配置
└── components/
    ├── SatisfactionSummaryCard.vue     # 甜甜圈圖 + 3 stat box + 長條圖
    ├── SatisfactionBreakdownTable.vue  # 日期明細橫向表格 + Export CSV
    └── TopRatedAgentsTable.vue         # 排行代理人表格（排名徽章 + 進度條）
```

---

## 實作步驟

### Step 1：新增 API（1 個函式）

**`src/api/report.js`**：新增一個函式至現有檔案底部

```js
export async function chatSatisfactionSearch(params) {
    return api.post('api/report/chatSatisfaction/search', params,
        { baseURL: import.meta.env.VITE_BASE_JAVA_API })
}
```

Request params（依照其他報表慣例）：
```js
{ merchantCodes, teamIds, agentIds, startDate, endDate, channel }
```

Response 結構（依設計稿推斷）：
```js
{
  agentCount, startDate, endDate,
  summary: { avgSatisfactionRate, ratedGoodCount, ratedGoodRate,
             ratedBadCount, ratedBadRate, totalRatedCount },
  dailyData: [{ date, ratedGood, ratedBad }],   // 每日資料，用於長條圖
  topAgents: [{ rank, agentName, agentEmail, avatarUrl,
                ratedChats, ratedGood, ratedGoodRate,
                ratedBad, ratedBadRate, satisfactionRate }]
}
```

### Step 2：新增 Route

**`src/router/index.js`**：在 Reports children 陣列的 `online-hour` 之後新增

```js
{
    path: 'chat-satisfaction-report',
    name: 'ChatSatisfactionReport',
    component: () => import('@/views/chatSatisfactionReport/index.vue'),
    meta: {
        title: 'Chat Satisfaction',
        roles: [ROLE_ID.MANAGER, ROLE_ID.SUPER_ADMIN],
        subKey: 'ChatSatisfactionReport'
    }
}
```

Sidebar 為動態從 router 生成（`src/components/sidebar/index.vue`），不需另外設定。

### Step 3：`index.vue`（主頁）

**不使用 `useReport` composable**（該 composable 僅支援 merchant/team 二選一，無 agent 三聯下拉）

依循 `agentKpiReport` 的篩選模式：
- 引入 `listMerchantDropdown`、`listTeamDropdown`、`listAgentDropdownByFilter` API
- Merchant 變更 → 重新載入 Team 選單 → 清空 Agent
- Team 變更 → 重新載入 Agent 選單
- 日期預設：最近 7 天（startOf(-6 days) ~ endOf(today)）
- 使用 `SearchBar` 元件包裹所有篩選項目
- Search 啟用條件：date range 必填，其他選填（"All" 代表不篩選）

**版面（搜尋後）：**
1. 摘要列：`{agentCount} agents · {dayCount} days · {startDate} – {endDate}`
2. `AppAlert` (type='info') 說明 "How it's measured"
3. `SatisfactionSummaryCard`
4. `SatisfactionBreakdownTable`
5. `TopRatedAgentsTable`

### Step 4：`SatisfactionSummaryCard.vue`

- 使用 `vue-chartjs` 的 `Doughnut` 與 `Bar`（已安裝，尚未使用）
- **甜甜圈圖**：data=[ratedGoodCount, ratedBadCount]，顏色 green/red，使用 chart.js 的 `plugin` 在中央顯示 "89% / AVG / SATISFACTION"
- **3 stat box**：Rated good（綠色數字+%）、Rated bad（紅色數字+%）、Total rated chats（灰色數字）
- **長條圖**：grouped bar，datasets=[{rated good, green}, {rated bad, red}]，X 軸為日期

### Step 5：`SatisfactionBreakdownTable.vue`

- 轉置型表格（Series 為列，日期為欄）—— 直接用原生 `<table>` HTML，不使用 `DataTable` 元件
- 3 列：Rated good | Rated bad | Satisfaction rate（滿意度以綠色/紅色 % 顯示）
- 右上角 `ExportButton`（`src/components/base/exportButton.vue`）
- Export CSV 命名：`chat-satisfaction-report`

### Step 6：`TopRatedAgentsTable.vue`

- 使用 `DataTable` 元件（`src/components/base/dataTable.vue`）
- Column 設定：

| 欄位 | 說明 |
|------|------|
| `#` | 排名 — 使用 `RankBadge`（`src/views/onlineHour/components/RankBadge.vue`）顯示 top 3 徽章，其餘顯示數字 |
| `Agent` | 頭像 + 姓名 + email — 使用 `Avatar`（`src/views/onlineHour/components/Avatar.vue`）或 `useAvatar` composable 生成縮寫頭像 |
| `Rated chats` | 數字 |
| `Rated good` | 綠色數字（count），旁邊灰色 (%) |
| `Rated bad` | 紅色數字（count），旁邊灰色 (%) |
| `Satisfaction rate` | 綠色進度條 + 右側 % 數字 |

- 不分頁（show-pagination=false）

---

## 關鍵現有元件參考

| 元件 | 路徑 |
|------|------|
| SearchBar | `src/components/searchBar/index.vue` |
| DataTable | `src/components/base/dataTable.vue` |
| ExportButton | `src/components/base/exportButton.vue` |
| AppAlert | `src/components/base/AppAlert.vue` |
| RankBadge | `src/views/onlineHour/components/RankBadge.vue` |
| Avatar | `src/views/onlineHour/components/Avatar.vue` |
| useAvatar | `src/composables/useAvatar.js` |
| listMerchantDropdown | `src/api/merchant.js` |
| listTeamDropdown | `src/api/team.js` |
| listAgentDropdownByFilter | `src/api/agent.js` |
| agentKpiReport（參考篩選模式）| `src/views/agentKpiReport/index.vue` |

---

## 驗證方式

1. 啟動 dev server：`pnpm dev`
2. 導覽至 Reports → Chat Satisfaction，確認側邊欄正確顯示
3. 確認 "Ready to Search" 空白狀態
4. 設定篩選條件並按 Search，確認：
   - 摘要列出現正確 agent count / day count / date range
   - 資訊橫幅顯示
   - 甜甜圈圖中央顯示 avg% 數字
   - 長條圖顯示每日 rated good（綠）/ rated bad（紅）
   - 明細表格顯示 3 列資料（satisfied / bad / rate）
   - Top agents 表格顯示排行徽章、頭像、進度條
5. 按 Export CSV，確認下載正確格式的檔案
6. 按 Reset，確認回到空白狀態
