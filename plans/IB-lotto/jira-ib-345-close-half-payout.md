# IB-345 / IB-480 — Close / Half payout number：BSOE、FanTan、FishPrawnCrab、KENO、4D SET

## Context

Jira [IB-345](https://playlab-team.atlassian.net/browse/IB-345)（Story）／FE 子單 IB-480（assignee: Jack）。
後端（MR winlott-java !107、platlott-java !15）已讓 BO 可對以下玩法設定 Close / Half payout number，
並由 `lotteryPeriod/listHotNumber` 回傳 `{ playStyleCode, hotNumber, isClosed, isPayoutChanged }`：

| 玩法 | 彩種 | Close | Half |
|---|---|---|---|
| BSOE | PH Lotto 2D/3D/4D/6D | ✅ | ✅ |
| FanTan | Lao 4D、TW 4D、SG 4D、MY DMC/TOTO/MAG、Stock 全部 | ✅ | ✅ |
| FishPrawnCrab | 同 FanTan | ✅ | ✅ |
| KENO Combination | 全部 KENO | ✅ | ✅ |
| KENO Pick | 全部 KENO | ✅ | — |
| 4D SET（Wen Jun 前端指南） | SET 彩種 | ✅ | ✅（六個 leg 各自減半） |

**目前前端的狀況**：PH 投注頁（`src/views/game/ph/`）完全沒有讀 `listHotNumber` 來畫格子；`getHotNumberClass`
只用在非 PH 的 1D–4D 號碼按鈕；4D SET 的格子因為 `activePlayStyleCodes` 是 `4D_TOP` 而對不到 `4D_SET` 紀錄；
4D SET 下注沒有 `uiLegOddList`（後端之後會改必填，不跟上會下注失敗）。

**已與使用者確認**：
- 4D SET half payout 納入本次
- 樣式沿用既有號碼按鈕：closed → `primary`、half → `warning`；已選取填色、未選取描邊；closed 不可點
- `hotNumber` 與下注時送出的 `betContent` 完全一致，比對 key = `playStyleCode + betContent`

**不在本次範圍**：BO 端（另一個 repo）；投注頁「Closed / Payout Half Number」表格維持 IB-347 隱藏這些玩法的現狀
（`src/views/game/closed-number/index.vue:118-122`）。

---

## 1. 共用：查詢 hot number 狀態與減半賠率

**`src/utils/hotNumber.js`**（擴充，既有 `getHotNumberClass` 不動行為）
- `buildHotNumberIndex(list)` → `Map<"playStyleCode|hotNumber", { isClosed, isPayoutChanged }>`（同 key 多筆時 OR 合併）
- `getHotNumberState(index, playStyleCode, content)` → `{ isClosed, isHalf }`
- `getHotNumberStateClass({ isClosed, isHalf }, selected)`：回傳與 `getHotNumberClass` 相同的 tailwind class 組合
  （closed：`bg-primary text-white` / `border border-primary text-primary` + `pointer-events-none`；half：`warning` 同理）。
  `getHotNumberClass` 改成內部呼叫它，確保兩邊樣式一致。

**`src/utils/format.js`**：新增 `roundHalfUp(value, digits = 2)`（`Math.round((v + Number.EPSILON) * 10**d) / 10**d`）、
`halfOdds(odd) = roundHalfUp(Number(odd) / 2, 2)`。專案目前沒有 half-up 工具，`toFixed` 不可靠。

**`src/views/game/ph/composables/useHotNumber.js`**（新增）：以 `computed(() => buildHotNumberIndex(lotteryStore.listHotNumber))`
包一層，提供 `getState(playStyleCode, content)`，PH 各元件共用，避免每格 `filter` 整個陣列。

## 2. PH 遊戲格子樣式（BSOE / FPC / FanTan / KENO）

每格的 `playStyleCode + content` 必須和 `src/views/game/ph/index.vue` 的 `getBetContent`（352-372）算出的值一致：

| 元件 | playStyleCode | content | 改動 |
|---|---|---|---|
| `components/bet-place-bsoe.vue` | `BSOE` | `"<0-based 位置>,<B/S/O/E>"`（位置用 `getPositionIndex` 同一套） | 按鈕加狀態 class，closed 不 emit toggle |
| `components/bet-place-fish-prawn-crab.vue` | `FISH_PRAWN_CRAB` | `F` / `P` / `C` | 同上 |
| `components/bet-place-fantan.vue` | id 的 `$` 前段（`FAN_TAN_FAN/BSOE/KWOK/NIM`） | `$` 後段 `-`→`,`（如 `3,4`；Nim 有方向） | ring/BSOE 格加 class；**扇形三角形用背景色而非 border**（形狀不吃 border）；closed 擋 `add-amount`；half 時格內賠率 `getCellOdds` 顯示 `halfOdds` |
| `components/keno/option-button.vue`、`keno/five-element-button.vue` | `KENO_COMBINATION_*` | `$` 後段原字串 | 加 class；half 時 `odds` 顯示 `halfOdds`；closed 擋點擊 |
| `components/keno/number-grid.vue`（Pick） | 目前 `KENO_PICK_N` | 單一號碼（2 位補零，如 `07`） | 只做 closed：沿用既有 `:disabled` + closed 樣式 |

content 的組法抽成 `index.vue` 現有 `getBetContent` 可重用的純函式（放 `composables/betPlace/`），元件與送單共用，不各寫一份。

## 3. PH 下注流程（`src/views/game/ph/index.vue`、`composables/useBetPlace.js`）

1. **已選取的號碼變成 closed → 自動移除**：closed 格子不可點，玩家無法自己取消。`watch(listHotNumber)` 後掃
   `useBetPlace` 的各遊戲選取（含 FanTan / KENO 的金額 map），移除 closed 項目並 `message.warning` 一次。
2. **送單前過濾**：`createPhBetList`（646-664）排除 closed 項目；KENO Pick 的組合若**整串等於**或**含有** closed 號碼也排除。
3. **half 項目的賠率**：`getCombinationOdds`（383-395）在該 `playStyleCode + betContent` 為 half 時回傳 `halfOdds(base)`，
   `uiBetOdd` 就送減半值，避免每次都撞 300049。
4. **修 `applyOddsRateChanges`（673-697）**：目前 300049 的 `newBetOdd` 會同時寫進 `oddsRateChangesByPlayStyle`，
   一個 half 號碼會讓同玩法**所有格子**的 fallback 賠率都變成減半。改成：該筆對應的 hot number 是 half 時只寫 `ByBetKey`。
5. **bet-cart / bet-summary 每列賠率**（`components/bet-cart.vue:273-285`、`bet-summary.vue:335-352`）改走同一個
   `getCombinationOdds`，half 列加 warning 樣式 + 「Half payout」標籤。
6. 300026 / 300049 處理維持現有 message；送單後本來就會 `refreshHotNumbers`（639-645），格子會隨之更新，步驟 1 會清掉 closed 選取。

## 4. 4D SET half payout（非 PH 流程）

1. **格子樣式**：`src/views/game/choose/type-3up.vue:54-57` 的 `activePlayStyleCodes` 在 `lotteryStore.isSet` 時回傳 `['4D_SET']`。
   擋單（`lottery.js:351-362`）已能正確擋 closed 的 4D_SET，不用改。
2. **leg 賠率**：store 新增 `getSetLegOddList(betNumber, ticket)`（`src/stores/modules/lottery.js`）：
   - 有 `ticket.legOddList`（300049 回來的）→ 直接用
   - 否則以 `payoutRateList` 的六個 leg（`playStyleCode` + `betOdd`）為底，該號碼為 4D_SET half 時每個 leg `halfOdds`
3. **送單**（`src/views/price/confirm.vue` `submitBet` 167-245）：4D_SET 的 betList 項目加
   `uiLegOddList: getSetLegOddList(...)`，`uiBetOdd` 維持 `0`。**送出的值 = 畫面顯示的值**，不另外重算。
4. **300049**（confirm.vue 214-233）：`playStyleCode === '4D_SET'` 時，用 `newBetOddResList[].legOddList`
   寫進該 ticket 的 `legOddList` + `isPayoutChanged = true`，**不要**把 `newBetOdd` 寫進 `rate`（SET 的 rate 必須維持 0）。
   其餘維持現有「提示 → 關閉確認視窗 → 玩家再送一次」流程。
5. **顯示**：
   - `src/views/price/components/price.vue`：SET 的 half 列加 warning 樣式（既有 `bg-rate-change`）+ 「Half payout」標籤
   - `confirm.vue`：SET 的 half 列加標籤，下方列出六個 leg 的賠率（即將送出的 `uiLegOddList`）
6. **注單明細**：`src/views/ticket/detail/card.vue:43-58, 262-264` 的 SET「Detail」按鈕目前開的是**今天的**賠率
   （`getLotteryPayoutData`），half 注單會顯示錯的賠率。改成用該注單的 `betOddList`（後端回傳實際儲存的六個 leg）
   餵給 `src/components/rate/index.vue` 的 SET 表格。

## 5. i18n

`src/i18n/locales/en.js` / `th.js` 新增 `half-payout`（"Half payout"）、`closed-number-removed`（自動移除 closed 選取的提示）。
泰文文案待 PM 提供（先放英文）。

---

## 待後端 / PM 確認

1. **KENO Pick 的 hotNumber 格式**：是單一號碼（`"07"` 還是 `"7"`）還是整串組合？計畫兩種都處理（格子比單號、送單比整串與包含）。
2. **非 SET 玩法的 half 賠率**：是否也是 `round(odd / 2, 2, half-up)`？指南只寫了 4D SET；風控玩家的差異以 300049 回傳值為準。
3. 「Half payout」標籤與 SET leg 列表的位置／樣式（沒有設計稿，先沿用既有 warning 樣式）。
4. `half-payout`、`closed-number-removed` 的泰文。

---

## 驗證

沒有測試框架，以瀏覽器手動驗證（Claude in Chrome 或手動），在 console 直接改 `lotteryStore.listHotNumber` 模擬後端：

1. **PH 模式**（`pnpm dev:ph:tc`）：
   - PH 4D Lotto → BSOE：塞 `{ playStyleCode:'BSOE', hotNumber:'0,B', isClosed:true }` → 第 1 位 B 變 closed 且不可點；
     `isPayoutChanged` → warning，bet-cart 該列賠率減半、帶標籤，Network 的 `uiBetOdd` 為減半值
   - 先選取再把它設成 closed → 選取被自動移除並提示
   - TW 4D / Stock → FanTan（Nim `3,1` 與 `1,3` 互不影響、扇形 closed 有樣式）、FishPrawnCrab
   - KENO → Combination（half 時按鈕上的賠率減半）、Pick（closed 號碼 disabled、含 closed 號碼的組合不送出）
   - 用 Local Overrides 讓 `lotteryPeriod/bet` 回 300049，確認只有該號碼的賠率改變，同玩法其他格子不受影響
2. **非 PH 模式**（`pnpm dev`）SET 彩種（如 LAOS_LOTTO_SET）：
   - 塞 4D_SET half 紀錄 → 號碼格 warning；price / confirm 該列有標籤，confirm 顯示六個 leg 減半
   - Network 確認 `uiLegOddList` 六筆、值等於畫面、`uiBetOdd: 0`
   - 300049 回 `legOddList` → ticket 改用該值，`rate` 仍為 0，再次送出帶新的 `uiLegOddList`
   - 注單明細的 SET「Detail」顯示該注單 `betOddList`，不是今天的賠率
3. `pnpm build:dev`、`pnpm build:dev:ph` 通過。
