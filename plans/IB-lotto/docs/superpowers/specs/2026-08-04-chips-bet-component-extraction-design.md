# 抽取 chips-bet.vue 元件 — 設計文件

日期：2026-08-04

## 背景

`src/views/game/ph/components/bet-place-fantan.vue` 目前把「棋盤格下注」與「籌碼選擇/編輯」兩個獨立職責混在同一個檔案裡。籌碼相關的 template（ln121~ln210 的 `<Teleport>` 區塊與編輯遮罩）、script（籌碼狀態與所有籌碼操作函式）、style（`.bet-place__fantan-chip*` 系列樣式）要抽出成獨立元件 `chips-bet.vue`，讓兩個檔案各自只有一個清楚的職責。這是純粹的機械式抽取重構，不改變任何行為。

## 範圍

**移到 `chips-bet.vue`：**

- Template：整個 `<Teleport :to="injectEl" ...>` 籌碼區塊（原 ln121~209）與編輯遮罩 `<div data-id="mask" ...>`（原 ln210，因為只在 `isEditingChips` 為真時出現，屬於籌碼元件自己的狀態）。
- Script：
  - `CHIP_COLOR_PALETTE`、`PRESET_CHIP_AMOUNTS`、`presetChips`、`customChips`、`MAX_CUSTOM_CHIPS`、`chips`、`activeChipId`、`activeChip`
  - `isEditingChips`、`editingChipId`、`editingChipColor`、`editingAmountRaw`、`nextCustomChipIndex`
  - `addRandomChip`、`finishEditingChips`、`handleChipClick`、`handleAmountInput`、`commitChipAmount`、`setChipColor`、`removeCustomChip`
  - 自己的 `useI18n()`（給「確認」按鈕用）與 `portalInject()`（Teleport 的目標元素）
  - import `formatChipAmount` from `@/utils/format`
- Style：`.bet-place__fantan-chip*`、`.bet-place__fantan-chip-popover*` 系列規則（原 ln476~647），以及對應的手機斷點覆寫（原 ln671~679）。

**留在 `bet-place-fantan.vue`：** 棋盤格盤面（ring cells、扇形菱形、屬性格）、`handleCellClick`、`handleAmountChange`，以及對應樣式。`useI18n()`（給 `getCellLabel` 用）、`options`/`amounts` props、`add-amount`/`set-amount` emits 都不變。

## 元件介面

`chips-bet.vue` 不吃任何 props，狀態完全自包含（自己的預設/自訂籌碼、編輯 UI、Teleport 目標）。

```js
// chips-bet.vue
defineEmits(["active-amount-change"]);
// 用 watch(activeChip, (chip) => emit("active-amount-change", chip?.amount ?? 0), { immediate: true })
// 在 setup 階段立即送出一次初始值，之後每次 activeChip 改變（切換籌碼、或正在使用中的籌碼金額被編輯）都會再送一次。
```

```html
<!-- bet-place-fantan.vue -->
<ChipsBet @active-amount-change="activeAmount = $event" />
```

```js
// bet-place-fantan.vue
const activeAmount = ref(0);
const handleCellClick = (option) => {
    if (!activeAmount.value) return;
    emits("add-amount", option.id, activeAmount.value);
};
```

## 邊界情況

- `activeAmount` 初始值必須在 `ChipsBet` mount 時就透過 `immediate: true` 的 watcher 同步送出，確保使用者在還沒手動切換籌碼前點格子，也能拿到預設籌碼（`presetChips[0]`，金額 1）的正確值。
- `customChips` 內的物件在 `commitChipAmount`/`addRandomChip`/`removeCustomChip`/`setChipColor` 都是用新陣列/新物件取代（既有寫法，保留不動），所以 `activeChip` 這個 computed 每次都會拿到新的物件參照，watcher 不需要 `deep: true` 就能正確觸發。
- 純搬移程式碼，不新增/不修改任何既有行為（clamp、K 縮寫、五顆自訂籌碼上限等既有邏輯照搬，不重寫）。

## 測試 / 驗證計畫

沒有既有測試套件，改動後以手動驗證為主：

1. 進入 FanTan 盤面，確認棋盤格、扇形、屬性格顯示與點擊行為與抽取前一致。
2. 確認籌碼區（預設 6 顆 + 可新增自訂籌碼）顯示與行為不變：點選籌碼、編輯自訂籌碼金額、刪除自訂籌碼、顏色選擇。
3. 選定一顆籌碼後點擊棋盤格，確認下注金額正確疊加（驗證 `active-amount-change` 有正確傳到父層）。
4. 切換籌碼後再點擊棋盤格，確認新選的籌碼金額生效（不是舊的）。
5. 手機版（`@media (max-width: 768px)`）籌碼區樣式確認與抽取前一致。
