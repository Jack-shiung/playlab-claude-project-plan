# 熱門/停售號碼按鈕樣式（listHotNumber → 玩法號碼按鈕）

## Context

`lotteryStore.listHotNumber`（`src/stores/modules/lottery.js`）目前已存有陣列，每筆包含 `playStyleCode`、`hotNumber`、`isClosed`，且已用於下注前的擋單檢查（`setBettingList`）與「已停售號碼」列表頁。但這份資料**從未被拿來對號碼選取按鈕做視覺標示**——`choose/index.vue` 裡其實已經預留了圖例（正常 / 賠率調整 / 已停售）與對應 CSS class（`.number-list__pill.changed` / `.closed`），只是從沒有任何 `:class` 綁上去。

現在後端回應會多帶一個 `isPayoutChanged` 欄位（目前程式碼裡完全沒有這個名字），需要：
- 賠率調整 (`isPayoutChanged: true`) → 使用 tailwind `--color-warning`
- 停售 (`isClosed: true`) → 使用 tailwind `--color-primary`
- 兩者都是 true 時，`isClosed` 優先
- 玩家已勾選該號碼（`item.selected === true`，也就是原本的 `active` 狀態）→ 用 `bg-` 填色；未勾選 → 用 `border-` 描邊 + 對應文字色

套用範圍是「依 `playStyleCode` 判斷屬於哪個玩法」，也就是所有標準玩法的號碼按鈕（3D/4D、2D、1D），**不含** `1D_POSITION` 位置選號按鈕（格式為 `"position,number"`，比對邏輯不同，本次先跳過）。

## 對照邏輯

`gameTypeChoose[x].id`（`3d`/`4d`/`2d`/`1d`）本身不等於 `playStyleCode`；真正的 `playStyleCode` 存在 `gameTypeChoose[x].child[y].id`（例如 `3D_TOP`/`3D_ROLL`），且 `child[y].selected` 已經是 store 的即時狀態（`choose/index.vue` 的 `selectGameTypeLevel2` 直接改的就是這個 store 物件，允許同時多選）。

所以每個號碼按鈕元件要做的事：
1. 從 `lotteryStore.gameTypeChoose` 找到自己對應的 `id`（`3d`/`4d`/`2d`/`1d`），取出 `child` 裡目前 `selected === true` 的所有 `id`，得到 `activePlayStyleCodes`（可能同時有多個，如同時勾 `3D_TOP`、`3D_ROLL`）。
2. 用 `activePlayStyleCodes` + 該號碼字串（`item.value`）去 `lotteryStore.listHotNumber` 找出所有符合 `playStyleCode ∈ activePlayStyleCodes && hotNumber === item.value` 的紀錄（可能不只一筆）。
3. 若任一筆 `isClosed === true` → closed 樣式；否則若任一筆 `isPayoutChanged === true` → warning 樣式；都沒有 → 維持現有樣式（未選取灰底、已選取現有漸層藍 `active`）。

## 實作

新增共用 helper：`src/utils/hotNumber.js`
```js
export function getHotNumberClass(hotNumberList, playStyleCodes, value, selected) {
    const matches = hotNumberList.filter(
        (h) => playStyleCodes.includes(h.playStyleCode) && h.hotNumber === value
    )
    const isClosed = matches.some((m) => m.isClosed)
    const isPayoutChanged = matches.some((m) => m.isPayoutChanged)

    if (isClosed) return selected ? 'bg-primary text-white' : 'border border-primary text-primary'
    if (isPayoutChanged) return selected ? 'bg-warning text-white' : 'border border-warning text-warning'
    return selected ? 'active' : ''
}
```
`tailwind.config.js` 已經把 `primary`/`warning` 映射到 `var(--color-primary)`/`var(--color-warning)`，所以 `bg-primary`、`border-primary`、`text-primary`、`bg-warning`、`border-warning`、`text-warning` 這些 class 不用額外設定即可生效；不需要改動 CSS 變數或 tailwind config。

在以下三個檔案套用同一套 pattern（各自算出屬於自己 `typeId` 的 `activePlayStyleCodes`，並把原本 `:class="item.selected ? 'active': ''"` 換成呼叫 `getHotNumberClass`）：

- **`src/views/game/choose/type-3up.vue`**（3D/4D，號碼在 `chooseNumberList[group].list[item]`）
  ```js
  import { getHotNumberClass } from '@/utils/hotNumber'
  const activePlayStyleCodes = computed(() => {
      const gameType = lotteryStore.gameTypeChoose.find(x => x.id === props.typeId)
      return gameType?.child?.filter(c => c.selected).map(c => c.id) || []
  })
  ```
  Template（第 16-24 行的 `n-gi`）：
  ```html
  <n-gi
      v-for="item in visibleNumberList"
      :key="item.value"
      class="number-list__pill btn-secondary app-bg-react"
      :class="getHotNumberClass(lotteryStore.listHotNumber, activePlayStyleCodes, item.value, item.selected)"
      @click="selectNumber(item)">
      {{ item.value }}
  </n-gi>
  ```
  （最上方的 `btn-outline-blue` 號碼群組選擇鈕，如 0000/0100，不在此次調整範圍，因為 `hotNumber` 對應的是實際下注號碼，不是群組頭。）

- **`src/views/game/choose/type-1.vue`**（1D，`typeId = '1d'`，號碼直接在 `chooseNumberList`）
- **`src/views/game/choose/type-2.vue`**（2D，`typeId = '2d'`，號碼直接在 `chooseNumberList`，另有 `choose-pre__pills` 快選鈕維持不動——那是"快速填入"按鈕不是號碼狀態顯示）

三個檔案的 `activePlayStyleCodes` computed 寫法一致，只是 `typeId` 固定為 `'1d'` / `'2d'`。

## 不動的部分
- `lottery.js` store 不用改：`listHotNumber` 已經是 `res.data` 整包存進去，後端多帶 `isPayoutChanged` 欄位不需要前端額外處理。
- `choose/index.vue` 的圖例（正常/賠率調整/已停售）與舊的 `.number-list__pill.changed` / `.closed` CSS 保留不動（本次改用 tailwind class 直接覆蓋，不依賴這兩個 legacy class；若之後要清理可以另外討論）。
- `1D_POSITION` 位置選號按鈕（`choose/index.vue` 第 51-62 行的 `extra1DBetTypes`）本次不處理。

## 驗證
1. `pnpm dev`，用 Claude in Chrome 開 `localhost:5174` 進入任一 3D/4D 彩種下注頁。
2. 在瀏覽器 console 手動把 `lotteryStore.listHotNumber` 設成題目給的範例資料（透過 Vue devtools 或臨時在 `mapGameTypeChoose`/`getLotteryDetail` 後 log 並 mock），確認：
   - `0022`（`4D_TOP`, isPayoutChanged, 未 closed）在已勾選 `4D_TOP` 時顯示橘色實心 `bg-warning`。
   - 同號碼未被選取時應顯示橘色描邊。
   - 有 `isClosed: true` 的號碼（如 `233`/`3D_ROLL`）在勾選 `3D_ROLL` 時顯示藍色（`bg-primary`/`border-primary`），且若同時該號碼在另一 playStyleCode 下只是 `isPayoutChanged`，仍應以 closed(藍色) 優先。
   - 完全沒有對照資料的號碼維持原本灰底/漸層藍 active 樣式不變。
3. 檢查 1D、2D 頁面同樣邏輯生效，且 1D_POSITION 位置按鈕未受影響。
