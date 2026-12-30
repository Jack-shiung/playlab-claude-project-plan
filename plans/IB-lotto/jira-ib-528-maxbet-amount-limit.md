# IB-528 PH 4D/3D/2D/1D、魚蝦蟹：金額欄位要依 maxBet 擋上限

> 狀態：pending（2026-10-29 暫停）

## Context
Jira IB-528（Bug，Medium，To Do，指派給 Jack，relates to IB-305）。
QA 回報 4D/3D/2D/1D 和魚蝦蟹的金額欄位沒有擋 MAX，後端有擋、前端沒擋。
單上只有兩張截圖，沒有 comment；截圖打不開，所以不確定 QA 截的是哪個欄位。

後端 `playStyleResList` 每個玩法都有 `maxBet`，`attachPlayStyleRates`（`src/constants/ph/gameModel.js:589`）也已經掛到每個 playStyle 上。
目前前端只有這些地方會用 `maxBet` 擋上限：
- KENO Pick：`bet-cart.vue:322`、`bet-summary.vue:425`，兩處都只在 `syncStakeToRows` 為 true 時才擋，而 `index.vue` 只對 `isKenoTab` 打開。
- FanTan：`useBetPlace.js:795` 的 `fantanLimitAmountSet`。
- KENO Combinations：`useBetPlace.js:836` 的 `kenoLimitAmountSet`。

4D/3D/2D/1D 和魚蝦蟹走的兩條路都沒有擋：
- **購物車**（桌機 `BetCart`、手機 `BetCartDrawer`）：魚蝦蟹、4D/3D/2D regular 走這裡。
- **投注摘要的 Stake 欄**（`BetSummary`）：4D/3D/2D normal / multiple / single、1D Position、1D Any、BSOE 走這裡。

## 決定
- 行為照 KENO：超過就直接改成 max，不跳提示。
- 重用 `clampBetAmount`（`src/utils/format.js:74`），不另外寫 helper。
  `maxBet` 是 `undefined` 時會用預設值 999999。只有後端明確回 `null` 才會被擋成 0，KENO 和 FanTan 現在也一樣信任後端，這次照舊。
- 購物車直接把 `syncStakeToRows` 打開就有效，不用改元件。
- 投注摘要只打開 flag 沒效果，原因是：
  - normal / multiple 的 combinations 是純字串，single 和 1D Position 是沒有 `playStyle` 的物件，取不到 `maxBet`。
  - watcher 只在 stake 改變時觸發，之後才加的號碼不會被擋。
  - Stake 欄本身不擋。

  所以這邊要改元件。

## 改動

### 1. 購物車：`src/views/game/ph/index.vue`
- `BetCartComponent`（`:86`）和 `BetCartDrawer`（`:102`）的 `:sync-stake-to-rows="isKenoTab"` 改成 `true`。
- 購物車每一筆都帶 `playStyle`（`regularCartSelection`、`createCartSelectionFromBetSelection` 都有塞），`getRowAmount` 會用擋過的金額，透過 `amounts-change` 回寫 `betAmounts`，所以送單和 Bets/Total/Prize 都會跟著用擋過的金額。
- 已知小瑕疵：輸入框原本已經是 max 時再輸入更大的數字，畫面會停在輸入的數字，實際金額是對的；批次欄本身不擋。這兩點 KENO 現在也一樣，這次不處理。

### 2. 投注摘要：`src/views/game/ph/components/bet-summary.vue`
- Stake 欄 setter 擋上限：
  ```js
  set: (value) => {
      const nextValue = Math.max(1, Number(value) || 1);
      // IB-528：沒有購物車的玩法，Stake 就是每一注的金額，要照玩法的 maxBet 擋
      emits("update:stake", props.syncStakeToRows ? nextValue : clampBetAmount(nextValue, props.playStyle?.maxBet));
  },
  ```
  KENO（`syncStakeToRows`）每一筆的 maxBet 可能不同，維持只擋每一筆、不擋 Stake。
- `getCombinationAmount` 的結果改用 `clampBetAmount(amount, (combination?.playStyle ?? props.playStyle)?.maxBet)`，讓 Bets/Total/Prize 和明細跟送出的金額一致。

### 3. 送單：`src/views/game/ph/index.vue` 的 `getCombinationAmount`（`:378`）
- 最後回傳前用 `clampBetAmount(amount, getCombinationPlayStyle(item)?.maxBet)` 再擋一次，當作最後一道防線，避免有任何來源漏擋。
- `amountLocked`（Single Advance）那一段不動。

### 不在範圍內
- Single Advance（`號碼@金額`）：金額寫在 note 裡，IB-280 的設計是不能改，仍由後端擋。如果 PM 要前端擋，可以算進 `invalidCount`，另開單處理。
- FanTan / KENO 已經有擋，不動。

## 驗證
- 用 `./node_modules/.bin/vite build --mode dev.ph.tc --outDir <scratchpad>/ib528` 確認可以編譯。
- 用 `pnpm dev:ph:tc` 實測，先到賠率頁看各玩法的 maxBet：
  - 魚蝦蟹、4D/3D/2D regular 的購物車：每一筆輸入超過 max 會被擋成 max，+ 按鈕到 max 就停住，Bets/Total/Prize 用擋過的金額計算。
  - 4D/3D/2D normal / multiple / single、1D Position、1D Any、BSOE：Stake 輸入超過 max 會變成 max；先改 Stake 再加號碼，確認新加的那幾筆也被擋。
  - 桌機和手機（底部打開的購物車）都要測。
  - KENO Pick / Combinations、FanTan 行為維持不變。
- 不實際下注，只看確認彈窗和 Details 裡的金額。

## 待回報
- 截圖看不到，不確定 QA 截的是哪個欄位；這次把上面所有路徑都補了。
- 輸入框畫面不更新、批次欄不擋，這兩個瑕疵和 KENO 一樣，這次沒處理。
- KENO Pick 在桌機的投注摘要原本也有「先改 Stake 再加號碼就沒擋到」的問題。第 2 點（`getCombinationAmount` 退回用 `props.playStyle`）和第 3 點（送單防線）會順便修掉，KENO 要一起回歸測試。
- 工作區的 `src/views/game/ph/components/bet-summary.vue` 已有 Jack 未 commit 的改動（+2/−1），恢復這張單時先看過再動。
