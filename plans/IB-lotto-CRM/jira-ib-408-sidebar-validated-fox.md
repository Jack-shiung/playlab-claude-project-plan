# IB-408 — Lottery Holidays 頁面（UI 骨架）

## Context

Jira **IB-408【BO】Add market holiday list**（子任務 **IB-420 [FE]**）要求在後台新增「股票休市日期列表」。
Stock 類彩種（TAIWAN_STOCK、NIKKEI_*、HANG_SENG_* 等）會因當地股市休市而無法開獎，營運需要一個可依彩種查詢休市日的頁面。

AC 重點：

- 左側選單 **Lottery** 底下新增二級選項 **Lottery Holidays**
- 權限：**只有 superadmin 看得到**
- 篩選區（參考 Lottery Period Detail 樣式）：Lottery Code 下拉（所有 Stock 彩種）、Search、Reset
- Table 預設為空，顯示空值圖；使用者必須先選 Lottery Code 並搜尋才有資料
- 欄位：`Date`(yyyy-mm-dd)、`Holiday Name`、`Type`

Type 後端值 → 顯示：`HOLIDAY` → Holiday（休市）、`HALF_DAY_TRADING` → Half Day（半日）、`EARLY_CLOSE` → Early Close（提早休市）

**本次範圍（已與你確認）**

1. **不接 listHoliday API** — IB-418（BE）仍是 To Do，`fetchData` 留 TODO 與完整端點註解，等 BE 完成再補。
2. Type 欄位用**純文字**，不用 NTag。
3. i18n **en.js 與 zh_ch.js 都補**。

> 假設（若不同請告知）：Lottery Code 下拉仍會實際呼叫**既有且已上線**的 `listLottery`（`src/api/lottery.js`）並帶 `category: 'STOCK'`，因為那不是待開發的端點；只有 listHoliday 留空。這樣頁面下拉是活的、可實際驗收版面。

## 現況調查結論

- 這是全新功能：全 repo 沒有任何 holiday / 休市 相關的 component、route、API、i18n key。
- `src/api/lottery.js` 沒有 `countryMarketHoliday/*` 任何端點。
- 既有頁面已有一模一樣的「先選 Lottery Code 才查」模式可直接沿用：
  - `src/views/lotteryMerchantList/index.vue` — `onMounted` 只載下拉選項，`tableData` 保持 `[]`，表格自然呈現 naive 的空值圖（AC 要的「Table 空值圖」就是這個）。
  - `src/views/lotteryPeriodDetails/index.vue` — 篩選區版面、`:disabled="!filters.lotteryCode"` 的 Search 按鈕。
- `SideNavBar.vue` 的 `menuList` 有 **三個** 各自獨立的 Lottery 區塊；本頁只加在 WINLOTT 那一個。

## 變更檔案

### 1. `src/router/index.js` — lottery 群組（第 42–74 行）新增 child

接在 `lottery-period-details` 之後：

```js
{
    path: "lottery-holidays",
    name: "Lottery Holidays",
    component: () => import('@/views/lotteryHolidays/index.vue'),
    meta: { title: 'Lottery / Lottery Holidays' }
},
```

### 2. `src/components/SideNavBar.vue` — 只改 WINLOTT 分支（第 351–383 行）

在該 Lottery 群組的 `children` 陣列尾端（`Open Lottery Result` 之後）加入，並以 `appStore.isSuperadmin` 收斂權限：

```js
...(appStore.isSuperadmin ? [{
  label: () => t('Lottery Holidays'),
  key: 'lottery-holidays',
  to: '/lottery/lottery-holidays'
}] : []),
```

重點：

- `to` 必須與 router path 完全一致，否則 `getActiveMenuKey` / `handleMenuChange` 的高亮與跳轉會壞掉。
- 使用 store 既有的 `isSuperadmin` getter（`src/stores/modules/app.js`：`roleIds` 含 1 **且** `merchantCode === 'WINLOTT'`），這是全 app 對「平台 superadmin」的統一定義。
- **不要**加到另外兩個 Lottery 區塊（第 296–307 行 SUPERAGENT/AGENT、第 483–510 行非 WINLOTT 商戶），那會違反「只有 superadmin 看得到」。
- 本專案沒有 route-level 權限，直接打網址仍進得去；這與既有所有頁面一致，不在本次範圍內處理。

### 3. 新檔 `src/views/lotteryHolidays/index.vue`

以 `src/views/lotteryMerchantList/index.vue` 為骨架（最貼近的既有頁）。

**Template** — 單一 `<DataTable>` 填 `#filters` slot：

- `grid grid-cols-1 sm:grid-cols-2 md:grid-cols-2 gap-x-6 gap-y-3`
- Lottery Code：`<n-select v-model:value="filters.lotteryCode" :options="lotteryOptions" filterable clearable>`
- Search：`:disabled="!filters.lotteryCode"`、`@click="() => fetchData(true)"`（比照 `lotteryPeriodDetails/index.vue:22`）
- Reset：`@click="handleResetFilter"`
- 不需要 `#toolbar`（唯讀頁，無新增/編輯）
- 保留 `:pagination="pagination"` 與 `@page-change="handlePageChange"`，之後接 API 免改版面

**Script setup**

```js
import { computed, onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import DataTable from '@/components/base/dataTable.vue'
import message from '@/utils/message.js'
import { listLottery } from '@/api/lottery.js'
```

- `filters = ref({ lotteryCode: '' })`
- `lotteryOptions = ref([])`、`tableData = ref([])`
- `pagination = ref({ page: 1, pageSize: 15, total: 0, pageCount: 0 })`
- `fetchLotteryOptions()` — 沿用 `lotteryMerchantList/index.vue:126-136` 的寫法，但多帶 `category: 'STOCK'`：

  ```js
  const params = { page: 0, size: 10000, category: 'STOCK' }
  const res = await listLottery(params)
  lotteryOptions.value = (res.data?.data || []).map(item => ({
    label: `${item.lotteryName} (${item.lotteryCode})`,
    value: item.lotteryCode
  }))
  ```

- `columns` 用 `computed`（讓 `t()` 在切語言時重新求值），Type 用純文字 render：

  ```js
  const typeLabelMap = {
    HOLIDAY: 'Holiday',
    HALF_DAY_TRADING: 'Half Day',
    EARLY_CLOSE: 'Early Close'
  }

  const columns = computed(() => [
    { title: t('Date'), key: 'date', width: 160 },
    { title: t('Holiday Name'), key: 'holidayName', minWidth: 240 },
    {
      title: t('Type'),
      key: 'type',
      width: 160,
      render(row) {
        return typeLabelMap[row.type] ? t(typeLabelMap[row.type]) : (row.type || '-')
      }
    }
  ])
  ```

- `fetchData` — **本次留 TODO**，把 Jira 留言的端點契約寫進註解，之後補只需填空：

  ```js
  // TODO(IB-418): BE 尚未完成。端點契約（IB-408 留言）：
  //   GET countryMarketHoliday/listHoliday?lotteryCode=TAIWAN_STOCK&page=0&size=20
  // 接法：在 src/api/lottery.js 新增
  //   export function listHoliday(params) { return api.get(`countryMarketHoliday/listHoliday`, {params: params}) }
  // 然後照本 repo 慣例（UI 1-based、BE 0-based）：
  //   const params = { lotteryCode: filters.value.lotteryCode, page: page - 1, size: pageSize }
  //   const responseData = (await listHoliday(params)).data
  //   tableData.value = responseData.data
  //   pagination.value.total = responseData.pagination.total
  //   pagination.value.pageCount = responseData.pagination.total_pages
  // 欄位名（date / holidayName / type）為依 AC 推測，BE 完成後需對齊 columns 的 key。
  const fetchData = async (resetPage = false) => {
    if (resetPage) pagination.value.page = 1
  }
  ```

- `handlePageChange(page, size)` — 標準寫法，設值後呼叫 `fetchData()`
- `handleResetFilter()` — 清 `lotteryCode`、`tableData.value = []`、`pagination` 歸零（回到空值圖狀態）
- `onMounted(() => { fetchLotteryOptions() })` — **不要**在 mount 時載表格資料，AC 明確要求預設為空

空值圖不需自製：`tableData` 為 `[]` 時 `n-data-table` 會自動渲染 naive 的 empty placeholder，這正是 AC 參照 Lottery Merchant List 的行為。

### 4. `src/i18n/en.js` 與 `src/i18n/zh_ch.js`

英文句子即是 key。已存在可直接沿用：`Type`、`Lottery Code`、`Search`、`Reset`。
需新增 4 個 key（`Date`、`Holiday Name`、`Half Day`、`Early Close`、`Holiday`、`Lottery Holidays` 皆不存在）：

| key | en.js | zh_ch.js |
| --- | --- | --- |
| `Lottery Holidays` | Lottery Holidays | 休市日期 |
| `Date` | Date | 日期 |
| `Holiday Name` | Holiday Name | 假日名称 |
| `Holiday` | Holiday | 休市 |
| `Half Day` | Half Day | 半日 |
| `Early Close` | Early Close | 提早休市 |

插入位置：`en.js` 選單標籤區塊（第 24–27 行 `Lottery` 系列）之後，`zh_ch.js` 對應的第 22–25 行之後，讓兩檔維持相同順序。

## 驗證

沒有測試框架，以 dev server 實機驗收：

```bash
npm run dev      # http://localhost:5178
```

1. 以 **WINLOTT superadmin** 登入 → 左側 Lottery 展開，應看到 **Lottery Holidays**，點擊後網址為 `/lottery/lottery-holidays`，且該選單項目維持高亮。
2. 以 **非 WINLOTT 的 admin**、以及 **superagent / agent** 帳號登入 → Lottery 底下**不應**出現該項目。
3. 進頁面：表格為空並顯示 naive 空值圖；Search 按鈕在未選 Lottery Code 前為 disabled。
4. 展開 Lottery Code 下拉 → 應只列出 Stock 類彩種（`category=STOCK` 生效）；可用 `filterable` 搜尋。開 DevTools Network 確認 `listLottery` 帶了 `category=STOCK`。
5. 點 Search → 目前不打 listHoliday、表格維持空（預期行為，BE 未完成）；點 Reset → 下拉清空、表格回到空值圖。
6. 右上切換語言 en ↔ 简体中文 → 選單「Lottery Holidays」與表頭 Date / Holiday Name / Type 應即時切換，無 raw key 露出。
7. `npm run build:dev` 應正常產出 `dist-dev/`。

## 後續（BE 完成後，不在本次範圍）

在 `src/api/lottery.js` 加 `listHoliday`，填掉 `fetchData` 的 TODO，並依實際 response 對齊 `columns` 的 `key` 與 Type enum。
