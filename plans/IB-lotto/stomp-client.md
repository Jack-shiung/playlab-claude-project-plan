# 建立 STOMP client（含生命週期）

> 沒有對應的 Jira 單，分支是 `feature/IB-lotto-new`。

## Context
專案要接 STOMP over WebSocket 的推播。目前完全沒有相關的套件或程式碼，只有 Jack 先建好的空資料夾 `src/core/wsClient/types/`。

Jack 已經決定：
- 用 TypeScript 寫。專案沒有 tsconfig，Vite 只會拿掉型別，不會做型別檢查，跟現有的 `useCountdown.ts` 一樣。
- 後端給原生 `ws://` / `wss://` 網址，所以只裝 `@stomp/stompjs`，不裝 SockJS。
- 跟著登入狀態走：登入後連線；登出或 401 時斷線；重新登入後用新 token 重連。
- 分頁切到背景時不斷線。回到前景時，如果連線已經斷了，就立刻重連，不等退避時間。

## 安裝
```sh
pnpm add @stomp/stompjs
```
會改到 `package.json` 和 `pnpm-lock.yaml`。如果 sandbox 擋住 registry，要開放 `registry.npmjs.org`。

## 檔案

### 1. `src/core/wsClient/types/index.ts`：型別
- `WsStatus`：`'idle' | 'connecting' | 'connected' | 'reconnecting' | 'disconnected'`
- `WsClientOptions`：`brokerURL`、`getConnectHeaders()`、`debug?`
- `WsMessageHandler<T>`：`(body: T, message: IMessage) => void`
- `WsUnsubscribe`：`() => void`

### 2. `src/core/wsClient/client.ts`：`WsClient` class
包一層 `@stomp/stompjs` 的 `Client`。

**狀態**
- `status` 是 `shallowRef<WsStatus>`，對外用 `readonly` 暴露，元件可以直接 watch。

**連線與斷線**
- `connect()`
  - 如果已經 active 就直接忽略。
  - 沒設定 `brokerURL` 的話，`console.warn` 一次就 return，讓還沒設定網址的環境照常運作。
  - 否則呼叫 `client.activate()`，並掛上 `visibilitychange` 和 `online` 監聽。
- `disconnect()`
  - 呼叫 `await client.deactivate()`，移除監聽，把狀態設成 `disconnected`。
  - **不清空訂閱登記表**。訂閱屬於元件，由元件 unmount 時自己取消。這樣重新登入後會自動恢復訂閱。
- `reconnect()`
  - 先 `deactivate()` 再 `activate()`。換 token 和回到前景時都用這個，因為 stompjs 在 active 期間再呼叫 `activate()` 會被忽略。

**送出時帶的資訊**
- `beforeConnect`：每次連線和重連前，用 `getConnectHeaders()` 重新取得 `connectHeaders`，所以重連時永遠帶最新的 token。

**重連與心跳**
- 重連用指數退避：`reconnectTimeMode: EXPONENTIAL`，`reconnectDelay` 1s，`maxReconnectDelay` 30s。
- 心跳 `heartbeatIncoming` / `heartbeatOutgoing` 都是 10s。

**事件**
- `onConnect`：狀態設成 `connected`，然後把登記表裡的訂閱全部重新訂閱一次。STOMP 斷線後原本的訂閱就失效了，必須重訂。
- `onWebSocketClose`：仍是 active 的話設成 `reconnecting`，否則設成 `disconnected`。
- `onStompError`：記錄 `headers.message`。如果是驗證失敗，交給 HTTP 的 401 流程處理登出，這裡不自己登出。

**訂閱與發送**
- `subscribe(destination, handler, headers?)`
  - 先寫進登記表（`Map<id, {destination, handler, headers, sub?}>`）。
  - 已經連線的話就立刻訂閱。
  - 回傳 unsubscribe 函式：同時從登記表移除並取消 STOMP 訂閱。可以重複呼叫。
  - body 先嘗試 `JSON.parse`，失敗就傳原始字串。
- `publish(destination, body)`
  - 沒有連線時回傳 `false`，不排隊。
  - 有連線就送出，物件會自動 `JSON.stringify`。

**回到前景／恢復網路**
- `visibilitychange` 變成 visible 或收到 `online` 事件時，如果 client 還是 active 但不是 `connected`，就呼叫 `reconnect()`，略過退避時間。

### 3. `src/core/wsClient/index.ts`：建立 singleton 並匯出
- `brokerURL` 讀 `import.meta.env.VITE_WS_URL`。
- connect headers：`{ Authorization: localStorage.getItem('token') }`。格式和 `src/utils/https.js` 的 request interceptor 一致，不加 `Bearer`。
- 開發時用 `import.meta.hot?.dispose(() => wsClient.disconnect())`，避免 HMR 後留下重複的連線。
- 匯出 `wsClient` 和型別。

### 4. `src/hooks/useWsSubscribe.ts`：元件用的 composable
- `useWsSubscribe(destination: MaybeRefOrGetter<string | null>, handler)`
- 用 `watch(() => toValue(destination), …, { immediate: true })`：destination 變了就取消舊的、訂閱新的，值是 null 就不訂閱。適合依 `lotteryCode` 組 topic 的情況。
- `onScopeDispose` 時取消訂閱。
- 回傳 `{ status }`。
- 在 `src/hooks/index.js` 加上 `export * from './useWsSubscribe'`。

### 5. `src/App.vue`：把連線綁到登入狀態
加一個獨立的 watch，不動既有的 `isLogin` watch 和 `initApp` 流程。

```js
watch(() => appStore.token, (token, oldToken) => {
  if (!token) return wsClient.disconnect()
  oldToken ? wsClient.reconnect() : wsClient.connect()
}, { immediate: true })
```

- 監看 `token` 而不是 `isLogin`，這樣 token 換掉時也會用新 token 重連。
- 401 的流程是 `setLogout(true)` 把 token 設成 null，所以會自動斷線；接著 `initApp(true)` 重新登入、`setLogin`，就會自動重連。

> 實作時的調整：改成 `watch(() => (appReady.value ? appStore.token : null), …)` 且不加 `immediate`，
> 等 `initApp` 完成才連，避免 tc 登入前先用 localStorage 裡的舊 token 連一次。

## 需要 Jack 處理的
- 在各 `.env.*` 加上 `VITE_WS_URL`。`.env*` 被 sandbox 擋住，我讀不到也改不了。
  - 沒設的環境只會出現一次 warn，不會影響其他功能。
  - 如果 standalone 和嵌入模式的網址不同，再告訴我，我會比照 `VITE_BASE_API_STANDALONE` 拆成兩個變數。
- 跟後端確認：
  - 連線要的 header 名稱和 token 格式。
  - 驗證失敗時，ERROR frame 的 message 是什麼。

這次不加任何實際的 topic 訂閱，要等後端給 destination 再接。

## 驗證
1. `./node_modules/.bin/vite build --mode dev.ph.tc --outDir <scratchpad>/stomp` 和 `--mode dev.tc` 都要能編譯。
2. 沒設 `VITE_WS_URL` 時開 dev，確認 console 只有一次 warn，首頁、下注頁、登入、登出都正常。
3. 有網址之後，在 DevTools → Network → WS 看 frame：
   - 登入：出現 `CONNECT`，帶 `Authorization`，收到 `CONNECTED`。
   - 登出：出現 `DISCONNECT`。重新登入時用的是新 token。
   - DevTools 切到 Offline：狀態變成 `reconnecting`，重連間隔逐步拉長。切回 Online 後立刻重連，原本的 `SUBSCRIBE` 會重新送出。
   - 分頁切到背景再切回來：連線還在就不動；斷了就立刻重連。
   - 有用 `useWsSubscribe` 的元件 unmount 後，送出 `UNSUBSCRIBE`。
   - HMR 存檔後，WS 連線不會變成兩條。
4. 不 commit，等 Jack 指示。
