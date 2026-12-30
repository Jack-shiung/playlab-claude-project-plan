# CRM-323: [FE] Missed Chat Report

## Context
Jira subtask CRM-323 requires building a **Missed Chat Report** page for the NeraConnect CRM frontend. A missed chat is an incoming conversation that was never answered by any agent before the customer left or it timed out. The page must follow the design spec in `designPatten/NeraConnect.html` (`#view-missed` section), use Naive UI as the primary component library, and match patterns established by `hourlyChatsReport`.

## UI Design (from NeraConnect.html)

The page has two states:

**Empty state** (before search): Centered message "Ready to Search" with description.

**Data state** (after search):
1. Scope line: `138 missed chats · 7 days · 01 Jun '26 – 07 Jun '26`
2. Blue info note: explanation of how miss rate is calculated
3. **KPI card** (qc-card style):
   - Large bold number: total missed chats
   - Chips: miss rate (blue) + offered count (gray)
   - Worst day / busiest miss hour summary text
   - ECharts **line chart** (daily missed count trend with gradient area fill)
   - Collapsible **daily breakdown table** (rows: Offered / Missed / Miss rate, cols: each day + Total) with CSV export
4. **Heatmap card**: 24 hours × N days grid, purple-scale colors, with CSV export and legend

**Filter bar**: Merchant (multi), Team (multi), Agent (multi, filtered by merchant/team selection), Date range picker, Channel (multi: Web / Line)

## Files to Create

### 1. `src/views/missedChatReport/index.vue`
Main view. Pattern mirrors `hourlyChatsReport/index.vue`:
- Wraps `DataTable` + `SearchBar` for the filter area
- `n-select` (multiple, filterable) for Merchant, Team, Agent
- `n-date-picker` (daterange) for date range
- `n-select` (multiple) for Channel
- On search: calls `missedChatSearch` API, transforms response to `kpiData`, `lineChartData`, `tableBreakdown`, `heatmapMatrix`
- Displays `MissedLineChart` and `MissedHeatMap` sub-components
- Exports via XLSX (two sheets: table + heatmap)
- Reuses: `listMerchantDropdown`, `listTeamDropdown`, `listAgentDropdownByFilter`

Key refs:
```js
const selectedMerchant = ref([])
const selectedTeam     = ref([])
const selectedAgent    = ref([])
const dateRange        = ref(getDefaultDateRange())   // last 7 days
const selectedChannel  = ref([])
const loading          = ref(false)
const reportData       = ref(null)   // null = not yet searched
```

### 2. `src/views/missedChatReport/components/MissedLineChart.vue`
ECharts line chart (vue-echarts). Props: `dates: string[]`, `missedCounts: number[]`, `offeredCounts: number[]`. Renders a single line with gradient area fill matching the indigo palette (`#6366f1`). Tooltip shows: date, missed count, offered count, miss rate.

### 3. `src/views/missedChatReport/components/MissedHeatMap.vue`
Copy-extend of `hourlyChatsReport/components/HeartMap.vue`. Differences:
- Color scale: `#f1f5f9 → #e0e7ff → #c7d2fe → #a5b4fc → #818cf8 → #6366f1` (matches design)
- Tooltip shows: `{v} missed of {offered} offered`
- Prop: `heatmapMatrix: number[][]` (24 rows × N cols), `offered: number[][]`, `dates: string[]`
- Wraps `DraggableScroll` + `n-data-table` (same as HeartMap) or renders via computed columns

Reuses: `MouseTooltip` (`@/components/base/MouseTooltip.vue`), `DraggableScroll` (`@/components/base/draggableScroll.vue`)

## Files to Modify

### 4. `src/api/report.js`
Add at the end:
```js
export async function missedChatSearch(params) {
    return api.post('api/report/missedChat/search', params, { baseURL: import.meta.env.VITE_BASE_JAVA_API })
}
```

### 5. `src/router/index.js`
Add after `queued-customers-report` route (line ~332), inside the `reports` children array:
```js
{
    path: 'missed-chat-report',
    name: 'missedChatReport',
    component: () => import('@/views/missedChatReport/index.vue'),
    meta: {
        title: 'Missed Chat',
        roles: [ROLE_ID.MANAGER, ROLE_ID.SUPER_ADMIN],
        subKey: 'missedChatReport'
    }
},
```

## Expected API Response Shape
```json
{
  "dailyData": [
    {
      "date": "2026-06-01",
      "offered": 812,
      "missed": 28,
      "missRate": 3.45
    }
  ],
  "hourlyMatrix": [
    { "hour": 0, "byDate": { "2026-06-01": { "missed": 3, "offered": 12 } } }
  ],
  "summary": {
    "totalMissed": 138,
    "totalOffered": 3840,
    "missRate": 3.59,
    "worstDate": "2026-06-03",
    "worstDateCount": 31,
    "busiestMissHour": "7:00 pm"
  }
}
```
*(The exact shape will be confirmed with BE; frontend will adapt via mapping.)*

## Shared Components Reused
| Component | Path |
|-----------|------|
| `DataTable` | `@/components/base/dataTable.vue` |
| `SearchBar` | `@/components/searchBar/index.vue` |
| `MouseTooltip` | `@/components/base/MouseTooltip.vue` |
| `DraggableScroll` | `@/components/base/draggableScroll.vue` |
| `NTag`, `n-select`, `n-date-picker`, `n-card`, `n-button`, `n-spin` | Naive UI (global) |
| `VChart` | `vue-echarts` |

## Verification
1. Run `pnpm dev` and navigate to `/reports/missed-chat-report`
2. Confirm empty state shows with filter bar
3. Select filters → click Search → confirm data state renders (KPI, line chart, heatmap, table)
4. Confirm Agent dropdown filters by selected Merchant/Team
5. Test "Export CSV" for both daily table and heatmap
6. Confirm Reset clears filters and shows empty state again
