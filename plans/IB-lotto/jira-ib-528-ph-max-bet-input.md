# IB-528 PH 4D/3D/2D/1D、魚蝦蟹 金額欄位沒有擋 maxBet

## Context

Jira IB-528（QA，PH）：4D / 3D / 2D / 1D、FishPrawnCrab 的金額欄位可以輸入任意大的數字（附圖：購物車輸入 `1.23e+21`），
前端照送，後端回「Max Bet of this play style should be 100.00 / 10000.00」。要讓前端跟著 maxBet 擋。

**Root cause**
- `maxBet` 已經由 `attachPlayStyleRates`（`src/constants/ph/gameModel.js:598`）掛在每個 play style 上，購物車 row 的 `row.playStyle.maxBet` 拿得到。
- 但上限只在 Keno 生效：`bet-cart.vue:322` 的 `getRowAmount` 只有 `syncStakeToRows`（= `isKenoTab`）才 `clampBetAmount`；
  `bet-summary.vue:425` 的 stake watcher 也只在 `syncStakeToRows` 時夾。FanTan / Keno Combinations 是在 `useBetPlace.js:795/836` 夾。
- 其他玩法：購物車 row 輸入、row +、批次金額、Stake 輸入、送單的 `index.vue:379 getCombinationAmount` 都沒有上限。
- Single Advance（`號碼@金額`）的 `getSingleAdvanceAmount`（`useBetPlace.js:495`）只檢查正整數，也沒有對 maxBet。

**已確認的行為**
- 超過 maxBet：輸入框直接改成 maxBet，不跳訊息（跟 FanTan / Keno 一致）。
- Advance 的金額超過 maxBet：算不合法的一筆，沿用 IB-280「N 筆不合法」整批擋下，不改玩家寫的金額。
- minBet 不在這張單範圍；Keno / FanTan 的現有行為不動。

## 實作

### 1. `src/utils/format.js` — 新 helper
`clampBetAmount` 不能直接用：它會 `Math.floor`（這些玩法允許 2 位小數，見 `limitStakeDecimals`），而且 `maxBet` 是 null 時 `Math.min(x, null)` 會變 0。
新增：
```js
// 金額上限 = 玩法的 maxBet；保留小數。沒有 maxBet（null / "" / 非正數）就原樣回傳
export const capToMaxBet = (value, maxBet) => { ... Math.min(Number(value), Number(maxBet)) ... };
```

### 2. `src/views/game/ph/components/bet-cart.vue`（桌機購物車 + 手機 `bet-cart-drawer.vue` 共用）
- `getRowAmount`：`syncStakeToRows` 分支維持 `clampBetAmount`（Keno 不動）；其他 local row 回傳 `capToMaxBet(amount, row.playStyle?.maxBet)`。
- `updateRowAmount`（+/-）、`updateRowAmountByInput`：寫進 `rowAmounts` 前先 cap。
- 輸入框被 cap 時要手動把 `event.target.value` 寫回去：`:value` 綁的值如果沒變（已經是 maxBet），Vue 不會重畫，畫面會留著玩家打的數字。
- 批次金額 `updateBulkAmountByInput`：非 Keno 時，上限是購物車中可編輯的 row 裡最大的 maxBet（每一個 row 再由 `getRowAmount` 用自己的 maxBet 夾），同樣寫回輸入框。

### 3. `src/views/game/ph/components/bet-summary.vue`（Stake 輸入 + 確認彈窗）
- Stake 輸入改成 `:value` + `@input`，非 Keno 時用 `capToMaxBet(value, props.playStyle?.maxBet)`，被 cap 時寫回 `event.target.value`（原因同上）。
- `getCombinationAmount`：非 locked、非注區驅動的 row 也 cap 在 `combination.playStyle?.maxBet ?? props.playStyle?.maxBet`，讓摘要的總額 / 可贏金額跟實際送出的一致。

### 4. `src/views/game/ph/index.vue` — 送單最後一道
- `getCombinationAmount`（`createPhBetList` 用的）：非 locked、非 `isAmountDrivenOutsideRow` 的 row，用 `capToMaxBet(amount, getCombinationPlayStyle(item)?.maxBet)`。
  切換玩法後 stake 沿用，或還有沒被 UI 擋到的路徑時，也保證 betList 不會超過 maxBet。

### 5. `src/views/game/ph/composables/useBetPlace.js` — Single Advance
- `getSingleAdvanceAmount`：多加條件 `amount <= props.playStyle?.maxBet`（maxBet 有值時才檢查）。
  `parseAdvanceSingleBets` 和 `countInvalidAdvanceEntries` 都用它判斷，所以超過的那段會被排除、算進 `invalidCount`，
  送出時由既有的 `single-bet-invalid-entries` 訊息擋下（`index.vue:796`）。不需要新的 i18n key。

## 驗證
沒有 test suite。
1. 用 node 快速跑 `capToMaxBet`：`(1e21,100)→100`、`(10.5,100)→10.5`、`(50,null)→50`、`(50,"")→50`、`(150,"100.0000")→100`。
2. sandbox 擋了讀 `.env.*`，dev server 要請你在自己的 terminal 跑 `pnpm dev:ph:tc`（port 5174），我再用 Chrome 開 localhost 實測：
   - 4D Exact Regular：購物車 row 輸入 `999999` → 變成 maxBet（100）；按 + 不超過 100；批次金額輸入 `999999` → row 都變 100。
   - 3D / 2D / 1D（含 1D Exact Regular、BSOE 這種沒有購物車、只靠 Stake 的玩法）：Stake 輸入 `999999` → 變 maxBet；Total Bet 跟著。
   - FishPrawnCrab（maxBet 10000）：購物車輸入 `1.23e21` → 10000。
   - 輸入 `10.5` 這種小數在 maxBet 以內要保留。
   - Single Advance：`1234@500`（maxBet 100）→ 送出跳「1 筆不合法」；`1234@50` 正常送出。
   - 送單 payload（Network 的 `bet`）的 `betAmount` 不超過 maxBet，後端不再回 Max Bet 錯誤。
   - 回歸：Keno（pick / combinations）、FanTan 籌碼與購物車金額上限的行為跟原本一樣。
3. 手機寬度（購物車抽屜 `bet-cart-drawer.vue`）重跑一次購物車的案例。

## 收尾
- 計畫定稿後複製到 `/Users/jack/Desktop/project/plans/IB-lotto/jira-ib-528-ph-max-bet-input.md`。
- Commit 標題：`fix: [IB-528] cap PH bet amount inputs at play style maxBet`；commit 後用 gitlab-mr-notes 補 MR 筆記。
- 目前 working tree 已有 `.gitignore`、`src/components/base/router/index.vue` 的修改，跟這張單無關，不一起 commit。
