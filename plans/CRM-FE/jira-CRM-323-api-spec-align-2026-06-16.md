# CRM-323 — Missed Chat Report: API Spec Alignment (CRM-324)

## Context

CRM-324 (BE subtask) defined the real search API spec for Missed Chat Report. The BE response shape is substantially different from the mock data the FE was built against. This plan aligns `index.vue` computed properties and `mock.js` to the actual contract so the real API call can be uncommented and go live.

---

## API Diff Summary (CRM-324 comment by LK Lim, 2026-06-16)

### Request — unchanged
```json
{ "merchantCodes": [...], "teamIds": [...], "agentIds": [...],
  "startDate": <ms>, "endDate": <ms>, "channelTypes": [...] }
```
`src/api/report.js` — **no changes needed**.

### Response shape changes

| Old mock field | New API field | Change |
|---|---|---|
| `dailyData[].date` (string) | `dailyData[].dayStart` (ms timestamp) | type change |
| `dailyData[].offered` | `dailyData[].offeredChatCount` | rename |
| `dailyData[].missed` | `dailyData[].missedChatCount` | rename |
| *(none)* | `dailyData[].missRate` | new (decimal 0–1) |
| *(none)* | `dailyData[].hourlyData[]` | nested hourly per day (replaces top-level matrices) |
| `hourlyMatrix` (top-level) | *(removed)* | now inside `dailyData[].hourlyData` |
| `hourlyOfferedMatrix` (top-level) | *(removed)* | now inside `dailyData[].hourlyData` |
| `summary.totalMissed` | `totalMissedChatCount` | renamed, promoted to top-level |
| `summary.totalOffered` | `totalOfferedChatCount` | renamed, promoted to top-level |
| `summary.missRate` (%) | `totalMissRate` (decimal 0–1) | type change — ×100 for display |
| `summary.worstDate` | `dailyMissedCountRanking[0].dayStart` | ranking array replaces scalar |
| `summary.worstDateCount` | `dailyMissedCountRanking[0].missedChatCount` | |
| `summary.busiestMissHour` | derive from `hourlyMissedCountRanking[0].hourStart` | |
| *(none)* | `totalDays`, `highestMissedChatCount` | new top-level scalars |
| *(none)* | `dailyMissedCountRanking[]` | sorted desc by missedChatCount |
| *(none)* | `hourlyMissedCountRanking[]` | aggregated across days, sorted desc |

`highestMissedChatCount` = max `missedChatCount` across any single hourly cell → used as `heatmapMaxValue`.

---

## Files to Modify

### 1. `src/views/missedChatReport/mock.js` — Full rewrite

Return the new shape instead of the old one:

```js
export function generateMockMissedChat(start, end) {
  // ... same seeded RNG / traffic logic ...

  // Build dailyData with nested hourlyData
  const dailyData = dates.map((dateStr, di) => {
    const dayStart = new Date(dateStr + 'T00:00:00').getTime()  // local midnight → ms
    const hourlyData = Array.from({ length: 24 }, (_, h) => ({
      hourStart: dayStart + h * 3600000,
      offeredChatCount: hourlyOffered[h][di],
      missedChatCount:  hourlyMissed[h][di],
      missRate: hourlyOffered[h][di]
        ? hourlyMissed[h][di] / hourlyOffered[h][di]
        : 0,
    }))
    return {
      dayStart,
      offeredChatCount: dailyTotals[di].offered,
      missedChatCount:  dailyTotals[di].missed,
      missRate: dailyTotals[di].offered
        ? dailyTotals[di].missed / dailyTotals[di].offered
        : 0,
      hourlyData,
    }
  })

  // dailyMissedCountRanking — sorted desc
  const dailyMissedCountRanking = [...dailyData]
    .sort((a, b) => b.missedChatCount - a.missedChatCount)
    .map(d => ({ dayStart: d.dayStart, missedChatCount: d.missedChatCount }))

  // hourlyMissedCountRanking — aggregate per hourStart offset, sorted desc
  const hourTotals = Array.from({ length: 24 }, (_, h) => ({
    hourStart: dailyData[0].dayStart + h * 3600000,  // representative hourStart
    totalMissedChatCount: dailyData.reduce((s, d) => s + d.hourlyData[h].missedChatCount, 0),
  }))
  const hourlyMissedCountRanking = [...hourTotals]
    .sort((a, b) => b.totalMissedChatCount - a.totalMissedChatCount)

  const totalMissedChatCount  = dailyData.reduce((s, d) => s + d.missedChatCount, 0)
  const totalOfferedChatCount = dailyData.reduce((s, d) => s + d.offeredChatCount, 0)
  const highestMissedChatCount = Math.max(
    ...dailyData.flatMap(d => d.hourlyData.map(h => h.missedChatCount)), 0
  )

  return {
    totalOfferedChatCount,
    totalMissedChatCount,
    totalMissRate: totalOfferedChatCount ? totalMissedChatCount / totalOfferedChatCount : 0,
    totalDays: dailyData.length,
    highestMissedChatCount,
    dailyMissedCountRanking,
    hourlyMissedCountRanking,
    dailyData,
  }
}
```

---

### 2. `src/views/missedChatReport/index.vue`

#### A. Add `tsToDateStr` helper (after existing format helpers, ~line 294)

```js
function tsToDateStr(ts) {
  if (!ts) return ''
  const d = new Date(ts)
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`
}
```

#### B. `summary` computed (~line 302)

```js
const summary = computed(() => {
  if (!reportData.value) return { ... zeros ... }

  const d = reportData.value
  const worstDay = d.dailyMissedCountRanking?.[0]

  // busiestMissHour: find hour index relative to its day
  let busiestMissHour = ''
  const busiestHourEntry = d.hourlyMissedCountRanking?.[0]
  if (busiestHourEntry && d.dailyData?.length) {
    const refDayStart = d.dailyData[0].dayStart
    const hourIdx = Math.round((busiestHourEntry.hourStart - refDayStart) / 3600000) % 24
    busiestMissHour = HOUR_LABELS[hourIdx] ?? ''
  }

  return {
    totalMissed:    d.totalMissedChatCount  ?? 0,
    totalOffered:   d.totalOfferedChatCount ?? 0,
    missRate:      (d.totalMissRate ?? 0) * 100,   // decimal → %
    worstDate:      tsToDateStr(worstDay?.dayStart),
    worstDateCount: worstDay?.missedChatCount ?? 0,
    busiestMissHour,
  }
})
```

#### C. Line chart computeds (~line 324)

```js
const lineChartDates   = computed(() =>
  (reportData.value?.dailyData ?? []).map(d => formatDateLabel(tsToDateStr(d.dayStart))))
const lineChartMissed  = computed(() =>
  (reportData.value?.dailyData ?? []).map(d => d.missedChatCount  ?? 0))
const lineChartOffered = computed(() =>
  (reportData.value?.dailyData ?? []).map(d => d.offeredChatCount ?? 0))
```

#### D. `breakdownColumns` computed (~line 329)

- Change column key: `d.dayStart` (number) instead of `d.date` (string)
- Change title: `formatDateTableHeader(tsToDateStr(d.dayStart))`
- Worst-day highlight: `(d.missedChatCount ?? 0) === worstCount`

#### E. `breakdownRows` computed (~line 363)

```js
const offeredRow = { series: t('Chats offered'), _type: 'offered', _total: totalOffered.toLocaleString() }
const missedRow  = { series: t('Missed chats'),  _type: 'missed',  _total: totalMissed.toLocaleString() }

data.forEach(d => {
  offeredRow[d.dayStart] = (d.offeredChatCount ?? 0).toLocaleString()
  missedRow[d.dayStart]  =  d.missedChatCount ?? 0
  rateRow[d.dayStart]    = ((d.missRate ?? 0) * 100).toFixed(1) + '%'
})
```

#### F. `heatmapDates` computed (~line 385)

```js
const heatmapDates = computed(() =>
  (reportData.value?.dailyData ?? []).map(d => tsToDateStr(d.dayStart)))
```

#### G. `missedMatrix` / `offeredMatrix` computeds (~line 387)

Rebuild from `dailyData[].hourlyData` instead of top-level matrices:

```js
const missedMatrix = computed(() => {
  const dailyData = reportData.value?.dailyData
  if (!dailyData?.length) return []
  const matrix = Array.from({ length: 24 }, () => [])
  dailyData.forEach(day => {
    day.hourlyData.forEach(h => {
      const idx = Math.round((h.hourStart - day.dayStart) / 3600000)
      if (idx >= 0 && idx < 24) matrix[idx].push(h.missedChatCount ?? 0)
    })
  })
  return matrix
})

const offeredMatrix = computed(() => {
  const dailyData = reportData.value?.dailyData
  if (!dailyData?.length) return []
  const matrix = Array.from({ length: 24 }, () => [])
  dailyData.forEach(day => {
    day.hourlyData.forEach(h => {
      const idx = Math.round((h.hourStart - day.dayStart) / 3600000)
      if (idx >= 0 && idx < 24) matrix[idx].push(h.offeredChatCount ?? 0)
    })
  })
  return matrix
})
```

#### H. `heatmapMaxValue` computed (~line 403)

```js
const heatmapMaxValue = computed(() =>
  Math.max(reportData.value?.highestMissedChatCount ?? 0, 1))
```

#### I. Template date display (~line 103)

```html
{{ formatDateFull(tsToDateStr(reportData.dailyData[0]?.dayStart)) }} –
{{ formatDateFull(tsToDateStr(reportData.dailyData[reportData.dailyData.length - 1]?.dayStart)) }}
```

#### J. `exportTableCSV` (~line 506)

Update field references: `d.offeredChatCount`, `d.missedChatCount`, `d.missRate * 100`.

#### K. `handleSearch` — switch to real API call (~line 456)

Remove the `setTimeout` simulate delay and replace mock call with the real one:

```js
const params = {
  merchantCodes: selectedMerchant.value.length ? selectedMerchant.value : merchantOptions.value.map(e => e.value),
  teamIds:       selectedTeam.value.length     ? selectedTeam.value     : teamOptions.value.map(e => e.value),
  agentIds:      selectedAgent.value.length    ? selectedAgent.value    : agentOptions.value.map(e => e.value),
  startDate:     start.getTime(),
  endDate:       end.getTime(),
  channelTypes:  selectedChannel.value.length  ? selectedChannel.value  : channelOptions.value.map(e => e.value),
}
const res = await missedChatSearch(params)
reportData.value = res.data
```

Keep the `generateMockMissedChat` import and function for dev/fallback until BE is confirmed live. The mock call can remain commented out.

---

## No Changes Needed

- `src/api/report.js` — request params match spec exactly
- `src/views/missedChatReport/components/MissedLineChart.vue` — props unchanged
- `src/views/missedChatReport/components/MissedHeatMap.vue` — props unchanged

---

## Verification

1. Run `npm run dev`, navigate to Missed Chat Report
2. Search with a date range → KPI bar should show `totalMissedChatCount`, `totalMissRate × 100`%
3. Line chart dates render as `DD MMM` (e.g. "07 Jun")
4. Breakdown table: offered / missed / miss-rate rows with correct day columns; worst day highlighted orange
5. Heatmap renders 24 × N grid, colors scale to `highestMissedChatCount`
6. Export CSV (daily breakdown) — verify column headers and values
7. Export heatmap CSV — verify hour labels and totals row
