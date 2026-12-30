# CRM-323 UI 修改計劃：Missed Chat 頁面內容對齊 NeraConnect 設計稿

**日期：** 2026-06-15
**參考設計：** NeraConnect.html（claude.ai/design/p/019e26c2-c262-7426-93b7-42ea13eca471）
**對應頁面：** `/reports/missed-chat-report`
**範圍：** 僅針對頁面內容區域（不含 Sidebar、Navbar）

---

## 差異總覽

| # | 區塊 | CRM 現況 | NeraConnect 目標 |
|---|------|----------|-----------------|
| 1 | Info Note 文字內容 | 短說明文字 | 增加 staffing 建議說明 + 中文翻譯 |
| 2 | Info Note 文字樣式 | 無 bold 強調 | 部分關鍵字 bold |
| 3 | Line Chart X 軸日期格式 | `06/08`（MM/DD） | `07 Jun`（DD Mon） |
| 4 | Daily Breakdown 第一欄 header | 空白 | `Series` |
| 5 | Daily Breakdown 日期欄格式 | `06/08`（MM/DD） | `07 Jun'26`（DD Mon'YY） |
| 6 | Daily Breakdown 最高 missed chats 數值顏色 | 藍色（indigo） | 橘色（amber/orange） |
| 7 | Heatmap 日期欄 header 格式 | `Jun 08`（Mon DD） | `07 Jun`（DD Mon） |
| 8 | Heatmap 儲存格樣式 | 直角，間距較小 | 圓角，列間距較大 |

---

## Plan 1 — `[Info Note]` 擴充說明文字並增加 bold 強調

**優先度：** 中

### 差異描述
- **CRM 現況：** `A missed chat is an incoming conversation that was never answered by any agent before the customer left or it timed out. Miss rate = missed ÷ offered.`（無 bold）
- **NeraConnect 設計：**
  - `never answered` 加 bold
  - `Miss rate = missed ÷ offered.` 加 bold
  - 新增一句：`Overnight skeleton coverage and the midday / evening peaks are where chats slip — use the heatmap to target staffing.`
  - 新增中文說明：`未接聊天 = 客戶發起但無人接聽即離開或逾時；未接率 = 未接 ÷ 進線。`

### 修改位置
`src/views/missedChatReport/index.vue` — Info note 區塊（第 107–115 行）

### 修改內容

```vue
<!-- 修改前 -->
<b>{{ t('How it\'s measured.') }}</b>
{{ t('A missed chat is an incoming conversation that was never answered by any agent before the customer left or it timed out. Miss rate = missed ÷ offered.') }}

<!-- 修改後 -->
<b>{{ t('How it\'s measured.') }}</b>
{{ t('A missed chat is an incoming conversation that was') }}
<b>{{ t('never answered') }}</b>
{{ t('by any agent before the customer left or it timed out.') }}
<b>{{ t('Miss rate = missed ÷ offered.') }}</b>
{{ t('Overnight skeleton coverage and the midday / evening peaks are where chats slip — use the heatmap to target staffing.') }}
{{ t('未接聊天 = 客戶發起但無人接聽即離開或逾時；未接率 = 未接 ÷ 進線。') }}
```

---

## Plan 2 — `[Line Chart]` X 軸日期格式改為 `DD Mon`

**優先度：** 高

### 差異描述
- **CRM 現況：** X 軸顯示 `06/08`、`06/09`（MM/DD 格式）
- **NeraConnect 設計：** X 軸顯示 `07 Jun`、`08 Jun`（DD Mon 格式）

### 修改位置
`src/views/missedChatReport/index.vue` — Line chart X 軸 formatter 設定

### 修改內容
找到 chart xAxis 的 formatter，修改日期格式化邏輯：

```js
// 修改前（範例）
formatter: (val) => dayjs(val).format('MM/DD')

// 修改後
formatter: (val) => dayjs(val).format('DD MMM')
// 輸出範例：07 Jun、08 Jun
```

---

## Plan 3 — `[Daily Breakdown Table]` 第一欄加上 `Series` header

**優先度：** 低

### 差異描述
- **CRM 現況：** 表格第一欄（row label 欄）沒有欄位標題，為空白
- **NeraConnect 設計：** 第一欄顯示標題 `Series`

### 修改位置
`src/views/missedChatReport/index.vue` — Daily breakdown table header 列

### 修改內容
在表格 header row 的第一格加入 `Series` 文字：

```vue
<!-- 修改前 -->
<th></th>
<th v-for="date in ...">{{ date }}</th>

<!-- 修改後 -->
<th>{{ t('Series') }}</th>
<th v-for="date in ...">{{ date }}</th>
```

---

## Plan 4 — `[Daily Breakdown Table]` 日期欄格式改為 `DD Mon'YY`

**優先度：** 高

### 差異描述
- **CRM 現況：** 日期欄 header 顯示 `06/08`（MM/DD）
- **NeraConnect 設計：** 顯示 `07 Jun'26`（DD Mon'YY）

### 修改位置
`src/views/missedChatReport/index.vue` — Daily breakdown table header 日期格式化

### 修改內容

```js
// 修改前
dayjs(date).format('MM/DD')

// 修改後
dayjs(date).format("DD MMM'YY")
// 輸出範例：07 Jun'26
```

---

## Plan 5 — `[Daily Breakdown Table]` 最高 missed chats 值改為橘色標示

**優先度：** 高

### 差異描述
- **CRM 現況：** 當天 missed chats 為當週最高時，數值以**藍色/indigo** 顯示（如 `75`）
- **NeraConnect 設計：** 最高值以**橘色/amber** 顯示（如 `66`）

### 修改位置
`src/views/missedChatReport/index.vue` — Missed chats 表格列的 cell 樣式

### 修改內容
將最高值的 CSS color 從 indigo 改為 orange/amber：

```vue
<!-- 修改前 -->
<td :style="isWorstDay(date) ? 'color: #6366f1' : ''">

<!-- 修改後 -->
<td :style="isWorstDay(date) ? 'color: #f97316' : ''">
<!-- #f97316 = Tailwind orange-500 -->
```

---

## Plan 6 — `[Heatmap]` 日期欄 header 格式改為 `DD Mon`

**優先度：** 高

### 差異描述
- **CRM 現況：** Heatmap 欄標題顯示 `Jun 08`（Mon DD）
- **NeraConnect 設計：** 顯示 `07 Jun`（DD Mon）

### 修改位置
`src/views/missedChatReport/index.vue` — Heatmap column header 格式化

### 修改內容

```js
// 修改前
dayjs(date).format('MMM DD')

// 修改後
dayjs(date).format('DD MMM')
// 輸出範例：07 Jun
```

---

## Plan 7 — `[Heatmap]` 儲存格改為圓角並增加列間距

**優先度：** 低

### 差異描述
- **CRM 現況：** Heatmap 儲存格為直角（border-radius: 0），列間距較小
- **NeraConnect 設計：** 儲存格有圓角（border-radius: ~4px），每列之間有明顯間距

### 修改位置
`src/views/missedChatReport/index.vue` — Heatmap cell CSS 樣式

### 修改內容
在 heatmap cell 的樣式中增加圓角與行間距：

```css
/* 修改前 */
.heatmap-cell {
  border-radius: 0;
}

/* 修改後 */
.heatmap-cell {
  border-radius: 4px;
  margin-bottom: 2px;
}
```

---

## 建議實作順序

```
Plan 2 & 4 & 6（日期格式統一）→ Plan 5（highlight 顏色）→ Plan 3（Series header）→ Plan 1（Info note）→ Plan 7（heatmap 樣式）
```

| 優先 | Plan | 項目 | 工程量 |
|------|------|------|--------|
| 高 | 2、4、6 | 日期格式統一改為 `DD Mon` / `DD Mon'YY` | 小 |
| 高 | 5 | Missed chats 最高值改為橘色 | 小 |
| 中 | 1 | Info note 擴充文字 + bold | 小 |
| 低 | 3 | Daily breakdown 加 Series header | 小 |
| 低 | 7 | Heatmap cell 圓角 + 間距 | 小 |
