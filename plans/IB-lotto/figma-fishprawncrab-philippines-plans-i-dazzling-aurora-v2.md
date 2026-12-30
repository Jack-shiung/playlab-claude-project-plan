# FishPrawnCrab 收斂重構：統一狀態管理、通用掛載點、資料下沉

## Context

FishPrawnCrab 玩法（新增於 `src/constants/ph/gameModel.js` + `src/views/game/ph/components/bet-place-fish-prawn-crab.vue`）目前已經實作完成並在 dev 環境驗證可運作（tabs 顯示、圖示多選、購物車、賠率計算皆正常）。但當初是用「獨立於既有機制之外」的方式快速做出來的，有三處跟既有架構脫節，現在要收斂：

1. `bet-place-fish-prawn-crab.vue` 自己管理了一份完整的選號狀態機（`selected` ref、`playStyleKey` 計算、`emitChange`、監聽 `command` 的 `clear-selection`/`clear-all`/`remove-one`），這跟 `src/views/game/ph/composables/useBetPlace.js` 裡既有的、給其他所有數字玩法用的狀態機（`playStyleStateMap`、`clearCurrentSelection`、`emitSelectionChange`、同一組 command 監聽）是兩套平行邏輯。應該收斂成一套，讓 FishPrawnCrab 的選號狀態也交給 `useBetPlace.js` 統一管理，`bet-place-fish-prawn-crab.vue` 變成單純的展示元件。
2. `gameModel.js` 裡的 `withFishPrawnCrab(model) => [...model, fishPrawnCrabGame]` 命名綁死了 FishPrawnCrab，之後如果要再掛第二個非數字玩法（例如 FanTan），現在的寫法要嘛得再包一層、要嘛得改名字。應該改成通用的「附加額外玩法」機制，未來新玩法只要加進一個陣列即可，不用再動 `getLottoModel()` 的任何分支或再次改名。
3. `bet-place-fish-prawn-crab.vue` 目前把三個圖示（魚/蝦/蟹的 id、圖片路徑、hover 顏色）寫死在元件內部的 `ICON_OPTIONS`，跟 `gameModel.js` 裡 `fishPrawnCrabGame.iconOptions`（目前只有 `id`/`image`，缺 `color`）是兩份重複的資料源。應該讓 `gameModel.js` 成為唯一資料源，往下透過 props 傳給元件使用，元件不再自己宣告資料。

三點目標一致：**讓 FishPrawnCrab 完全長成「既有數字玩法在用的同一套管線」的形狀**，只是在最後一步用圖示 UI 取代數字 UI，而不是自成一格的旁支。

## 現況（已讀原始碼確認）

- **`src/constants/ph/gameModel.js`**
  - 295-313 行：`fishPrawnCrabGame` 常數，含 `isIconPick: true`、`iconOptions: [{id, image}, ...]`（無 `color`）、`playStyle.fishPrawnCrab`（`id: 'FPC'`, `type: 'regular'`）。
  - 314 行：`const withFishPrawnCrab = (model) => [...model, fishPrawnCrabGame];`
  - 443-476 行 `getLottoModel()`：4 處呼叫 `withFishPrawnCrab(normalizeNonPhPlayStyles(...))`（`isPhLottoCode` 為 true 的第一分支不呼叫，維持排除）。
  - `grep` 全專案確認 `withFishPrawnCrab`/`fishPrawnCrabGame` 只在這支檔案內被使用，改名/重構不影響其他檔案。

- **`src/views/game/ph/index.vue`**
  - 32-39 行呼叫 `<BetPlaceComponent :digit-count :position-labels :result-number-count :play-style="selectedPlayStyle" :command="betPlaceCommand" @change="handleBetPlaceChange" />`，**目前沒有把 `selectedGame.iconOptions` 傳下去**——這是 `bet-place-fish-prawn-crab.vue` 得自己寫死資料的原因。

- **`src/views/game/ph/components/bet-place.vue`**
  - 2-7 行：`<BetPlaceFishPrawnCrab v-if="props.playStyle?.id === 'FPC'" :play-style="props.playStyle" :command="props.command" @change="emits('change', $event)" />`——直接把整包 command/change 轉發，等於繞過 `useBetPlace(props, emits)` composable。
  - 321 行起 `defineProps`：目前只有 `digitCount`/`positionLabels`/`resultNumberCount`/`playStyle`/`command`，沒有 `iconOptions`。
  - 339-392 行：`useBetPlace(props, emits)` 解構出一大串既有數字玩法用的 computed/方法（`isTwoDigitRegular`、`isOneDigitExactRegular`……），FishPrawnCrab 完全沒有經過這裡。

- **`src/views/game/ph/composables/useBetPlace.js`**（1223 行）
  - 78-116 行：一系列 `isXxxLayout`/`isSinglePlayStyle` 等 computed，依 `props.playStyle?.type`/`digitCount` 判斷要走哪種版面。
  - 149-151 行：`playStyleKey = computed(() => props.playStyle ? \`${id}-${type}\` : "default")`——跟 FishPrawnCrab 元件裡自己算的 `playStyleKey` 邏輯一模一樣，應該共用這份。
  - 463-504 行 `emitSelectionChange()`：依序判斷各種版面型態，呼叫 `emit("change", ...)`，是所有版面共用的送出出口。
  - 1077-1095 行 `clearCurrentSelection()`：依 `playStyle.type` 清空選號，是 `clear-selection`/`clear-all` 共用的清空邏輯。
  - 1097-1116 行：依 `[digitCount, resultNumberCount, playStyleKey]` 變化，套用/快照 `playStyleStateMap`——數字玩法用來記住「切換 play style 時保留/清空已選號碼」的機制。
  - 1118-1161 行：`watch(() => props.command, ...)` 處理 `remove-one`/`clear-selection`/`clear-all`/`generate-lucky-number`——跟 FishPrawnCrab 元件裡的 command watcher是重複邏輯。
  - 1168-1222 行：composable 對外 return 的介面清單。

- **`src/views/game/ph/components/bet-place-fish-prawn-crab.vue`**（使用者已手動加上 hover 顏色功能）
  - 目前自帶 `ICON_OPTIONS`（含 `color`）、`selected` ref、`playStyleKey` computed、`emitChange`、`toggle`、獨立的 `command` watcher、獨立的「切換 playStyleKey 時清空」watcher。

## 重構規劃

### 1. `gameModel.js`：通用化「附加額外玩法」機制（對應需求 2）

```js
// 314 行原本的 withFishPrawnCrab 改為：
const EXTRA_GAMES = [fishPrawnCrabGame];
const withExtraGames = (model) => [...model, ...EXTRA_GAMES];
```

`getLottoModel()` 裡 4 處 `withFishPrawnCrab(...)` 全部改呼叫 `withExtraGames(...)`。之後如果要加 FanTan 之類的新玩法，只需要：
1. 定義新的 `fanTanGame` 常數（比照 `fishPrawnCrabGame` 的形狀：`isIconPick`/其他新旗標、`iconOptions` 或對應的展示資料、`playStyle`）。
2. 把它加進 `EXTRA_GAMES = [fishPrawnCrabGame, fanTanGame]`。
不需要再碰 `getLottoModel()` 的任何 if 分支，也不需要再想名字。

同時把 `fishPrawnCrabGame.iconOptions` 補上 `color` 欄位（對應需求 3，見下）：
```js
iconOptions: [
    { id: "FISH", image: "/static/images/lottery/FISH_LOTTO.webp", color: "#0C3EBD" },
    { id: "PRAWN", image: "/static/images/lottery/PRAWN_LOTTO.webp", color: "#068831" },
    { id: "CRAB", image: "/static/images/lottery/CRAB_LOTTO.webp", color: "#CC3333" },
],
```
（顏色值取自使用者目前在元件裡手動寫的版本，搬過來維持行為一致。）

### 2. `iconOptions` 往下傳遞（對應需求 3）

- `views/game/ph/index.vue` 第 32-39 行的 `<BetPlaceComponent>` 呼叫新增一個 prop：
  ```vue
  <BetPlaceComponent
      :digit-count="digitCount"
      :position-labels="positionLabels"
      :result-number-count="resultNumberCount"
      :play-style="selectedPlayStyle"
      :icon-options="selectedGame?.iconOptions"
      :command="betPlaceCommand"
      @change="handleBetPlaceChange"
  />
  ```
- `bet-place.vue` 的 `defineProps` 新增 `iconOptions: { type: Array, default: () => [] }`，並把它一併傳給 `useBetPlace(props, emits)`（composable 已經整包收 `props`，不需要額外改函式簽名）以及轉發給 `<BetPlaceFishPrawnCrab :options="props.iconOptions" ... />`。
- `bet-place-fish-prawn-crab.vue` 刪除自帶的 `ICON_OPTIONS` 常數，改吃 `options` prop（見下方元件重寫）。

### 3. 選號狀態收斂進 `useBetPlace.js`（對應需求 1）

在 `useBetPlace.js` 裡新增（緊鄰其他 `isXxx` 判斷旁，例如 116 行 `isSinglePlayStyle` 之後）：

```js
const isIconPick = computed(() => Boolean(props.iconOptions?.length));
const iconSelections = ref([]);
const iconSelectionData = computed(() => ({
    groups: iconSelections.value.map((id) => ({ name: id, numbers: [id], count: 1 })),
    combinations: [...iconSelections.value],
}));
const toggleIconOption = (id) => {
    iconSelections.value = iconSelections.value.includes(id)
        ? iconSelections.value.filter((item) => item !== id)
        : [...iconSelections.value, id];
    emitSelectionChange();
};
```

`emitSelectionChange()`（463 行起）最前面加一個分支（放在最前面，優先於其他判斷，因為 FishPrawnCrab 的 `playStyle.type` 也是 `"regular"`，會被後面的 `isRegularLayout` 分支誤判）：
```js
if (isIconPick.value) {
    emit("change", iconSelectionData.value);
    return;
}
```

`clearCurrentSelection()`（1077 行起）比照，最前面加：
```js
if (isIconPick.value) {
    iconSelections.value = [];
} else if (props.playStyle?.type === "regular") {
    ...原本邏輯...
```

`command` watcher（1118 行起）處理 `remove-one` 的區塊，在既有的 `props.playStyle?.type === "regular"` 判斷之前，先攔截 icon-pick 的狀況：
```js
if (command.type === "remove-one" && command.value) {
    if (isIconPick.value && command.targetKey === playStyleKey.value) {
        iconSelections.value = iconSelections.value.filter((item) => item !== command.value);
        emitSelectionChange();
        return;
    }
    if (command.targetKey === playStyleKey.value && props.playStyle?.type === "regular") {
        ...原本邏輯...
```

主要的 `[digitCount, resultNumberCount, playStyleKey]` watcher（1097 行起）最前面加：
```js
if (isIconPick.value) {
    iconSelections.value = [];
    emitSelectionChange();
    return;
}
```
（FishPrawnCrab 目前只有一種 play style 變體「Regular」，不需要比照數字玩法做 `playStyleStateMap` 式的跨變體記憶，切換就清空即可，避免為了單一變體過度設計。）

最後把 `isIconPick`、`iconSelections`、`toggleIconOption` 加進 1168 行起的 return 物件，讓 `bet-place.vue` 可以解構取用。

### 4. `bet-place.vue` 改用 composable 提供的狀態（取代直接轉發）

```vue
<BetPlaceFishPrawnCrab
    v-if="isIconPick"
    :options="props.iconOptions"
    :selected="iconSelections"
    @toggle="toggleIconOption"
/>
<div v-else-if="isResultNumberTwoDigitRegular" ...>
```
`isIconPick`/`iconSelections`/`toggleIconOption` 從 339-392 行既有的 `useBetPlace(props, emits)` 解構清單裡一併取出（跟其他既有的解構項目放在一起）。原本的 `v-if="props.playStyle?.id === 'FPC'"` 和直接轉發 `command`/`change` 的寫法整個移除——不再需要，因為 command 處理已經統一在 composable 裡完成。

### 5. `bet-place-fish-prawn-crab.vue` 簡化為純展示元件

```vue
<template>
    <div class="bet-place__fish-prawn-crab">
        <button
            v-for="option in options"
            :key="option.id"
            type="button"
            :style="{ '--fpc-hover-color': option.color }"
            class="bet-place__fpc-btn app-bg-react hover:outline hover:outline-4 shadow-md"
            :class="{ selected: selected.includes(option.id) }"
            @click="emits('toggle', option.id)"
        >
            <img class="bet-place__fpc-btn-img" :src="option.image" :alt="`img_${option.id}`" />
        </button>
    </div>
</template>
<script setup>
defineProps({
    options: { type: Array, default: () => [] },
    selected: { type: Array, default: () => [] },
});
const emits = defineEmits(["toggle"]);
</script>
<style scoped>
/* 沿用使用者目前寫的樣式，不需改動 */
</style>
```
移除：`ICON_OPTIONS` 常數、`playStyle`/`command` props、`useI18n`、`playStyleKey` computed、`emitChange`、`toggle`（改由父層 `toggleIconOption` 處理）、兩個 `watch`。這支檔案變成跟 `numpad.vue`/`single-bet-input.vue` 同一種「純展示、狀態由 `useBetPlace.js` 驅動」的元件形狀。

## 驗證方式

1. 沿用先前驗證方式：在瀏覽器 console 對 Pinia `lottery` store 注入 mock 的 `lotteryDetail`（`lotteryCategory: 'PH'`, 非 `PH_2D/3D/4D/6D_LOTTO` 的 `lotteryCode`，`playStyleResList` 含 `FPC`），確認：
   - FishPrawnCrab 分頁與圖示（含 hover 顏色）正常顯示，圖示資料來自 `gameModel.js` 而非元件內寫死。
   - 點選圖示可多選、購物車正確累加金額與賠率（回歸先前已驗證過的行為）。
   - 點購物車「✕」移除單筆、「Remove」清空全部，兩者都要能正確反映回圖示的選中狀態（驗證 `useBetPlace.js` 內新的 `remove-one`/`clear-all` 分支）。
   - 切到其他數字玩法（例如 4D/3D）再切回 FishPrawnCrab，確認彼此狀態不互相污染（驗證 `isIconPick` 分支確實在所有共用邏輯的最前面攔截，不會被數字玩法的邏輯誤判）。
2. 確認 `isPhLottoCode` 為 true 的彩票（`PH_2D/3D/4D/6D_LOTTO`）依然不會出現 FishPrawnCrab 分頁（`withExtraGames` 重新命名後行為不變的回歸測試）。
3. `pnpm build:dev:ph` 跑一次完整 build，確認重構後沒有編譯錯誤（沿用先前驗證流程）。
