# Code Review: CRM-331 — 連線方式與操作行為

**日期：** 2026-06-09  
**分支：** feature/CRM-331  
**審查範圍：** WebSocket 連線機制、認證流程、訊息操作行為

---

## 架構概覽

LiveChat Widget 以 Vue 3 + Pinia 建構，透過 **STOMP over WebSocket** 做即時通訊，搭配 **Axios** 做 REST API 呼叫，並以 **Shadow DOM** 隔離嵌入宿主頁面。

### 連線流程

```
外部呼叫 init({ merchantCode, token })
         ↓
  ChatWidget.vue 掛載
  chatStore.initialize() — 訂閱 MessageBus 事件
         ↓
  Login.vue 顯示 (token 存在時自動驗證)
  useLogin.initLogin() → validateToken API
         ↓
  handleLogin(credentials)
  wsStore.connect() — 建立 STOMP WebSocket
         ↓
  onConnect: subscribeToTopics()
  訂閱 /user/topic/user-conversation
  訂閱 /topic/conversation-status
         ↓
  isAuthenticated = true → 顯示 ChatContent
```

---

## 🔴 Bug（影響功能正確性）

### B-1　`authStore.username` 不存在 — 使用者名稱永遠顯示 "You"

**檔案：** `src/composables/useChatContent.js:50`

```js
// 錯誤
const currentUser = computed(() => authStore.username || "You");

// 修正
const currentUser = computed(() => authStore.name || "You");
```

`authStore` 的 state 欄位是 `name`，不是 `username`。所有對話訊息的發送者名稱都會顯示 `"You"`。

---

### B-2　`connected` 在 `resolve()` 之後才設定 — Race Condition

**檔案：** `src/stores/modules/websocket.js:80-82`

```js
// 錯誤順序
resolve();
this.connected = true;   // await 結束後 connected 仍是 false
this.connecting = false;

// 修正順序
this.connected = true;
this.connecting = false;
resolve();
```

呼叫方 `await wsStore.connect()` 返回後，`wsStore.connected` 仍是 `false`，任何立即讀取 `connected` 的邏輯都會拿到錯誤值。

---

### B-3　`clientMessageId` 使用 timestamp — 同毫秒碰撞風險

**檔案：** `src/composables/useChatContent.js:86, 117, 147`

```js
// 錯誤
const clientMessageId = new Date().getTime().toString();

// 修正（uuidv4 已在 line 3 import）
const clientMessageId = uuidv4();
```

同毫秒快速連按兩次送出，兩則訊息 ID 相同，重複偵測邏輯會把第二則訊息過濾掉導致訊息消失。

---

## 🟠 潛在問題（邏輯或安全風險）

### S-1　敏感資料大量寫入 `console.log`（生產環境安全風險）

| 檔案 | 行號 | 內容 |
|------|------|------|
| `src/stores/modules/websocket.js` | 56–59 | 輸出完整 connectHeaders，含 Authorization token |
| `src/services/websocket.js` | 97 | `Attempting STOMP connection with headers:` 含 token |
| `src/utils/api.js` | 51 | 輸出所有 API response body |

建議在生產環境移除，或改為 `import.meta.env.DEV` 條件輸出。

---

### S-2　AuthStore `persist: true` — Token 存 localStorage（XSS 風險）

**檔案：** `src/stores/modules/auth.js:75`

```js
persist: true,
```

Token 存入 localStorage，宿主頁面任何 script 都能讀取。建議改為只 persist `name`、`email`，不 persist `token`：

```js
persist: {
  paths: ['name', 'email'],
},
```

---

### S-3　HTTP 與 WebSocket Authorization 格式不一致

| 路徑 | 格式 |
|------|------|
| HTTP API (`api.js:23`) | `Authorization: Bearer ${token}` |
| WebSocket (`websocket.js` store:48) | `Authorization: authStore.token` （無 Bearer prefix）|

若 server 端使用同一驗證邏輯，其中一條路徑會認證失敗。需與後端確認 WS 端預期格式並統一。

---

### S-4　`merchantCode` 預設值硬編碼為 `"YYO"`

**檔案：** `src/stores/modules/websocket.js:20`

```js
merchantCode: "YYO",  // 危險預設值
```

若宿主應用忘記設定 merchantCode，所有連線都會帶錯誤的商家代碼。應改為 `null` 並在 `connect()` 加入 guard：

```js
merchantCode: null,

// connect() 中加入
if (!this.merchantCode) {
  console.error('[WebSocket] merchantCode is not set');
  reject(new Error('merchantCode required'));
  return;
}
```

---

### S-5　`chatStore.initialize()` 訂閱從未清除 — 事件 Handler 疊加

**檔案：** `src/stores/modules/chat.js:22-50`

`initialize()` 用 `messageBus.on()` 訂閱多個事件，但沒有儲存 unsubscribe 函數。Widget `destroy()` 後再重新 `init()`，`initialize()` 再次被呼叫，handler 就會疊加，導致事件觸發多次。

建議：

```js
initialize() {
  const unsubs = [];
  unsubs.push(messageBus.on(MessageBusEvents.CONVERSATION_ID_SET, ...));
  // ...
  this._cleanup = () => unsubs.forEach(fn => fn());
},
cleanup() {
  this._cleanup?.();
},
```

---

### S-6　`validateToken` 的第三個參數被靜默丟棄

**檔案：** `src/api/auth.js:12`

```js
return api.post("/token/validate", { token, merchantCode }, { baseURL: ... });
//                                                           ↑ 這個 config 被忽略
```

`utils/api.js` 的 `post(url, param)` 只接受兩個參數，`{ baseURL: ... }` 會被當作 POST body 的一部分傳到 server。應改為直接使用 axios instance 或擴充 `api.post` 支援 config 參數。

---

## 🟡 技術債（待清理）

### T-1　Issue Types 硬編碼，API 呼叫被註解

**檔案：** `src/services/chatService.js:28-38`

```js
// TODO: Re-enable issue types API call when ready
return [
  { id: 1, name: "LOGIN_ISSUE" },
  { id: 2, name: "DEPOSIT_ISSUE" },
  { id: 3, name: "GAME_ISSUE" },
  { id: 4, name: "OTHER" }
]
```

暫時 workaround，Issue Types 完全靜態，不從後端取得。

---

### T-2　Read Receipts 功能被完全停用

**檔案：** `src/stores/modules/websocket.js:291`

```js
// UNCOMMENT BELOW TO ENABLE READ RECEIPTS
// wsService.publish(WS_ENDPOINTS.READ_MESSAGE, payload);
```

本地 state 更新為已讀，但 server 永遠不知道，已讀狀態無法同步至客服端。

---

### T-3　`sentClientMessageIds` 永不清除（輕微 memory leak）

**檔案：** `src/stores/modules/websocket.js:17`

```js
sentClientMessageIds: new Set(),  // 只增不減
```

每則訊息 ID 加入後從不移除。長時間 session 持續增長。建議在對話結束（`clearConversationId()`）時清除：

```js
clearConversationId() {
  // ...
  this.sentClientMessageIds.clear();
}
```

---

### T-4　登入失敗時直接 `location.reload()`

**檔案：** `src/components/Login.vue:157`

```js
location.reload(); // Simple reset for now or handle error better
```

整頁重整會破壞宿主應用狀態，應改為顯示錯誤訊息並允許使用者重試。

---

## 修復優先順序

| 優先 | 編號 | 問題 | 影響 |
|------|------|------|------|
| 🔴 立刻 | B-1 | `username` → `name` | 使用者名稱永遠顯示 "You" |
| 🔴 立刻 | B-3 | `clientMessageId` 改用 `uuidv4()` | 快速發送時訊息消失 |
| 🟠 本次 | B-2 | `connected` 在 resolve 前設定 | Race condition |
| 🟠 本次 | S-1 | 移除生產 console.log token | 安全性 |
| 🟠 本次 | S-3 | HTTP/WS Authorization 格式統一 | 認證可能失敗 |
| 🟠 本次 | S-4 | `merchantCode` 預設值改 `null` | 配置錯誤保護 |
| 🟠 本次 | S-2 | AuthStore persist 排除 token | XSS 風險 |
| 🟡 後續 | T-1 | Issue types 接回 API | 技術債 |
| 🟡 後續 | T-2 | Read receipts 重新啟用 | 功能缺失 |
| 🟡 後續 | T-3 | `sentClientMessageIds` 清除機制 | Memory leak |
| 🟡 後續 | T-4 | 登入失敗改為顯示錯誤 | UX |
