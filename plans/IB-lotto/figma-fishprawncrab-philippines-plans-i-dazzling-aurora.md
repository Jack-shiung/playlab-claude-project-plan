# 新增 FishPrawnCrab 玩法（PH 模式，排除 isPhLottoCode）

## Context

Figma 提案（node 6431:62741）展示了一個新玩法 **FishPrawnCrab（魚蝦蟹）**：在既有玩法分頁列（4 Digits / 3 Digits / 2 Digits / 1 Digit ... 加上 FanTan）之外，新增一個 FishPrawnCrab 分頁，選中後主區域改用「魚／蝦／蟹」三個圖示按鈕下注，取代原本的數字選號。

**重要修正（使用者已釐清）**：這個功能要建在 **`src/constants/ph/gameModel.js`**（PH 模式架構，`src/views/game/ph/`），不是本檔案先前誤判的非 PH 通用架構（`src/constants/gameModels.js` + `src/views/game/type/index.vue`）。使用者說的「排除 Philippines」，指的是排除 `isPhLottoCode(detail)` 判定為 true 的彩票——也就是純粹的「Philippines Lotto」數字型彩票（`PH_2D_LOTTO`/`PH_3D_LOTTO`/`PH_4D_LOTTO`/`PH_6D_LOTTO`，見 `gameModel.js` 286-292、455-457 行），而不是排除整個 PH 模式（`isPHMode`）。換句話說：**FishPrawnCrab 要出現在所有透過 PH 模式頁面（`views/game/ph/index.vue`）渲染、但不是那 4 個「Philippines Lotto」代碼的彩票上**（例如透過 `getLottoModel()` 其他 heuristic 分支渲染的 Hanoi/Laos/Magnum/通用 2D/3D/6D 等彩票）。

FanTan 分頁不在本次範圍（先前已與使用者確認）。後端 `playStyleCode`／圖示素材／文案皆尚未定案，本計畫使用暫定值並在最後列出未決依賴。

## 現況架構回顧（已讀原始碼確認）

### `src/constants/ph/gameModel.js`
- `createLottoGame`/`createPlayStyles`（44-77 行）：工廠函式，把 `{name, id, types}` 展開成多個 `{name, id, type}` play-style 物件，塞進 `playStyle.exact`/`playStyle.any` 陣列。
- `twoDLotto`/`threeDLotto`/`fourDLotto`/`sixDLotto`：四組「Philippines Lotto」專屬的靜態陣列。
- `LOTTO_MODEL_BY_CODE`（286-291 行）：`{ PH_2D_LOTTO: twoDLotto, PH_3D_LOTTO: threeDLotto, PH_4D_LOTTO: fourDLotto, PH_6D_LOTTO: sixDLotto }`。
- `PH_LOTTO_CODES = new Set(Object.keys(LOTTO_MODEL_BY_CODE))`，`isPhLottoCode(detail) = detail.lotteryCategory === "PH" && PH_LOTTO_CODES.has(detail.lotteryCode)`（455-457 行）——**這就是使用者要排除的範圍**。
- `getLottoModel(detail)`（421-454 行）是關鍵函式，依序判斷：
  1. `LOTTO_MODEL_BY_CODE[lotteryCode]` 命中 → 直接回傳（**這就是 `isPhLottoCode` 為 true 的分支，本次不動**）。
  2. `/6D/i` 命中 lotteryCode → `normalizeNonPhPlayStyles(sixDLotto, detail)`。
  3. 有 `4D_TOP`/`4D_ROLL` play style，或 lotteryCode 屬於 `HANOI_SPECIAL/HANOI_LOTTO/HANOI_VIP/LAOS_LOTTO/MAGNUM` → `normalizeNonPhPlayStyles(fourDLotto, detail)`。
  4. `/2D/i` 命中，或只有 2D 沒有 3D/4D play style → `normalizeNonPhPlayStyles(twoDLotto, detail)`。
  5. 其餘 fallback → `normalizeNonPhPlayStyles(threeDLotto, detail)`。
  
  分支 2-5 全部經過 `normalizeNonPhPlayStyles()`（377-386 行，會覆寫 `1digit`/`2digits` 的 playStyle 規則），最後統一用 `attachPlayStyleRates(model, detail)`（389-418 行）依 `detail.playStyleResList` 把 API 回傳的賠率/限紅掛到對應 `id` 的 play-style 物件上——**這段邏輯是通用的，不需要為 FishPrawnCrab 特別修改，只要 FishPrawnCrab 的 play-style 物件也有 `id` 欄位即可自動吃到賠率**。
- `getLottoGameTabName(detail, game)`（458-464 行）：`isPhLottoCode` 為 true 時回傳 `game.name`；否則回傳 `SHORT_TAB_NAME_BY_GAME_ID[game.id] || game.name`——FishPrawnCrab 走的正是後者（非 isPhLottoCode 分支），所以分頁文字會顯示 `game.name` 的 i18n 翻譯（因為不在 `SHORT_TAB_NAME_BY_GAME_ID` 對照表裡）。

### `src/views/game/ph/index.vue`
- `lottoGames = computed(() => getLottoModel(lotteryStore.lotteryDetail))`，`tabs` 由此 map 出分頁清單——**FishPrawnCrab 只要出現在 `getLottoModel()` 回傳陣列裡就會自動變成一個分頁，不需要改這支檔案的分頁渲染邏輯**。
- 選中分頁後：`playStyleGroups`（164-170 行）從 `selectedGame.playStyle` 的 key 取得「群組列」（現有玩法固定是 `exact`/`any`，透過 `TabWrapper` 渲染），`currentPlayStyles`（177-179 行）從 `selectedGame.playStyle[selectedPlayStyleGroup]` 取得該群組底下的變體清單（透過 `PlayStyleOptions` 渲染，如 "Exact 3D(Regular)/(Single)/..."）。**這兩層 UI 完全通用，FishPrawnCrab 只要定義自己的 `playStyle` 物件（就算只有一個群組、一個變體）就能直接沿用，不需要新元件**。
- 真正需要新元件的地方是**下注選號本體**：`<BetPlaceComponent :digit-count :position-labels :result-number-count :play-style :command @change="handleBetPlaceChange" />`（32-39 行），對應 `src/views/game/ph/components/bet-place.vue`。這支元件依 `digitCount`/`playStyle.type`/`playStyle.id` 決定要渲染哪種數字選號版面（two-digit-regular / one-digit-exact-regular / result-number 等十餘種分支，邏輯集中在 `../composables/useBetPlace.js`，946+1180 行，高度耦合數字型玩法）。FishPrawnCrab 的「選魚/蝦/蟹」跟現有任何分支都不同，**需要新增一個獨立分支**，但完全不需要碰 `useBetPlace.js` 既有的複雜邏輯。
- 下注送出流程（`handleBetPlaceChange` → `regularSelectionsByPlayStyle`/`betSelection` → `currentBetCartSelection` → `createPhBetList` → `submitPhBet`）**全部是通用邏輯**，只要新分支 emit 的 `payload` 符合既有的 `{ groups: [...], combinations: [...] }` 格式（跟 `bet-place.vue` 其他分支一致），下游購物車、金額輸入、送出下注、closed-number 檢查都不需要修改。`getBetContent(item, playStyle)`（287-303 行）對於非 `1D_POSITION`、非 PH_2D_LOTTO 特例的一般 play style，直接回傳 `getCombinationNumber(item)`——也就是說 FishPrawnCrab 選中「魚」時，`betContent` 會直接是 `"FISH"` 這個字串送去後端，**這是後端需要支援的暫定格式**。

### Icons / i18n
- `src/assets/icons/` 目前沒有魚/蝦/蟹素材，需新增並沿用 `vite-plugin-svg-icons` 的 `icon-<filename>` 自動註冊。
- `en.js`/`th.js` 目前沒有任何 FishPrawnCrab 相關 key。

## 實作規劃

### 1. `src/constants/ph/gameModel.js` — 新增 FishPrawnCrab game 定義

在 `LOTTO_MODEL_BY_CODE` 之後、`getLottoModel` 之前新增：

```js
const FISH_PRAWN_CRAB_TYPES = ["regular"];

const fishPrawnCrabGame = {
    name: "fish-prawn-crab",       // i18n key，決定分頁顯示文字（非 isPhLottoCode 分支）
    id: "fishPrawnCrab",
    isIconPick: true,               // 新旗標，bet-place.vue 用來判斷要走圖示選號分支
    resultNumberCount: 0,
    positionLabels: [],
    iconOptions: [                   // 三個下注選項，暫定 id，待後端對齊
        { id: "FISH", icon: "fish" },
        { id: "PRAWN", icon: "prawn" },
        { id: "CRAB", icon: "crab" },
    ],
    playStyle: {
        fishPrawnCrab: createPlayStyles({
            name: "fish-prawn-crab",
            id: "FPC",              // 暫定 playStyleCode，待後端對齊
            types: FISH_PRAWN_CRAB_TYPES,
        }),
    },
};
```

- 用自訂群組 key `fishPrawnCrab`（而非沿用 `exact`/`any`），這樣 `playStyleGroups` 會把它當成 `extraGroups` 顯示，`getPlayStyleGroupLabel()` 會 fallback 成 `t('fishPrawnCrab')`，畫面上群組列會顯示 "FishPrawnCrab" 而不是通用的 "Exact"，更貼近 Figma 稿的文字。
- `types: ["regular"]` 對應稿子裡只有一個「(Regular)」變體。

修改 `getLottoModel()`，只在**非 `LOTTO_MODEL_BY_CODE` 直接命中**（即非 `isPhLottoCode`）的分支後面附加這個 game：

```js
const getLottoModel = (detail = {}) => {
    const lottoModel = LOTTO_MODEL_BY_CODE[detail?.lotteryCode];

    if (lottoModel) {
        return attachPlayStyleRates(lottoModel, detail); // isPhLottoCode -- 不加 FishPrawnCrab
    }

    const withFishPrawnCrab = (model) => [...model, fishPrawnCrabGame];

    if (/6D/i.test(detail?.lotteryCode || "")) {
        return attachPlayStyleRates(withFishPrawnCrab(normalizeNonPhPlayStyles(sixDLotto, detail)), detail);
    }

    if (hasPlayStyle(detail, "4D_TOP") || hasPlayStyle(detail, "4D_ROLL")
        || ["HANOI_SPECIAL", "HANOI_LOTTO", "HANOI_VIP", "LAOS_LOTTO", "MAGNUM"].includes(detail?.lotteryCode)) {
        return attachPlayStyleRates(withFishPrawnCrab(normalizeNonPhPlayStyles(fourDLotto, detail)), detail);
    }

    if (/2D/i.test(detail?.lotteryCode || "") || (/* 既有 2D-only 判斷 */)) {
        return attachPlayStyleRates(withFishPrawnCrab(normalizeNonPhPlayStyles(twoDLotto, detail)), detail);
    }

    return attachPlayStyleRates(withFishPrawnCrab(normalizeNonPhPlayStyles(threeDLotto, detail)), detail);
};
```

（實際 diff 只需在既有 4 個 `return attachPlayStyleRates(normalizeNonPhPlayStyles(X, detail), detail)` 中，把 `normalizeNonPhPlayStyles(X, detail)` 包一層 `withFishPrawnCrab(...)`，第一個 `if (lottoModel)` 分支維持原樣不動。）

`attachPlayStyleRates()`（389-418 行）不需修改——它本來就是通用地遍歷每個 game 的 `playStyle` 各群組、依 `style.id` 對照 `playStyleResList` 掛賠率，`fishPrawnCrabGame.playStyle.fishPrawnCrab` 裡的 `id: 'FPC'` 一樣吃得到。

### 2. 新增圖示選號元件

在 `src/views/game/ph/components/` 新增 `bet-place-fish-prawn-crab.vue`（比照現有 `numpad.vue`/`single-bet-input.vue` 已經是 `bet-place.vue` 的 sibling 子元件模式）：

- Props：`selectedNumbers`（目前已選的 icon id 陣列，可用內部 `ref` 自管，不需要外部狀態）、或直接自包狀態。
- 畫面：三個圖示按鈕（`BaseIcon :name="'icon-' + option.icon"`），點擊切換選取狀態（allow 多選，因為稿子裡購物車一次可以放多筆——比照其他 regular 玩法「點擊可複選多個號碼，各自成為一筆下注」的既有 UX）。
- 每次選取變化時 emit：
  ```js
  emits('change', {
    groups: selected.map((id) => ({ name: t(`icon-${id}`), numbers: [id], count: 1 })),
    combinations: selected,
  })
  ```
  格式對齊 `bet-place.vue` 其他分支既有的 `{ groups, combinations }` 契約，讓 `handleBetPlaceChange`/`createPhBetList`/購物車/送出下注完全複用，不用碰 `useBetPlace.js`。

在 `bet-place.vue` 的 template 最前面新增一個分支（放在既有 `v-if`/`v-else-if` 鏈最前面，避免被其他數字條件誤判）：

```vue
<BetPlaceFishPrawnCrab
    v-if="playStyle?.id === 'FPC'"
    :options="iconOptions"
    @change="emits('change', $event)"
/>
<div v-else-if="isResultNumberTwoDigitRegular" ...>
```
（`iconOptions` 可以直接從 `props.playStyle` 所属 game 传入，或简单地在新元件内部写死 fish/prawn/crab 三个选项——三者固定不变，写死更简单，不需要额外传参。）

`useBetPlace.js` 既有邏輯（`isTwoDigitRegular`/`isOneDigitExactRegular` 等 computed）完全不需要修改，因為新分支在它們之前就攔截掉了。

### 3. i18n（`src/i18n/locales/en.js` / `th.js`）

新增：
```js
'fishPrawnCrab': 'FishPrawnCrab',      // 群組列標籤
'fish-prawn-crab': 'FishPrawnCrab',    // 分頁名稱 + play-style 名稱
'icon-FISH': 'Fish',
'icon-PRAWN': 'Prawn',
'icon-CRAB': 'Crab',
```
（`'regular'` 這個 type key 現有系統已經有，不用重複新增；實際文案/泰文翻譯待確認。）

### 4. 圖示素材

於 `src/assets/images/lottery/` 有 `FISH_LOTTO.webp`、`PRAWN_LOTTO.webp`、`CRAB_LOTTO.webp`。

### 5. 不需要修改的部分（已確認為通用邏輯）

- `src/stores/modules/lottery.js`：PH 模式完全不使用 `ticketList`/`setBettingList`（那是非 PH 系統專屬），FishPrawnCrab 的下注狀態管理都在 `views/game/ph/index.vue` 內的 `regularSelectionsByPlayStyle`/`betSelection`/`createPhBetList`，都是通用邏輯，不需改動。
- `ClosedNumber`、`OddsComponent`、`BetSummaryComponent`、`BetCartComponent`/`BetCartDrawer`：全部依 `playStyle.id`/`payoutRate`/`listHotNumber` 通用運作，不需要為 FishPrawnCrab 特別改動（顯示內容自動生效，前提是後端有回傳對應資料）。

## 未決依賴（需與後端/設計對齊，非本次前端改動範圍）

1. **後端 playStyleCode 對齊**：`FPC`（play style）與 `FISH`/`PRAWN`/`CRAB`（betContent/hotNumber 值）目前是暫定字串，需與後端確認 `getLotteryDetailByPeriod` 的 `playStyleResList`、`getListHotNumber`（Closed Number）、下注送出 API 實際使用的字串，並同步修正 `gameModel.js`。
2. **哪些 lotteryCode 會真的透過非 `isPhLottoCode` 分支拿到 playStyleResList 裡的 `FPC`**：目前規劃是「所有非 isPhLottoCode 的 PH 模式彩票都可能顯示」，實際會不會顯示取決於後端是否對該彩票開通 `FPC` 這個 playStyleCode（`attachPlayStyleRates`/分頁本身已經是宣告式的，不會因為沒資料而報錯，只是分頁會一直存在但賠率可能是空——需確認產品是否要求「完全沒開通就不顯示分頁」，若是則需要在 `getLottoModel()` 加一個 `hasPlayStyle(detail, 'FPC')` 才附加 `fishPrawnCrabGame` 的守門判斷）。
3. **圖示素材**：需要設計提供魚/蝦/蟹 SVG。
4. **翻譯文案**：`en.js`/`th.js` 實際顯示文字待確認。

## 驗證方式

1. `pnpm dev:ph:tc`（或任一 PH 模式變體）啟動，登入後進入一個**非 PH_2D/3D/4D/6D_LOTTO** 的彩票（例如透過 HANOI_LOTTO/LAOS_LOTTO 或其他走 fallback 分支的彩票）。
2. 若後端尚未回傳 `FPC` 對應的 `playStyleResList`，可在本地暫時 mock `lotteryStore.lotteryDetail.playStyleResList` 加入 `{ playStyleCode: 'FPC', betOdd: ..., minBet: 1, maxBet: 100 }` 以便驗證顯示邏輯。
3. 確認分頁列最後多出 "FishPrawnCrab" 分頁，點擊後：群組列顯示 "FishPrawnCrab"，變體列顯示 "FishPrawnCrab(Regular)"，主區域顯示魚/蝦/蟹三個圖示按鈕（而非數字盤）。
4. 點擊圖示 → 確認購物車（`BetCartComponent`/`BetCartDrawer`）出現對應下注列，`stake`/金額輸入、"Buy Now" 送出下注流程正常。
5. 進入 `PH_2D_LOTTO`/`PH_3D_LOTTO`/`PH_4D_LOTTO`/`PH_6D_LOTTO`（`isPhLottoCode` 為 true 的彩票）→ 確認**不會**出現 FishPrawnCrab 分頁，其餘數字玩法行為不受影響（回歸測試）。
6. 檢查 Closed Number 表格與賠率顯示是否正確帶出 FishPrawnCrab 對應資料（理論上沿用既有元件即可運作，無需額外改動）。
