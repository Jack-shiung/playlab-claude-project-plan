# FanTan (番攤) 玩法新增規劃

## Context

依據 Figma 設計稿：
- PC: `node-id=6525-63788`
- H5: `node-id=6539-60238` / `6542-30719` / `6542-31357`（三個節點內容與截圖完全相同，視為同一畫面的重複參照）
- 競品參考（使用者提供，用來釐清中央 4 格與外圈格子真實內容）：`node-id=6431-62680`

目前 PH 樂透的「額外玩法」（非傳統選號玩法）已經有兩個先例：`fishPrawnCrabGame`（圖示多選）與 `createBSOEGame`（BSOE，位置 x 屬性多選），兩者都掛在 `src/constants/ph/gameModel.js` 的 `EXTRA_GAMES` 陣列，並在 `src/views/game/ph/composables/useBetPlace.js` 用 `isFPC`/`isBSOE` 這種「提早攔截」的 pattern 各自管理一份選擇狀態，最後在 `src/views/game/ph/components/bet-place.vue` 用專屬展示元件渲染。使用者要求 FanTan 「屬於相同存在的規則」，也就是完全比照這個既有架構加一個新的 extra game，而不是另開一套邏輯。

FanTan 是傳統「番攤」玩法：莊家將一堆物件以 4 個一組收走，最後剩 1~4 個決定輸贏門，牌桌固定會有以下 4 種注別（已由使用者確認的競品截圖驗證）：
1. **番 Fan**（1/2/3/4 番，單門）：菱形四個角，賠率 ~3.5x
2. **大小單雙 Big/Small/Odd/Even**：菱形正中央 2x2，賠率 ~1.7x，玩法性質類似 BSOE 的屬性多選
3. **念 Nim**（兩門組合，例如「4念3」=門4與門3）：共 6 種組合（1-2/1-3/1-4/2-3/2-4/3-4），每種組合在牌桌上對稱出現兩次（方便桌邊任一側的玩家點選），對應到我們 Figma 外圈的 12 個淺藍格
4. **角 Kwok**（相鄰兩門的角落注）：4 個，只出現在外圈四個角落（實色藍），對應 1-4／1-2／2-3／3-4

這個推論是比對「我方 Figma 元件的顏色語意」（`style="01"` 實色 `#09f` only 用在四個角落、`style="02"` 淺色用在其餘外圈格）與「競品截圖的實際文字與顏色」兩者互相印證得出，細節見下方「格子內容對照表」。

使用者已明確表示：**這次先做畫面（排版/可點選狀態），賠率欄位先留白，之後串後端 `playStyleResList` 時再依 `playStyleCode` 對應真實賠率**（沿用現有 `attachPlayStyleRates()` 機制，見下）。

## Figma 視覺規格（已用 get_design_context 讀取確認）

- 外層 tab 列「How to select No.」：`4 Digits / 3 Digits / 2 Digits / 1 Digit / FanTan / FishPrawnCrab`，FanTan 排在 1Digit 與 FishPrawnCrab 之間 → `EXTRA_GAMES` 陣列順序為 `[fanTanGame, fishPrawnCrabGame]`。
- 外層卡片：白底、`border-radius:12px`、`box-shadow:0 8px 12px rgba(119,119,119,0.2)`，頂部一條 `Odds` pill（`#ECC652` 底、白字 "Odds"、右側白底黑字顯示賠率值，如 `1 : 45.252`）— 這個 Odds pill 目前其他玩法（FPC/BSOE）沒有用到，FanTan 因為賠率會逐格不同，這顆 pill 應顯示「目前有 hover/最後點選格」的賠率，或先固定隱藏／顯示 `--`，留待後續調整（不是本次重點）。
- Betting area：PC 用 5 欄 x 5 列 CSS Grid（`gap:4px`），H5 用等效的 flex 版面（左欄 5、中欄 220px、右欄 5），兩者格子語意完全一致，只是排版容器不同，可以用同一份 5x5 grid-template-areas 搭配 `@media (max-width:768px)` 改變欄寬（中間三欄合併視覺寬度）來讓兩個尺寸共用一份 DOM。
- 菱形（中央 3x3）：
  - 左三角 `4 Fan`：`#FF044F` 紅
  - 上橫幅 `3 Fan`：`#FFB700` 橘
  - 右三角 `2 Fan`：`#36D000` 綠
  - 下橫幅 `1 Fan`：`#E1E7EC` 灰
  - 正中央 2x2：`Big`（左上）/`Small`（右上）/`Odd`（左下）/`Even`（右下），底色沿用一般格子的 `#09F`／`rgba(0,153,255,0.2)`
  - 三角與橫幅的斜切造型：Figma 原稿用 8 張 `Polygon` 切片圖模擬斜邊，實作時改用 CSS `clip-path` 畫斜邊色塊即可，不需要下載/內嵌那 8 張裝飾用圖片（沒有語意內容，純造型）。
- 外圈 16 格：四個角落（row1/col1、row1/col5、row5/col1、row5/col5）是實色 `#09F`；其餘 12 格是 `rgba(0,153,255,0.2)` 淺藍。字級 `16px/700` 主標 + `14px/700` 賠率副標，皆為 `Inter Bold`。
- 已下注狀態（`showBet`）：格子中央上方會疊一個籌碼徽章（白底 80% 透明 pill 顯示金額 + 籌碼堆疊圖），這個是既有的「Plaza/game/betting/betAmount」共用元件外觀，之後接上 `betAmounts`/購物車資料即可比照其他玩法呈現，不需要新元件。

## 格子內容對照表（外圈 16 格 + 中央 8 格 = 24 個不重複的下注格位）

以 5x5 grid（row 1~5、col 1~5，中央 3x3 為菱形）描述，`NIM_a_b`/`KWOK_a_b` 為兩門組合：

| 位置 | 內容 | id |
|---|---|---|
| row1,col1（實色角） | 3-4 角 | `KWOK_3_4` |
| row1,col2~4（淺藍 x3） | 3念4 / 1念3 / 2念3 | `NIM_3_4` / `NIM_1_3` / `NIM_2_3` |
| row1,col5（實色角） | 2-3 角 | `KWOK_2_3` |
| col1,row2~4（淺藍 x3，由上到下） | 4念3 / 4念2 / 4念1 | `NIM_3_4` / `NIM_2_4` / `NIM_1_4` |
| col5,row2~4（淺藍 x3，由上到下） | 2念3 / 2念4 / 2念1 | `NIM_2_3` / `NIM_2_4` / `NIM_1_2` |
| row5,col1（實色角） | 1-4 角 | `KWOK_1_4` |
| row5,col2~4（淺藍 x3） | 1念4 / 1念3 / 1念2 | `NIM_1_4` / `NIM_1_3` / `NIM_1_2` |
| row5,col5（實色角） | 1-2 角 | `KWOK_1_2` |
| 菱形左三角 | 4 番 | `FAN_4` |
| 菱形上橫幅 | 3 番 | `FAN_3` |
| 菱形右三角 | 2 番 | `FAN_2` |
| 菱形下橫幅 | 1 番 | `FAN_1` |
| 菱形中央 2x2 | Big / Small / Odd / Even | `BIG` / `SMALL` / `ODD` / `EVEN` |

每個 `NIM_x_y` 恰好出現兩次（對稱於牌桌兩側），其餘 id 各出現一次。這與使用者提供的競品截圖左欄/右欄/下排的實際文字順序完全吻合（已逐一核對），可信度高；上排三格是我方 Figma 特有（競品版面較窄、上排只有橫幅沒有分離格），依對稱規則補上 `3念4/1念3/2念3`。

## 資料模型：`src/constants/ph/gameModel.js`

1. 新增 `FANTAN_OPTIONS`：18 筆 `{ id, name, type: "regular" }`（比照 `FISH_PRAWN_CRAB_PLAY_STYLE` 的形狀，但這裡是「多筆不同 id」而非「一個 id 多種 type」，所以不透過 `createPlayStyles()`，直接寫死陣列）：
   ```js
   const FANTAN_OPTIONS = [
       { id: "FAN_4", name: "fantan-fan-4", type: "regular" },
       { id: "FAN_3", name: "fantan-fan-3", type: "regular" },
       { id: "FAN_2", name: "fantan-fan-2", type: "regular" },
       { id: "FAN_1", name: "fantan-fan-1", type: "regular" },
       { id: "BIG", name: "big", type: "regular" },
       { id: "SMALL", name: "small", type: "regular" },
       { id: "ODD", name: "odd", type: "regular" },
       { id: "EVEN", name: "even", type: "regular" },
       { id: "KWOK_3_4", name: "fantan-kwok-3-4", type: "regular" },
       { id: "KWOK_2_3", name: "fantan-kwok-2-3", type: "regular" },
       { id: "KWOK_1_4", name: "fantan-kwok-1-4", type: "regular" },
       { id: "KWOK_1_2", name: "fantan-kwok-1-2", type: "regular" },
       { id: "NIM_1_2", name: "fantan-nim-1-2", type: "regular" },
       { id: "NIM_1_3", name: "fantan-nim-1-3", type: "regular" },
       { id: "NIM_1_4", name: "fantan-nim-1-4", type: "regular" },
       { id: "NIM_2_3", name: "fantan-nim-2-3", type: "regular" },
       { id: "NIM_2_4", name: "fantan-nim-2-4", type: "regular" },
       { id: "NIM_3_4", name: "fantan-nim-3-4", type: "regular" },
   ];
   ```
2. 新增 `fanTanGame`，`betOptions` 直接重用 `FANTAN_OPTIONS`（同一份陣列參考），額外帶一個純視覺用的 `cellLayout`（24 個格位 → id 的對照，就是上表，供展示元件排版用，不參與賠率邏輯）：
   ```js
   const fanTanGame = {
       name: "fantan",
       id: "fanTan",
       resultNumberCount: 0,
       positionLabels: [],
       betOptions: FANTAN_OPTIONS,
       cellLayout: FANTAN_CELL_LAYOUT, // 24 格位 -> id，純排版資料
       playStyle: {
           fantan: FANTAN_OPTIONS,
       },
   };
   ```
3. `EXTRA_GAMES` 改成 `[fanTanGame, fishPrawnCrabGame]`（順序對齊 Figma tab 列）。
4. **擴充 `attachPlayStyleRates()`**（目前只更新 `game.playStyle` 底下的 styles，`game.betOptions` 是另一份參考不會被同步）：在 `map` 回傳的物件裡，若 `game.betOptions` 存在，比照 `styles.map(...)` 的邏輯，用同一個 `playStyleRateMap`（key 是 `playStyleCode`）幫每個 option 補上 `payoutRate`/`betOdd`/`minBet`/`maxBet`。這樣未來後端 `playStyleResList` 只要帶有 `playStyleCode` 對到 `FAN_1`…`NIM_3_4` 這些 id，`betOptions` 上就會自動出現真實賠率，不需要額外接線。這個改動同時對 `fishPrawnCrabGame.betOptions` 生效（目前它沒有賠率顯示需求，但不影響現況，屬於安全的通用化）。

## UI 元件：新增 `src/views/game/ph/components/bet-place-fantan.vue`

- Props：`options`（= `betOptions`，18 筆含 `payoutRate`）、`cellLayout`（24 格位資料）、`selected`（目前選中的 id 陣列）。Emits：`toggle(id)`。
- 版面：一個 5 欄 CSS Grid 容器（`display:grid; grid-template-columns:repeat(5,1fr); grid-template-rows:repeat(5,1fr); gap:4px`），16 個外圈格用 `grid-column`/`grid-row` 直接定位（比照 PC Figma 座標），中央 3x3 (`grid-column:2/span 3; grid-row:2/span 3`) 放一個內部的「菱形」子容器：
  - 菱形內部用 `clip-path` 畫出左/右三角與上/下梯形（四色），中央再疊一個 2x2 grid 放 Big/Small/Odd/Even 四顆按鈕。
  - 每格按鈕內容：`option.name` 對應的 i18n 文字（上排大字）+ 賠率（`option.payoutRate ?? '--'`，下排小字）。
  - 每格 `:class="{ selected: selected.includes(cell.optionId) }"`，`@click="emits('toggle', cell.optionId)"`。同一個 `optionId`（例如 `NIM_3_4`）出現在兩個格位時，只要 `selected` 陣列判斷邏輯一致，兩個格位會同步反白，符合「代表同一注別」的語意。
- RWD：`@media (max-width:768px)` 調整 `grid-template-columns`/字級/padding，讓外圈欄寬與中央菱形寬度符合 H5 稿（378px 卡片寬）比例；不需要另外拆一份 DOM，比照 `bet-place-fish-prawn-crab.vue`／`bet-place.vue` 既有「同一份 template 用 media query 改樣式」的作法。
- Odds 顯示 `--`（賠率未串接時）：模板內用 `{{ option.payoutRate ?? '--' }}`，不特別做 loading 狀態。

## 狀態機：`src/views/game/ph/composables/useBetPlace.js`

比照 `isFPC`/`fpcSelections`/`toggleFPCOption`/`fpcSelectionData` 這組 pattern（116~130 行、548~553 行），新增對稱的一組：

因為 FanTan 沒有「單一 playStyle id」可判斷（它一次涵蓋 18 個 id），沿用 FPC 的判斷方式（`props.playStyle?.id === 'FPC'`）行不通。改成由 `ph/index.vue` 傳一個明確的旗標 prop，例如 `:is-fan-tan="selectedGame?.id === 'fanTan'"` 到 `BetPlaceComponent` → `useBetPlace(props, emits)`，`isFanTan = computed(() => props.isFanTan)`。（`isFPC`/`isBSOE` 目前是用 `props.playStyle?.id` 判斷是因為 FPC/BSOE 各自「一個 tab 對應一個 playStyle id」；FanTan 「一個 tab 對應 18 個 id」不符合這個假設，所以需要多一個顯式旗標，這是與既有兩個先例的唯一結構性差異，其餘全部沿用。）

- `fanTanSelections = ref([])`（選中的 id 陣列，比照 `fpcSelections`）。
- `fanTanOptionByIdMap = computed(() => new Map((props.betOptions || []).map(o => [o.id, o])))`。
- `fanTanSelectionData = computed(() => ({ groups: [...], combinations: fanTanSelections.value.map(id => { const option = fanTanOptionByIdMap.value.get(id); return { key:id, number:id, combination:id, label:t(option?.name || id), playStyle: option }; }) }))` — 這裡把 `option`（含 `payoutRate`/`betOdd`）整包塞進 `combination.playStyle`，讓 `ph/index.vue` 既有的 `getCombinationOdds`/`getCombinationPlayStyle`（已支援讀取 `item.playStyle` 覆寫）不用改就能拿到「每格各自賠率」。
- `toggleFanTanOption(id)`：加入/移除 `fanTanSelections`，呼叫 `emitSelectionChange()`。
- `emitSelectionChange()`：在 `isFPC`/`isBSOE` 判斷之後、`isOneDigitExactRegular` 之前，插入 `if (isFanTan.value) { emit("change", fanTanSelectionData.value); return; }`。
- `clearCurrentSelection()`：`isFPC`/`isBSOE` 那組 `else if` 鏈中插入 `else if (isFanTan.value) { fanTanSelections.value = []; emitSelectionChange(); }`。
- `digitCount/resultNumberCount/playStyleKey` 的大 watch（1164 行起）：仿照 `isFPC`/`isBSOE` 的提早 return，插入 `if (isFanTan.value) { fanTanSelections.value = []; emitSelectionChange(); return; }`。
- `command` watcher的 `remove-one` 分支：仿照 `isFPC` 插入
  ```js
  if (isFanTan.value && command.targetKey === playStyleKey.value) {
      fanTanSelections.value = fanTanSelections.value.filter((item) => item !== command.value);
      emitSelectionChange();
      return;
  }
  ```
- 於 `return {...}` 匯出物件加入 `isFanTan, fanTanSelections, toggleFanTanOption`。

## `bet-place.vue` 接線

- `defineProps` 新增 `isFanTan: { type: Boolean, default: false }`，並與其他既有 props 一起丟進 `useBetPlace(props, emits)`（composable 已整包接收 `props`，免改函式簽名）。
- 模板最上方（`isFPC`/`isBSOE` 之後）新增：
  ```vue
  <BetPlaceFanTan
      v-else-if="isFanTan"
      :options="props.betOptions"
      :cell-layout="props.cellLayout"
      :selected="fanTanSelections"
      @toggle="toggleFanTanOption"
  />
  ```
- `defineProps` 需新增 `cellLayout: { type: Array, default: () => [] }`（把 gameModel.js 的 `fanTanGame.cellLayout` 傳下去，維持「gameModel.js 是唯一資料源」的既有原則）。
- import `BetPlaceFanTan from "./bet-place-fantan.vue"`。

## `ph/index.vue` 接線

- `<BetPlaceComponent>` 呼叫新增兩個 prop：
  ```vue
  <BetPlaceComponent
      ...
      :bet-options="selectedGame?.betOptions"
      :cell-layout="selectedGame?.cellLayout"
      :is-fan-tan="selectedGame?.id === 'fanTan'"
      ...
  />
  ```
- 其餘（`regularSelectionsByPlayStyle` 購物車分桶、`shouldShowInlineBetSummary`/`shouldShowHiddenBetSummary`、`getBetContent`/`createPhBetList`）**不需要改**：因為 `FANTAN_OPTIONS` 每筆 `type: "regular"`，`selectedPlayStyle`（`currentPlayStyles` 陣列裡任一筆，UI 上不會真的用來切換，只是拿第一筆當「目前 tab 的 playStyle 代表」）也會是 `type:'regular'`，會自然落入既有 `isRegularPlayStyle` 分支，走跟 FishPrawnCrab 一樣的「累積購物車 + 底部/側邊 BetCart」流程，不用特別像 BSOE 那樣獨立成 inline summary。`getBetContent` 對非 `1D_POSITION`/`BSOE` 的 playStyle 預設回傳 `number`（即 `combination.number`，也就是我們的 `id`，如 `NIM_3_4`），本來就符合需求，不用改。

## 驗證方式

1. 瀏覽器 console 對 Pinia `lottery` store 注入 mock 的 `lotteryDetail`（`lotteryCategory:'PH'`、非 `PH_2D/3D/4D/6D_LOTTO` 的 `lotteryCode`），切到 FanTan tab，確認：
   - 24 個格位依照上表位置正確渲染（含菱形四色三角/橫幅、中央 2x2 Big/Small/Odd/Even），賠率欄未接資料時顯示 `--`。
   - 點選任一格會反白，若該 id 在兩個位置出現（例如 `NIM_3_4`）兩個格子需同步反白。
   - 點選多格後購物車（`BetCartComponent`/`BetCartDrawer`）正確列出每一筆、金額可各自調整、賠率各自不同（驗證 `combination.playStyle` 覆寫有生效）。
   - 購物車「✕」移除單筆、清空全部，皆能正確回退格位反白狀態。
   - 切到其他 tab（4D/3D/FishPrawnCrab）再切回 FanTan，選擇狀態不互相污染。
2. 手動在 `lotteryStore.lotteryDetail.playStyleResList` 塞入 `{ playStyleCode:'FAN_4', betOdd: 3.57 }` 等資料，確認 `attachPlayStyleRates` 擴充後 `betOptions` 上能正確帶出賠率並顯示在格子上。
3. 依 Figma H5 尺寸（378px 卡片寬）用瀏覽器縮小視窗驗證 RWD 版面與設計稿一致。
4. `pnpm build:dev:ph` 跑一次完整 build，確認新元件與 gameModel.js 改動沒有編譯錯誤。
