# FanTan 籌碼與投注金額規則 — 設計文件

日期：2026-08-03

## 背景

PH FanTan 遊戲（`src/views/game/ph/`）目前的籌碼與投注金額輸入沒有位數上限，也沒有金額縮寫顯示。需求：

**投注項（棋盤格即時金額輸入）**
1. 最多可輸入六位數。
2. 輸入金額大於六位數時，顯示 `999,999`。

**籌碼**
1. 可以新增籌碼，最多可新增五顆自訂籌碼（既有 6 顆預設籌碼不變，不強制湊成總數十顆）。
2. 籌碼金額可自訂義：
   - 不可輸入小數點。
   - 最多可輸入六位數。
   - 千位數縮寫為「K」（無條件捨去，例如 1,500 → `1K`）。
   - 千位以下（< 1000）維持顯示原始數字，不縮寫（例如 500 → `500`，不是 `0K`）。
   - 輸入 123,456 時，籌碼上縮寫為 `123K`；投注項（棋盤格金額）完整顯示 `123,456`。
   - 輸入金額大於六位數時，籌碼顯示 `999K`（即夾到 999,999 後的縮寫結果，不需要額外分支）。

## 範圍界定（依澄清問答定案）

- 六位數上限**只套用在棋盤格上的即時金額輸入**（`bet-place-fantan-amount.vue`），購物車（`bet-cart.vue`）裡的單注輸入框與批次金額（bulkAmount）輸入框維持現狀，不設上限。
- 自訂籌碼新增上限為 **5 顆**；現有 6 顆預設籌碼（1, 5, 10, 20, 50, 100）不變、不受此限制影響。達上限後「+」新增按鈕**直接隱藏**（不做 disable 灰階）。
- K 縮寫**只在金額 ≥ 1000 時啟用**，無條件捨去到千位（`Math.floor(value / 1000)`）；< 1000 顯示原始數字。
- 棋盤格連續點擊同一格籌碼造成的**金額疊加**（`addFanTanAmount`），也要套用 999,999 上限，確保不論金額是用打字輸入還是點擊疊加而來，棋盤格金額都不會超過六位數。此上限不影響 `setFanTanAmount`（購物車共用的直接設值函式，購物車不設上限）。

## 架構與元件改動

### 新增共用工具函式 — `src/utils/format.js`

```js
export const clampBetAmount = (value, max = 999999) => {
    const parsed = Math.floor(Number(value) || 0);
    return Math.min(Math.max(parsed, 0), max);
};

export const formatChipAmount = (value) => {
    const amount = Number(value) || 0;
    return amount >= 1000 ? `${Math.floor(amount / 1000)}K` : String(amount);
};
```

放在既有 `commafy`/`formatAmount`旁邊，作為 pure function，不依賴 Vue context，方便單獨使用與未來重用。

### `src/views/game/ph/components/bet-place-fantan-amount.vue`

- `handleBlur` 送出 `change` 前，用 `clampBetAmount(rawDigits.value)` 取代目前的 `Math.max(0, Number(rawDigits.value) || 0)`。
- `<input>` 加上 `maxlength="6"`，作為打字當下的即時防呆（六位數以內），實際夾值仍以 `handleBlur` 為準。
- 顯示邏輯（`formattedAmount`，`toLocaleString` 千分位）不變 — 六位數以內的完整數字用逗號分隔顯示，不縮寫成K。

### `src/views/game/ph/components/bet-place-fantan.vue`

- 新增常數 `MAX_CUSTOM_CHIPS = 5`。
- 新增「+」按鈕的顯示條件：`v-if="!isEditingChips"` 的既有邏輯之外，在編輯模式下新增按鈕（目前的 `<template v-else>` 區塊裡的「+」）改為 `v-if="customChips.length < MAX_CUSTOM_CHIPS"`，達上限時整顆按鈕消失。
- `handleAmountInput`：在既有 `replace(/\D/g, "")` 過濾非數字字元之後，額外用 `.slice(0, 6)` 限制輸入長度在六位數以內。
- `commitChipAmount`：把 `Math.max(1, Math.floor(Number(editingAmountRaw.value)) || 0)` 改成 `clampBetAmount(editingAmountRaw.value, 999999) || 1`（確保最低值仍為 1，不可為 0 或負數）。
- 模板中非編輯狀態的籌碼顯示 `{{ chip.amount }}` 改為 `{{ formatChipAmount(chip.amount) }}`；編輯中的 `<input>`（`editingAmountRaw`）維持顯示完整原始數字，不縮寫。
- import `clampBetAmount`、`formatChipAmount` from `@/utils/format`。

### `src/views/game/ph/composables/useBetPlace.js`

- `addFanTanAmount(id, amount)`：把疊加後的結果套用 `clampBetAmount`：

```js
const addFanTanAmount = (id, amount) => {
    const increment = Number(amount) || 0;
    if (increment <= 0) return;

    fanTanSelections.value = {
        ...fanTanSelections.value,
        [id]: clampBetAmount((fanTanSelections.value[id] || 0) + increment, 999999),
    };
    emitSelectionChange();
};
```

- `setFanTanAmount`（購物車與棋盤格直接設值共用的函式）**維持不變**，不套用此上限，因為購物車批次/單注金額依範圍界定不設上限。

## 邊界情況

- 自訂籌碼金額委交 `commitChipAmount` 後最終值域為 `[1, 999999]`，符合「不可為0」與「最多六位數」。
- 縮寫顯示只吃 `chip.amount`（真實數值），投注下注時仍使用真實數值，不會因顯示縮寫而下錯注。
- 預設籌碼（1,5,10,20,50,100）都 < 1000，`formatChipAmount` 對它們是恆等函式，行為不變。
- 棋盤格金額顯示（`toLocaleString`）與購物車顯示邏輯皆不受 `formatChipAmount` 影響，只有籌碼本身的標籤文字改變。

## 測試 / 驗證計畫

沒有既有測試套件（依 CLAUDE.md，本專案無測試/lint），改動後以手動驗證為主：

1. 在棋盤格上手動輸入金額 `1234567`，失焦後應顯示 `999,999`。
2. 進入籌碼編輯模式，新增自訂籌碼直到達 5 顆，確認「+」按鈕消失；既有 6 顆預設籌碼不受影響。
3. 編輯自訂籌碼金額為 `1500`，確認非編輯狀態顯示 `1K`；金額改為 `500`，確認顯示 `500`（不縮寫）。
4. 編輯自訂籌碼金額為 `1234567`，確認送出後值被夾到 `999999`，顯示 `999K`。
5. 選定一顆籌碼，連續點擊同一棋盤格數十次，確認該格金額最終停在 `999,999`，不會繼續往上疊加。
6. 購物車（`bet-cart.vue`）的單注輸入框與批次金額輸入框維持原本無上限行為（確認未被誤動到）。
