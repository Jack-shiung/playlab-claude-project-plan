# FanTan 籌碼快捷投注（取代目前的點擊 toggle 選號）

## Context

FanTan 目前的投注方式是「點格子 = toggle 選中/取消」，選中後在購物車裡固定以數量 1 累加一筆。使用者現在要求改成**籌碼快捷投注**（casino 常見的下注方式）：

> Figma: `node-id=7400-126083`（chip 選擇區塊 UI 規格）
> 競品參考：`https://www.winph7.com/seaLottery` → FanTan 分頁（使用者已在 Chrome tab 開著）已經有完整可互動的版本，行為已實測確認。

1. 先選好籌碼面額，接著點畫面上要投注的格子，就會把該籌碼的金額**累加**進該格位的下注金額（不是 toggle，是每點一次都加一次）。
2. 籌碼可以自訂新增（面額 + 顏色）。
3. 點選的投注項目要跟購物車即時連動，購物車顯示的是「目前已累加的金額」。

使用者也在這輪明確回覆兩個關鍵決策（已用 AskUserQuestion 確認）：
- **購物車的 +/- 與手動輸入金額仍要可編輯，且要跟棋盤格雙向同步**（不是「購物車唯讀，只能靠籌碼加」）。
- 籌碼面額預設用 **1 / 5 / 10 / 20 / 50 / 100**（Figma 前 5 個面額 1/5/10/20/50 之外，多加一個常見的 100；使用者仍可用「+」自訂更多面額）。

## 已確認的現況（本輪研究結果）

### Figma chip 區塊規格（`node-id=7400-126083`，master component `Chip` node `6539:59827`）
- 整排 chip 容器：flex row、`gap:12px`、`padding:12px`、背景 `#F3F8FC`、`border-radius:12px`。
- 每顆籌碼 50×50px，圓形撲克籌碼造型（白色中心圓 + 外圈鋸齒紋），面額文字置中、**DIN Pro Black 16px**、顏色 `#3D3D3D`。
- 排列：5 個固定面額籌碼 → 使用者自訂的籌碼（會帶一個右上角的紅色「−」刪除徽章，24×24px，`top:-4px; right:-4px`）→ 一個綠色圓形「+」新增按鈕（24×24px）→ 藍色漸層「Confirm」按鈕（116×40px）。
- 自訂籌碼流程：點「+」→ 彈出一個色票 popover（`372×52px`，浮動於 chip 列下方，`border:1px solid #0099FF`、背景 `#F3F8FC`、`border-radius:12px`）→ 內含 9 個 20×20px 圓形色票（deep red / orange / amber / sky blue / green / indigo / purple / pink / gray）+ 一個 60×36px 全圓角「OK」藍底按鈕 → 選好顏色後，新籌碼會直接以該顏色的圓環樣式出現在 chip 列裡，面額欄位顯示一個文字游標（`_` + 閃爍 caret）等待輸入數字 → 同樣帶紅色刪除徽章可以在確認前取消。

### 競品 winph7 FanTan 實測行為（已在瀏覽器操作驗證）
- 底部固定一排籌碼（10/50/100/300/700/自訂.../設定齒輪圖示），目前選中的籌碼有底線高亮。
- **點一次格子 = 該格立刻疊加當前籌碼金額**（實測：選中「10」籌碼，連點同一格兩次，格子上顯示的金額從 `10` 累加成 `20`，購物車同步顯示 `Stake: 20`）。
- 每個「已下注」的格子上會直接顯示一個小輸入框（例如「3 Fan」下面顯示 `10`），格子本身也帶一個小圓點指示器；沒下注的格子維持原本純文字。
- 購物車依類別分組（Fan / Kwok / Nim / BSOE），每筆有 +/- 與 `Stake: X` 顯示；這證實購物車本身仍是可編輯、即時反映累加金額的。
- 齒輪圖示點下去會進入「編輯模式」：畫面變暗、非固定面額的自訂籌碼上會出現刪除徽章，同時齒輪變成「+」可以再新增。

### 現有程式碼相關現況
- **`useBetPlace.js`**：`fanTanSelections = ref([])` 是「已選 id 的陣列」（toggle 語意，見 134-179 行）；`fanTanSelectionData.combinations` 目前每筆都沒有帶 `amount`（購物車靠自己的 `rowAmounts` 補預設值 1）。`toggleFanTanOption(id)`（約 609-614 行）、`clearCurrentSelection()` 內的 reset（1207-1209 行）、`digitCount/resultNumberCount/playStyleKey` 大 watch 的 reset（1237-1241 行）、`command` watcher 的 `remove-one` 分支（1279-1283 行）都直接操作這個陣列，匯出物件（1357-1359 行）也匯出 `toggleFanTanOption`。
- **`bet-place.vue`**：`<BetPlaceFanTan :selected="fanTanSelections" @toggle="toggleFanTanOption" />`（8-13 行）。
- **`bet-place-fantan.vue`**：`selected`（Array）prop，6 處 `selected.includes(id)` 判斷 selected 樣式（ring 格、4 個 fan 按鈕、bsoe 屬性格），6 處 `emits('toggle', id)`。目前完全沒有「顯示金額」的 UI。
- **`bet-cart.vue`**（購物車，FanTan 與其他玩法共用）：
  - `getRowKey(row)` 對 FanTan 而言就是 `option.id`（因為 `fanTanSelectionData` 把 `key` 設成 `option.id`）。
  - `getRowAmount(row) = rowAmounts.value[key] || row?.amount || bulkAmount.value || stakeValue.value`；`rowAmounts` 是購物車自己內部的 map，只在 `watch(rows,...)`（首次出現時）用 `row.amount` 補預設值，之後 `row.amount` 的變化不會再覆蓋 `rowAmounts`（會被「seed once」的邏輯遮蔽）。
  - `updateRowAmount`/`updateRowAmountByInput` 直接寫 `rowAmounts`，最終透過 `watch(rowAmountSnapshot,...)` `emit("amounts-change", ...)` 往上送給 `ph/index.vue` 的 `betAmounts`。
  - `watch(stakeValue,...)` 會把**所有**列的金額整批覆寫成新的 stake 值。
- **`ph/index.vue`**：`getCombinationAmount(item) = betAmounts.value[key] ?? item.amount ?? stake.value`；`betAmounts` 只由 `handleBetAmountsChange`（綁在 `bet-cart.vue`/`bet-cart-drawer.vue` 的 `@amounts-change`）寫入。目前沒有任何地方讓「棋盤格點擊」直接影響金額——這正是這次要打通的路徑。既有的 `betPlaceCommand`/`sendBetPlaceCommand(type, value, targetKey)` 泛用指令通道（`remove-one`/`clear-all`/`clear-selection`/`generate-lucky-number`）已經是「購物車操作 → 往下送指令給 `useBetPlace.js`」的既有機制，可以直接沿用來做「購物車編輯 → 同步回棋盤格」。
- **`gameModel.js`**：`FANTAN_OPTIONS` 每筆都有 `variant`（`fan-left`/`fan-top`/`fan-right`/`fan-bottom`/`kwok`/`nim`/`bsoe`），這是唯一「只有 FanTan 注別才有」的欄位，可以拿來當作 `bet-cart.vue` 判斷「這筆是不是 FanTan 列」的依據，不用額外加欄位。

## 設計：金額改為「棋盤格與購物車雙向同步的單一真相」

核心決策：**FanTan 每一筆注的金額只有一個真相來源 `fanTanSelections`（`useBetPlace.js` 裡的 map，`id → amount`）**，棋盤格點擊（加籌碼）與購物車 +/- ／手動輸入都是這個真相的兩個寫入入口，彼此透過既有的 `change` emit（棋盤格 → 購物車）與 `command` 通道（購物車 → 棋盤格）同步，不新增第二套 prop 通道。

### 1. `src/views/game/ph/composables/useBetPlace.js`

- `fanTanSelections` 從 `ref([])` 改成 `ref({})`（map：`id → amount`）。
- `fanTanSelectedOptions`：改成 `Object.keys(fanTanSelections.value)` 取代 `fanTanSelections.value`（陣列 map），其餘排序邏輯（`getFanTanGroupRank`）不變。
- `fanTanSelectionData.combinations`：每筆多帶 `amount: fanTanSelections.value[option.id]`（這是關鍵——讓購物車一開始就能拿到正確的即時金額，不用再靠 `bulkAmount`/`stakeValue` 猜預設值）。
- 新增 `addFanTanAmount(id, amount)`：
  ```js
  const addFanTanAmount = (id, amount) => {
      const increment = Number(amount) || 0;
      if (increment <= 0) return;
      fanTanSelections.value = {
          ...fanTanSelections.value,
          [id]: (fanTanSelections.value[id] || 0) + increment,
      };
      emitSelectionChange();
  };
  ```
- 新增 `setFanTanAmount(id, amount)`（給購物車編輯回寫用，內部呼叫，不需要匯出給 `bet-place.vue`）：
  ```js
  const setFanTanAmount = (id, amount) => {
      const nextAmount = Math.max(0, Math.floor(Number(amount) || 0));
      if (nextAmount <= 0) {
          const { [id]: removed, ...rest } = fanTanSelections.value;
          fanTanSelections.value = rest;
      } else {
          fanTanSelections.value = { ...fanTanSelections.value, [id]: nextAmount };
      }
      emitSelectionChange();
  };
  ```
- `clearCurrentSelection()` 與大 watch 的 reset：`fanTanSelections.value = []` 改成 `fanTanSelections.value = {}`（2 處）。
- `command` watcher：
  - `remove-one` 分支改成刪除 key（而不是 `.filter`）：
    ```js
    if (isFanTan.value && command.targetKey === playStyleKey.value) {
        const { [command.value]: removed, ...rest } = fanTanSelections.value;
        fanTanSelections.value = rest;
        emitSelectionChange();
        return;
    }
    ```
  - 新增 `set-amount` 分支（購物車 +/- 或手動輸入觸發）：
    ```js
    if (command.type === "set-amount" && isFanTan.value && command.targetKey === playStyleKey.value) {
        setFanTanAmount(command.value.id, command.value.amount);
        return;
    }
    ```
    （放在既有 `if (command.type === "remove-one" ...)` 區塊之後、`clear-selection`/`clear-all` 之前即可，不影響其他玩法的指令分支。）
- 匯出物件：把 `toggleFanTanOption` 換成 `addFanTanAmount`（`setFanTanAmount` 不需要匯出，只在 command watcher 內部使用）。

### 2. `src/views/game/ph/components/bet-place.vue`

- 解構 `useBetPlace(...)` 的地方把 `toggleFanTanOption` 換成 `addFanTanAmount`。
- 模板：
  ```vue
  <BetPlaceFanTan
      v-else-if="isFanTan"
      :options="props.betOptions"
      :amounts="fanTanSelections"
      @add-amount="addFanTanAmount"
  />
  ```
  （`emits('add-amount', id, amount)` 對應 `addFanTanAmount(id, amount)` 剛好兩個位置參數，不需要包物件。）

### 3. `src/views/game/ph/components/bet-place-fantan.vue`（主要改動）

- Props 把 `selected`（Array）改成 `amounts`（Object，預設 `{}`）；6 處 `selected.includes(cell.id)` 改成 `Boolean(amounts[cell.id])`；6 處 `emits('toggle', cell.id)` 改成呼叫 `handleCellClick(cell)`。
- 每個格子在 `amounts[cell.id]` 有值時，額外顯示一個金額徽章（沿用目前 `.selected` 的金色外框/box-shadow 當作「已下注」視覺，再加一小行文字顯示目前金額，例如 `<span v-if="amounts[cell.id]" class="bet-place__fantan-cell-amount">{{ amounts[cell.id] }}</span>`）。
- 新增 chip 區塊（放在棋盤格下方，符合 Figma 位置）：
  - `PRESET_CHIP_AMOUNTS = [1, 5, 10, 20, 50, 100]`，每個面額配一個固定顏色（沿用 Figma 色票：紅/橘/琥珀/藍/綠/... 依序），`removable:false`。
  - `customChips = ref([])`：使用者自訂的籌碼 `{id, amount, color}`，`removable:true`。
  - `chips = computed(() => [...presets, ...customChips.value])`；`activeChipId = ref(第一顆的 id)`。
  - 點一顆籌碼 → `activeChipId.value = chip.id`（單選，視覺上用外框/勾選標示目前選中的籌碼，比照 Figma `showCheck` 的概念）。
  - `handleCellClick(cell)`：
    ```js
    const activeChip = computed(() => chips.value.find((chip) => chip.id === activeChipId.value));
    const handleCellClick = (cell) => {
        if (!activeChip.value?.amount) return;
        emits("add-amount", cell.id, activeChip.value.amount);
    };
    ```
  - 自訂籌碼：一個「+」按鈕開啟一個小 popover（比照 Figma：色票列 + 一個金額輸入框 + 「Confirm」按鈕），確認後 push 進 `customChips` 並設為 `activeChipId`；每個自訂籌碼右上角有一個小「×」刪除徽章（比照 Figma 的紅色刪除角標），點擊直接從 `customChips` 移除（若移除的正好是目前選中的籌碼，`activeChipId` fallback 回第一個 preset）。
  - 這個 popover／色票列不需要用到 Figma 裡「輸入中顯示游標」那種細節，直接用一個 `<input type="number">` 即可，重點是行為（選色 + 打金額 + 確認）對齊，不需要像素級複刻游標動畫。

### 4. `src/views/game/ph/components/bet-cart.vue`（購物車，僅新增 FanTan 專屬分支，其餘玩法邏輯不動）

- 新增判斷式：`const isFanTanRow = (row) => Boolean(row?.playStyle?.variant);`（只有 `FANTAN_OPTIONS` 的項目有 `variant` 欄位，其餘玩法的 `playStyle` 不會有這個欄位，天然不會誤判）。
- `getRowAmount(row)`：FanTan 列直接讀 `row.amount`（這是 `fanTanSelectionData` 裡的即時累加值，永遠是最新的），略過 `rowAmounts`/`bulkAmount`/`stakeValue`：
  ```js
  const getRowAmount = (row) => {
      if (isFanTanRow(row)) return Math.max(0, Number(row?.amount) || 0);
      return rowAmounts.value[getRowKey(row)] || row?.amount || bulkAmount.value || stakeValue.value;
  };
  ```
- `updateRowAmount(row, step)` 與 `updateRowAmountByInput`：FanTan 列改成 emit 新事件 `set-fantan-amount`（不寫本地 `rowAmounts`），讓變動透過既有指令通道流回 `useBetPlace.js`：
  ```js
  const updateRowAmount = (row, step) => {
      if (isFanTanRow(row)) {
          emit("set-fantan-amount", { key: getRowKey(row), amount: Math.max(0, getRowAmount(row) + step) });
          return;
      }
      const rowKey = getRowKey(row);
      rowAmounts.value = { ...rowAmounts.value, [rowKey]: Math.max(1, getRowAmount(row) + step) };
  };
  ```
  `updateRowAmountByInput` 同樣邏輯（解析輸入的數字後，FanTan 列 emit `set-fantan-amount`，其餘玩法維持寫 `rowAmounts`）。
- `watch(rows, ...)`（首次出現補預設值）與 `watch(stakeValue, ...)`（全量覆寫）這兩個既有 watcher，內部逐列迴圈時都加一行 `if (isFanTanRow(row)) return;` 直接跳過，避免對 FanTan 列做不必要、甚至互相打架的 `rowAmounts` 寫入。
- 新增 `defineEmits` 項目：`"set-fantan-amount"`。
- **模板完全不用改**：`+`/`-`/輸入框都還是呼叫既有的 `updateRowAmount`/`updateRowAmountByInput`，分支邏輯全部包在這幾個函式內部，對其他玩法的購物車行為 100% 不變。

### 5. `src/views/game/ph/components/bet-cart-drawer.vue`

- 這支只是包一層 `<BetCartComponent>`，比照其他事件（`remove-item`/`amounts-change`...）的既有轉發方式，新增 `@set-fantan-amount="emit('set-fantan-amount', $event)"` 並在 `defineEmits` 加上這個事件名稱。

### 6. `src/views/game/ph/index.vue`

- `<BetCartComponent>`／`<BetCartDrawer>` 新增 `@set-fantan-amount="handleSetFanTanAmount"`。
- 新增：
  ```js
  const handleSetFanTanAmount = ({ key, amount }) => {
      sendBetPlaceCommand("set-amount", { id: key, amount }, createPlayStyleKey());
  };
  ```
  沿用既有的 `betPlaceCommand`/`sendBetPlaceCommand` 泛用指令通道（跟 `remove-one`/`clear-all` 同一套機制），不需要新增 prop 往下傳。
- 其餘（`getCombinationAmount`/`createPhBetList`/`betAmounts`）不需要改：因為 FanTan 的 `combinations[].amount` 現在永遠是即時值，`betAmounts` 這條既有路徑即使也寫入同樣的值也不會衝突。

### 7. i18n

- 視實作需要補幾個新字串（例如自訂籌碼 popover 的金額輸入框 placeholder、確認按鈕文字），數量很小，實作時直接沿用既有的 `en.js`/`th.js` 慣例補齊即可，不另外列出。

## 影響範圍確認

- 只有 FanTan 會走新的「籌碼累加」模型；其他玩法（4D/3D/2D/1D、FishPrawnCrab、BSOE）的選號/購物車行為完全不受影響，因為：
  - `useBetPlace.js` 的改動全部包在 `isFanTan` 分支內。
  - `bet-cart.vue` 的改動全部用 `isFanTanRow(row)`（只有 FanTan 的 `playStyle.variant` 存在）做判斷，其餘列走原本邏輯，模板不變。

## 驗證方式

1. 瀏覽器 console mock `lotteryStore.lotteryDetail`（沿用先前驗證流程：`lotteryCode: 'LAOS_LOTTO'` 這類會走 `EXTRA_GAMES` 的碼），切到 FanTan：
   - 確認底部出現 6 個預設籌碼（1/5/10/20/50/100），預設選中第一個。
   - 選一個籌碼（例如 10），點同一格兩次，格子上的金額徽章要從 `10` 變 `20`，購物車對應那筆的 `Stake` 也要同步是 `20`。
   - 用「+」新增一個自訂籌碼（挑顏色 + 輸入金額，例如 250），選中它後點另一格，該格金額要正確顯示 `250`；刪除這顆自訂籌碼後，`activeChip` 要 fallback 回第一個預設籌碼。
   - 在購物車用 `+`/`-`／手動輸入改某一筆金額，棋盤格上對應格子的金額徽章要同步更新（雙向同步）；改到 0 或用「×」移除，格子要恢復成未下注狀態。
   - 切到其他分頁（4D/FishPrawnCrab）確認選號與購物車行為完全沒有變化（沒被 FanTan 的改動波及）。
2. `pnpm build:dev:ph` 跑一次完整 build，確認沒有編譯錯誤。
