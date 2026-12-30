# CRM-387 Close chat (ends conversation) + minimize button

## Context

目前 X 按鈕只是呼叫 `toggleChat()` 讓 `isOpen = false`，並不會結束對話，也沒有最小化狀態。  
CRM-387 要求：X 按鈕結束對話（customer-initiated）；新增最小化按鈕縮小視窗但不結束對話。  
無 customer-initiated close conversation API endpoint，關閉採 client-side 清除對話狀態實作。

## 需求分析

1. **Close button (X)** → 結束對話（清除本地對話狀態）並關閉 widget
2. **Minimize button (新增)** → 縮小視窗，對話狀態保留，點觸發按鈕可恢復
3. 兩個動作都可在 widget 內執行（AC 3）

## 組件盤點

| 區塊 | 使用組件 | 來源 |
|------|---------|------|
| 確認對話框 | `Popup.vue` | 現有 base component |
| 最小化/關閉按鈕 | 內嵌 SVG（chevron-down + X） | ChatContainer.vue 現有模式 |

> 無需新建 component。Naive UI 在此為純 Widget 專案中未引入。

## 狀態設計

### 新增狀態（`useChatWidget.js`）

```js
const isMinimized = ref(false)

const minimizeChat = () => { isMinimized.value = true }
const maximizeChat = () => { isMinimized.value = false }

const endConversation = () => {
  chatStore.clearConversationId()          // 觸發 CONVERSATION_ENDED event
  conversationService.clearConversation()  // local service reset
  isMinimized.value = false
  isOpen.value = false
}
```

**狀態矩陣：**

| isOpen | isMinimized | 顯示 |
|--------|-------------|------|
| true | false | 完整 widget 視窗 |
| false | true | 觸發按鈕（對話保留，點擊恢復） |
| false | false | 觸發按鈕（全新狀態） |

### 觸發按鈕點擊邏輯更新（`ChatWidget.vue`）

```js
const onTriggerClick = () => {
  if (isMinimized.value) {
    isMinimized.value = false
    isOpen.value = true   // 直接恢復，不重置對話
  } else {
    toggleChat()          // 原有邏輯
  }
}
```

## 實作步驟

### 1. `src/composables/useChatWidget.js`
- 新增 `isMinimized` ref
- 新增 `minimizeChat()`、`maximizeChat()`
- 新增 `endConversation()`（呼叫 `chatStore.clearConversationId()` + `conversationService.clearConversation()`）
- 在 `window.__CHAT_WIDGET_REGISTER__` 的 controls 中登記 minimize 方法
- return 中加入 `isMinimized`、`minimizeChat`、`maximizeChat`、`endConversation`

### 2. `src/components/ChatContainer.vue`
- 在 `.cw-chat-header` 的 close button **之前**新增 minimize button：
  ```html
  <button @click="$emit('minimize')" class="cw-minimize-btn" aria-label="Minimize">
    <!-- chevron-down SVG (24x24) -->
    <svg ...><path d="M6 9l6 6 6-6" .../></svg>
  </button>
  ```
- emit 宣告加入 `'minimize'`
- 樣式與現有 `.cw-close-btn` 相同

### 3. `src/components/ChatWidget.vue`
- `<ChatContainer>` 加上 `@minimize="minimizeChat"`
- 將 `@close="toggleChat"` 改為 `@close="onCloseRequest"`
- 新增確認對話框（用現有 `Popup.vue`）：

```js
const showCloseConfirm = ref(false)

const onCloseRequest = () => {
  if (chatStore.conversationStarted) {
    showCloseConfirm.value = true  // 進行中對話 → 顯示確認
  } else {
    toggleChat()  // 尚未開始對話 → 直接關閉
  }
}

const onConfirmClose = () => {
  showCloseConfirm.value = false
  endConversation()
}
```

- 更新觸發按鈕 `onTriggerClick()`：minimized 時直接恢復

### 4. 確認對話框文字（`src/i18n/*/index.js`）
在所有語系加入 key：
```
widget.confirmClose.title: "End Conversation?"
widget.confirmClose.message: "Are you sure you want to end this conversation?"
widget.confirmClose.confirm: "End Chat"
widget.confirmClose.cancel: "Cancel"
```

## 可複用的現有函式

- `chatStore.clearConversationId()` — `src/stores/modules/chat.js:68` — 清除對話 ID，emit CONVERSATION_ENDED
- `conversationService.clearConversation()` — `src/services/conversationService.js:126` — local service reset
- `Popup.vue` — `src/components/Popup.vue` — 現有 popup/modal 元件
- `toggleChat()` — `src/composables/useChatWidget.js` — 原有關閉邏輯（無對話時沿用）

## 注意事項

- **無後端 API** — 目前無 `/app/closeConversation` WebSocket endpoint，關閉為純 client-side 清除。若後端需同步，待 CRM-386（parent ticket）確認後補充。
- Minimize 不可清除對話狀態（WebSocket 保持連線）
- 若對話尚未開始（`!conversationStarted`），X 按鈕直接關閉，不需確認框
- 語系檔需同步更新全部已支援語言（en, zh_cn, zh_tw, ms, bu, bn, km, id, vi, tl, pt, es, ne, hi, ta, lo, th）

## Verification

1. `npm run dev` 啟動 demo server
2. 開啟 widget，確認 header 出現兩個按鈕（minimize chevron + X）
3. 點 minimize → widget 縮小（觸發按鈕出現），對話不中斷
4. 點觸發按鈕 → widget 恢復，對話訊息仍在
5. 開始對話後點 X → 確認框出現
6. 確認關閉 → 對話狀態清除，下次開啟從頭開始
7. 未開始對話時點 X → 無確認框，直接關閉
