# 新增「Combinations」玩法（僅 PH Lotto 專屬）

## Context

Figma 提供了 PC（node 7321:95517）與手機（node 7321:96489）兩份設計稿，畫面顯示 PHL Lotto 6D 的分頁列表除了現有的「4 Digits / 3 Digits / 2 Digits / 1 Digit」之外，多了一個新分頁「Combinations」。這個分頁針對彩票的**每一個位數**（6D 就是 1st~6th）各顯示一列，每列有 4 個可疊加點選的按鈕：Big / Small / Odd / Even；下方有共用的 Odds／Stake／Confirm 確認列。使用者已確認三個關鍵決策：

1. 每列 Big/Small/Odd/Even 為**多選（union）**——同一列可同時點選多個屬性，該列可用數字＝所有已選屬性數字集合的聯集。
2. 後端目前**沒有**對應的 playStyleCode／API 契約——本次先做**前端 UI＋展示邏輯**（分頁、位數列、Big/Small/Odd/Even 點選、Total Bet/Will Win 計算、購物車顯示），下注送出串接留待後端提供正式 code 後再接。
3. 這個分頁要出現在 **PH_2D_LOTTO / PH_3D_LOTTO / PH_4D_LOTTO / PH_6D_LOTTO 全部 4 種**，列數＝該彩票總位數（2/3/4/6 列）。

最重要的架構限制：**這個玩法只能出現在真正的「Philippines Lotto」（`isPhLottoCode(detail)` 為 true 的 4 種 code）**，不能透過 `withExtraGames`/`EXTRA_GAMES` 機制外溢到 Hanoi/Laos/Magnum/其他 fallback 分支（那些分支重用同一份 `sixDLotto`/`fourDLotto`/`threeDLotto`/`twoDLotto` 陣列並套用 `normalizeNonPhPlayStyles`）——跟 FishPrawnCrab 的排除邏輯正好相反，FishPrawnCrab 是「PH Lotto 排除、其他都要」，這次是「只有 PH Lotto 才要」。

## 現況調查結果（已讀原始碼確認）

- **`src/constants/ph/gameModel.js`**：`LOTTO_MODEL_BY_CODE`（293-299 行）直接把 `twoDLotto`/`threeDLotto`/`fourDLotto`/`sixDLotto`（86-288 行定義）指派給對應的 PH Lotto code；`getLottoModel()`（445-478 行）先查這個 map（`isPhLottoCode` 為 true 就直接回傳，不經過 `normalizeNonPhPlayStyles`），其餘 fallback 分支才會對同一份陣列跑 `normalizeNonPhPlayStyles` + `withExtraGames`（FishPrawnCrab 就是靠 `withExtraGames` 附加在這些 fallback 分支）。因此**只要把新的「combinations」game 物件直接併入 `LOTTO_MODEL_BY_CODE` 裡各自的陣列（而不是加進 `twoDLotto`/`threeDLotto`/`fourDLotto`/`sixDLotto` 本體），就能精準只出現在 4 種 PH Lotto code**，不影響 fallback 分支。
- **分頁怎麼來的**：`getLottoModel(detail)` 回傳的陣列裡每個 `game` 項目都會變成一個分頁（`src/views/game/ph/index.vue:132-136`：`tabs = lottoGames.map(item => ({name: getLottoGameTabName(...), id: item.id}))`），`getLottoGameTabName`（`gameModel.js:482-488`）在 `isPhLottoCode` 為 true 時直接回傳 `game.name`，所以新 game 的 `name` 就是分頁顯示文字（需要 i18n key，模式跟 `fish-prawn-crab`/`4digits` 等既有 name 一樣走 `t(game.name)`）。
- **Big/Small/Odd/Even 語意已經存在**：`src/views/game/ph/composables/betPlace/constants.js` 的 `QUICK_PICK_MAP`（4-11 行）：`big=[5,6,7,8,9]`、`small=[0,1,2,3,4]`、`odd=[1,3,5,7,9]`、`even=[0,2,4,6,8]`，`QUICK_PICK_OPTIONS`（13-38 行）含 `all`/`big`/`small`/`odd`/`even`/`clear` 六個 key，各自有 i18n `labelKey`。這是既有「1 Digit」玩法（`isOneDigitExactRegular`）在 0-9 選號盤上方的快速篩選按鈕，語意跟 Figma 要的完全一致，可直接重用（Combinations 只需要 big/small/odd/even 四個，不需要 all/clear）。
- **最接近的既有 UI 前例**：`useBetPlace.js` 的 `isOneDigitExactRegular` 分支（91-95 行判斷、71-76 行 `oneDigitExactRegularRenderList`）＋ `bet-place.vue` 82-119 行模板——每個位數（1st/2nd/...）各是一行，上面有 quick-pick 按鈕列，下面是 0-9 選號盤。Combinations 的差異：**沒有下面的 0-9 選號盤**，quick-pick 按鈕本身就是唯一的選取機制，且同一列可疊加多個屬性（既有 quick-pick 用途是「一次性套用到選號盤」的批次操作，不是保留狀態的選取本身）。
- **FishPrawnCrab 是最接近的「新玩法整合」前例**：`isFPC` 在 `useBetPlace.js` 117 行判斷、在 `emitSelectionChange()`（477 行起）、`clearCurrentSelection()`（1103 行起）、`[digitCount, resultNumberCount, playStyleKey]` watcher（1126 行起）、`command` watcher 的 `remove-one` 分支（1153 行起）都是**最先判斷**的分支，且 `bet-place.vue` 的 `v-if="isFPC"` 是模板裡第一個分支（1-7 行）。新玩法必須照同樣的模式，在這些地方都插入最先判斷的分支。
- **購物車渲染完全通用，不需要改**：`index.vue` 的 `getCombinationKey`/`getCombinationNumber`（230-239 行）、`regularCartSelection`（353 行起）都是泛用寫法（`typeof item === 'string' ? item : item.xxx`），只要 `useBetPlace.js` emit 出的 `combinations` 是純數字字串陣列（跟一般「regular」多位數玩法一樣），完全不需要改 `index.vue`/`bet-cart.vue`。
- **下注送出格式其實已經通用支援**：`getBetContent(item, playStyle)`（`index.vue` 291-307 行）在 `playStyle.id !== "1D_POSITION"` 時就是直接回傳數字字串（302-304 行）——這正好是我們新玩法的形狀（N 位數字串），**不需要特別加分支**。真正欠缺的只是後端還沒有這個 `playStyleCode`，所以 `attachPlayStyleRates()`（413-443 行）目前查不到費率／賠率，Confirm 送出後端也會因為 code 不存在而失敗——這是已知、使用者確認接受的暫時限制。
- **笛卡爾積數量爆炸的風險（新發現，需要一個安全上限）**：`bet-summary.vue` 的 `totalBets = combinations.value.length`（266 行）——Total Bet 是直接數 `combinations` 陣列長度，代表 Combinations 玩法**必須真的展開**每一種組合成陣列（不能只回傳一個彙總筆數），否則 Total Bet 顯示會是錯的。但每列聯集後最多可達 10 個數字，6 位數彩票最壞情況 10^6 = 100 萬種組合，直接展開會卡死畫面。既有 `buildNumberCombinations`（`betPlace/helpers.js` 15-33 行）是「從 n 個數字中選 k 個、不計順序」的排列組合，語意跟這裡需要的「每個位置各自獨立選一個數字、保留位置順序」的笛卡爾積完全不同，不能重用，需要寫一個新的 helper。**設計決策**：新增一個上限常數（建議 `COMBINATIONS_MAX_TOTAL = 1000`，跟常見菲律賓 Lotto 「combination bet」實務上限量級相近，可依實際需求調整），超過上限時不展開陣列、Confirm 按鈕停用並顯示提示文字「組合數過多，請縮小選擇範圍（上限 1000 組）」，在合法範圍內才真正展開陣列讓既有 Total Bet／購物車邏輯照常運作。

## 實作規劃

### 1. `src/constants/ph/gameModel.js` — 新增 Combinations game，只掛進 `LOTTO_MODEL_BY_CODE`

```js
const COMBINATIONS_TYPES = ["regular"];
const COMBINATIONS_PLAY_STYLE = {
    name: "combinations",
    id: "COMBINATIONS",
    types: COMBINATIONS_TYPES,
};
const ALL_POSITION_LABELS = ["1st", "2nd", "3rd", "4th", "5th", "6th"];
const createCombinationsGame = (digitCount) => ({
    name: "combinations",
    id: "combinations",
    digitCount,
    positionLabels: ALL_POSITION_LABELS.slice(0, digitCount),
    resultNumberCount: 0,
    playStyle: {
        combinations: createPlayStyles(COMBINATIONS_PLAY_STYLE),
    },
});
```

`LOTTO_MODEL_BY_CODE` 改成各自附加專屬的 Combinations game（**不**透過 `withExtraGames`/`EXTRA_GAMES`，因為那個機制是給 fallback 分支用的，會外溢到非 PH Lotto）：

```js
const LOTTO_MODEL_BY_CODE = {
    PH_2D_LOTTO: [...twoDLotto, createCombinationsGame(2)],
    PH_3D_LOTTO: [...threeDLotto, createCombinationsGame(3)],
    PH_4D_LOTTO: [...fourDLotto, createCombinationsGame(4)],
    PH_6D_LOTTO: [...sixDLotto, createCombinationsGame(6)],
};
```

`twoDLotto`/`threeDLotto`/`fourDLotto`/`sixDLotto` 本體完全不改，fallback 分支（452-477 行）拿到的還是原本陣列，不會出現 Combinations 分頁。

### 2. i18n — 新增分頁與屬性標籤文字

`src/i18n/locales/en.js`／`th.js` 新增 `combinations` key（分頁名稱，e.g. "Combinations"）。`big`/`small`/`odd`/`even` 的 key 已存在（`QUICK_PICK_OPTIONS` 既有 labelKey），沿用即可，不用新增。

### 3. `src/views/game/ph/composables/betPlace/helpers.js` — 新增笛卡爾積 helper

```js
export const unionQuickPickNumbers = (attributeKeys = []) => (
    [...new Set(attributeKeys.flatMap((key) => QUICK_PICK_MAP[key] || []))].sort((a, b) => a - b)
);

export const buildPositionCombinations = (positionNumberSets = []) => {
    if (positionNumberSets.some((numbers) => !numbers.length)) return [];

    return positionNumberSets.reduce((acc, numbers) => (
        acc.flatMap((prefix) => numbers.map((digit) => `${prefix}${digit}`))
    ), [""]);
};
```
（`unionQuickPickNumbers` 需要 import `QUICK_PICK_MAP`；`buildPositionCombinations` 是新的、跟 `buildNumberCombinations` 語意不同的笛卡爾積，保留順序、可重複digit。任一位置沒有選任何屬性就回傳空陣列——代表選擇未完成，不該產生組合。）

### 4. `src/views/game/ph/composables/useBetPlace.js` — 新增 `isCombinations` 分支

比照 `isFPC` 的整合模式，新增：

- `isCombinations = computed(() => props.playStyle?.id === 'COMBINATIONS')`——在 `emitSelectionChange()`、`clearCurrentSelection()`、`[digitCount, resultNumberCount, playStyleKey]` watcher、`command` watcher 的 `remove-one`/`clear-all` 分支，都要**排在最前面判斷**（跟 `isFPC` 目前的插入點一樣早）。
- `combinationSelections = ref(createSelections(digitCount.value))`——沿用既有 `createSelections(n)` helper（`betPlace/helpers.js:1`，回傳 n 個空陣列），每個位置存目前已選的屬性 key 陣列（如 `['big','odd']`）。
- `toggleCombinationAttribute(positionIndex, attributeKey)`——在 `combinationSelections.value[positionIndex]` 裡 toggle 該 key（既有就移除、沒有就加入），呼叫 `emitSelectionChange()`。
- `combinationPositionNumbers = computed(() => combinationSelections.value.map((keys) => unionQuickPickNumbers(keys)))`。
- `combinationTotalCount = computed(() => combinationPositionNumbers.value.reduce((acc, nums) => acc * nums.length, 1))`——任一位置為空（0 個數字）整體就是 0，用乘積表示「還沒選滿」。
- `COMBINATIONS_MAX_TOTAL = 1000`（常數）；`isCombinationsOverLimit = computed(() => combinationTotalCount.value > COMBINATIONS_MAX_TOTAL)`。
- `combinationSelectionData = computed(() => {`
  `  if (!combinationTotalCount.value || isCombinationsOverLimit.value) return { groups: [], combinations: [] };`
  `  const combos = buildPositionCombinations(combinationPositionNumbers.value);`
  `  return { groups: combinationSelections.value.map((keys, idx) => ({ name: positionLabels.value[idx], numbers: keys, count: keys.length })), combinations: combos };`
  `})`——注意 `combinations` 是**純數字字串陣列**（不是物件），跟一般 regular 多位數玩法一致，`index.vue`/`bet-cart.vue` 完全不用改。
- `emitSelectionChange()` 最前面加：`if (isCombinations.value) { emit("change", combinationSelectionData.value); return; }`
- 在 return API 裡 export：`isCombinations`, `combinationSelections`, `combinationPositionNumbers`, `combinationTotalCount`, `isCombinationsOverLimit`, `toggleCombinationAttribute`, `COMBINATIONS_MAX_TOTAL`。

### 5. 新元件 `src/views/game/ph/components/bet-place-combinations.vue`

比照 `bet-place-fish-prawn-crab.vue` 的純展示元件模式（props in / emit out，狀態都在 `useBetPlace.js`）：

- Props：`positionLabels`（Array）、`selections`（`combinationSelections`，Array of Array）、`overLimit`（Boolean）、`totalCount`（Number）。
- 固定的按鈕清單：`[{key:'big',labelKey:'big'},{key:'small',labelKey:'small'},{key:'odd',labelKey:'odd'},{key:'even',labelKey:'even'}]`（可直接內建常數，或從 `betPlace/constants.js` 的 `QUICK_PICK_OPTIONS` filter 掉 `all`/`clear` 取得，避免兩份重複定義）。
- 每個 `positionLabels[i]` 渲染一列：左邊位置文字（"1st" 等），右邊 4 個 pill 按鈕，`class="is-active"` 綁 `selections[i].includes(option.key)`，點擊 emit `toggle` 帶 `(index, option.key)`。
- `overLimit` 為 true 時在列表下方顯示提示文字（沿用既有錯誤/提示文字的 class 命名慣例，需要看一下 `bet-place.vue`/`bet-summary.vue` 現有的警示樣式 class 名稱後對齊）。
- CSS 排版比照 Figma：PC 版每列固定 60px 圓形 pill（`Quick btn/02` 元件，60x60、border `#c5ccd2`、選中變成 `#09f` 底/白字，仿照 `bet-place.vue` 現有 quick-pick 按鈕 active 樣式);手機版用 `flex-wrap` + 卡片變窄，沿用專案既有的 768px 響應式斷點慣例。

### 6. `bet-place.vue` — 新增 `v-else-if="isCombinations"` 分支

插入位置：緊接在 `v-if="isFPC"`（第 1-7 行）之後、`isResultNumberTwoDigitRegular` 之前，一樣是「早判斷、專屬分支」的位置，避免落入後面的泛用 `type==='regular'` 分支：

```vue
<BetPlaceCombinations
    v-else-if="isCombinations"
    :position-labels="props.positionLabels"
    :selections="combinationSelections"
    :over-limit="isCombinationsOverLimit"
    :total-count="combinationTotalCount"
    @toggle="toggleCombinationAttribute"
/>
```

### 未決依賴

- 後端目前沒有這個玩法的 `playStyleCode`／賠率／下注驗證規則——本次只做到「選取、展示 Total Bet/Will Win、加入購物車」；實際送出購買（`createPhBetList`）在沒有真實 `playStyleCode` 對應賠率前，送出後端會因為找不到費率設定失敗，這是預期中的暫時限制，等後端提供正式 code 後只需要把 `COMBINATIONS` 換成真正的 code 字串即可，其餘管線都已經是通用格式，不需要再改。
- `COMBINATIONS_MAX_TOTAL` 上限值（目前建議 1000）是我方設計決策，非使用者明確指定的數字，如果之後有實際業務需求（例如產品/風控要求更低或更高上限）需要再調整這個常數。

## 驗證方式

1. 在瀏覽器 console 對 Pinia `lottery` store 注入 mock 的 `lotteryDetail`（`lotteryCategory: 'PH'`, `lotteryCode: 'PH_6D_LOTTO'`），或直接用 dev server `:5174` 真實後端資料進入一個 PH_6D_LOTTO 彩票頁面，確認分頁列表出現「Combinations」（在「1 Digit」之後），且與 4 Digits/3 Digits/2 Digits/1 Digit 分頁並列。
2. 切換到 Combinations 分頁，確認顯示 6 列（1st~6th），每列 4 個按鈕（Big/Small/Odd/Even），點擊可疊加多個（union），再點一次可取消。
3. 確認 Total Bet／Will Win 隨著選擇即時更新，且數字等於「各列已選數字聯集個數」的乘積；刻意選到超過 1000 組合（例如全部 6 列都點 Big+Small）確認 Confirm 停用並顯示提示文字。
4. 在合法範圍內點擊 Confirm/加入購物車，確認購物車列表顯示對應數量的純數字字串（跟一般多位數 regular 玩法顯示方式一致，無圖片）。
5. 切換到 PH_2D_LOTTO/PH_3D_LOTTO/PH_4D_LOTTO，確認 Combinations 分頁列數分別是 2/3/4 列。
6. 切換到非 PH Lotto 但一樣走 PH-mode UI 的彩票（例如 Hanoi/Laos/一般 fallback、或既有的 FishPrawnCrab 彩票），確認**沒有**出現 Combinations 分頁（維持只有 4 Digits/3 Digits/2 Digits/1 Digit + FishPrawnCrab）。
7. `pnpm build:dev:ph` 跑一次完整 build，確認沒有編譯錯誤。
