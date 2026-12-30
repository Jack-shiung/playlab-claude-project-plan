# CRM-361: Remove Parent Merchant from Merchant Management

## Context

CRM-359 决議移除 merchant hierarchy（`parentMerchantCode` 自關聯）。原本 CRM-299 要利用這個階層做後台資料可見性，現改走 flat per-merchant 方案，hierarchy 在 runtime 已無任何 consumer，因此直接全面拿掉。

CRM-361 是對應的 FE subtask，範圍是三個頁面：Create 表單、Edit 內頁、列表頁。

---

## Files to Change

### 1. Create Merchant Modal
**`src/views/merchantList/modals/createMerchantModal.vue`**

- 移除 `<n-form-item>` Parent Merchant 整塊（含 `n-select`、`merchantOptions`、`loadingMerchants`）— lines ~20-29
- 移除 import `listMerchantDropdown` from API — line ~100
- 移除 `merchantOptions` ref、`loadingMerchants` ref — lines ~115-116
- 移除 `parentMerchantCode` from `formData` reactive — line ~120
- 移除 `fetchMerchantOptions()` 函式整塊 — lines ~132-147
- 移除 `parentMerchantCode` 驗證 rule — lines ~186-192
- 移除 payload 中的 `parentMerchantCode` — line ~208
- 移除 `onMounted` 中的 `fetchMerchantOptions()` 呼叫 — line ~241

### 2. Update Merchant Modal
**`src/views/merchantList/modals/updateMerchantModal.vue`**

- 移除 `<n-form-item>` Parent Merchant 整塊 — lines ~27-36
- 移除 import `listMerchantDropdown`（只移除此 import，`updateMerchant` 保留）— line ~103
- 移除 `merchantOptions` ref、`loadingMerchants` ref — lines ~114-115
- 移除 `parentMerchantCode` from `formData` — line ~119
- 移除 `fetchMerchantOptions()` 函式整塊 — lines ~131-146
- 移除 `props.merchant.parent_merchant_code` 的對應賦值 — line ~151
- 移除 payload 中的 `parentMerchantCode` — line ~171
- 移除 `onMounted` 中的 `fetchMerchantOptions()` 呼叫 — line ~210

### 3. Merchant List Index
**`src/views/merchantList/index.vue`**

- 移除 `parentMerchantCode` 篩選器 input（含 `n-form-item` 整塊）— lines ~19-23

### 4. useMerchantList Composable
**`src/composables/useMerchantList.js`**

- 移除 filter 初始化中的 `parentMerchantCode` 欄位 — line ~30
- 移除 column 定義中的 `Parent Merchant` 欄 — lines ~116-122

### 5. Merchant Mapper
**`src/mappers/merchantMapper.js`**

- 移除 `mapMerchantToView` 中的 `parent_merchant_code: apiMerchant.parentMerchantCode` — line ~17
- 移除 `mapMerchantFiltersToApi` 中的 `parentMerchantCode` 映射 — lines ~71-73

### 6. Agent Mapper
**`src/mappers/agentMapper.js`**

- 移除 `parent_merchant_code: merchant.parentMerchantCode` 映射 — line ~88

---

## NOT to change

- **`src/api/merchant.js`** — 不刪 `listMerchantDropdown`，仍被 `widgetSettings.js`（載入 brands）和 `editTeamMerchantModal.vue`（team 指派 merchant）使用
- **`src/stores/modules/widgetSettings.js`** — 與 Parent Merchant 無關，呼叫 `listMerchantDropdown` 是為別的用途
- **`src/views/teamList/modals/editTeamMerchantModal.vue`** — 使用 `listMerchantDropdown` 為 team 選 merchant，與 hierarchy 無關
- **Mock 檔案**（`src/mocks/`）— 不在 scope 內，保持不動

---

## Acceptance Criteria 對應

| Criteria | 對應改動 |
|---|---|
| Create/Edit 表單無 Parent Merchant 欄位，可正常建立/更新 | modals 改動 |
| 列表頁無 Parent Merchant 欄 | index.vue + useMerchantList |
| 無多餘的 merchant-list 下拉呼叫殘留 | 移除兩個 modal 中的 fetchMerchantOptions + listMerchantDropdown import |
| Safari 一併確認（CRM-254 原為 Safari bug）| 手動確認，無額外程式碼改動 |
| 載入既有 merchant 不因少欄位壞掉（CRM-188）| 移除賦值即可，不會觸發錯誤 |

---

## Verification

1. `pnpm dev` 啟動，開啟 Merchant Management 列表頁 → 確認無 Parent Merchant 欄
2. 點擊建立 Merchant → 確認表單無 Parent Merchant 欄位、無下拉 API 呼叫（DevTools Network）
3. 點擊編輯既有 Merchant → 確認表單正常載入，無 Parent Merchant 欄位
4. 執行建立/更新 → request payload 確認不含 `parentMerchantCode`
5. 確認 Widget Settings 的 brand 下拉（由 widgetSettings.js 呼叫 `listMerchantDropdown`）仍正常運作，未被波及
