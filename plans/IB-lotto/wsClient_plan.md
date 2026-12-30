# WebSocket 基礎建設規劃（移植 funkyrocket wsClient）

## Context

後續會有 WebSocket 計畫，但後端的**訊息協議、連線 URL、驗證方式都還沒定案**。
這次先把通用基礎建設做好：以 `~/shiung/funkyrocket-jj/src/core/wsClient/` 為範本移植（保持 TS），
修掉範本的已知問題，把連線生命週期綁到本專案的登入狀態，並列出之後要用推播取代的輪詢點。

**這次不改任何現有頁面行為**：URL 未設定時 client 不會連線，上線後零影響。

已確認：推播內容未定 → 訊息型別只做可擴充骨架；範圍 = 基礎建設 + 接入點設計；保持 TS；URL/驗證抽象成單一 resolver。

---

## 範本結構與已知問題

範本：`wsBase.ts`（連線/重連/send/subscribe）、`wsObservables.ts`（key → listeners registry）、
`utils.ts`（debug log、jsonParse、bindUrl）、`types/`（options、ActionType enum + MessageMap）。
使用端 `composables/useWebsocket` 逐一 subscribe → 轉發到 mitt → 頁面 `emitter.on`。

移植時一併修：

| # | 問題 | 範本位置 | 修法 |
|---|---|---|---|
| 1 | 心跳只有 option，邏輯是 `// TODO` | `wsBase.ts:154` | `onopen` 起計時，每 `heartbeatTimeout` 送 `heartbeatMessage`（或呼叫 `heartbeatFunc`）；收到任何訊息重置計時，逾時 → `close(1006)` 觸發重連 |
| 2 | `reconnectAttempts: -1`（註解說無限）實際是**一次都不重連**：`count > -1` 第一次就成立 | `wsBase.ts:87-90` | `max < 0` 視為無限 |
| 3 | 「已在重連中」也呼叫 `forbiddenCb`，誤報連線被拒 | `wsBase.ts:90-95` | 重連中 → 直接 return；超過上限才 forbiddenCb |
| 4 | 固定 3 秒重試，無退避 | `wsBase.ts:103-107` | 指數退避 3s→6s→12s，封頂 30s |
| 5 | `waitingSocketClosed/Connect` 每 10ms polling、永不 timeout | `wsBase.ts:157-176` | 改掛 `onclose`/`onopen` 的一次性 promise + timeout |
| 6 | `unsubscribe` 重複呼叫時 `splice(-1, 1)` 會刪掉最後一個 listener | `wsObservables.ts:13-15` | listeners 改用 `Set` |
| 7 | observables 是 module 級 singleton，多個 instance 共用 listener | `wsObservables.ts:44` | 每個 `wsBase` instance 自己 new 一份 |
| 8 | 單一 listener throw 會中斷後面的 listener | `wsObservables.ts:20` | `forEach` + 各自 try/catch |
| 9 | 重連沿用舊 params，token 換了就永遠連不上 | `reconnect()` | 每次 connect 前呼叫 `options.resolveParams?.()` 重新取 |
| 10 | `messageHandler` 宣告了沒用；`types/common.d.ts` 被 `index.ts` 以值的形式 `export *`（runtime 被 import 到就會 resolve 失敗） | `types/` | 移除 `messageHandler`；`common.d.ts` 改名 `options.ts` |

不移植的：mitt 層。本專案沒有 event bus，且 wsBase 自己就有 subscribe；WS handler 直接呼叫現有 store action 即可，少一層轉發。

---

## 實作步驟

### 1. 移植 client — `src/core/wsClient/`（新增，TS）

```
src/core/wsClient/
  index.ts          // export createWebsocket, wsBase, types
  wsBase.ts         // 套上表格 #1–#9 的修正
  wsObservables.ts  // per-instance、Set-based（#6–#8）
  utils.ts          // debugMessage / jsonParse / bindUrl 照搬
  types/
    options.ts      // WebSocketOptions（+ resolveParams、移除 messageHandler）
    message.ts      // ActionType enum（空骨架）+ MessageMap + typed subscribe 用的泛型
    index.ts
```

- debug 開關從 `sessionStorage.omg` 改成 `localStorage.wsDebug === 'true'`；`window._ws` 只在 `import.meta.env.DEV` 掛。
- `genObservekey` 預設 `(msg) => \`action_${msg?.action ?? 'other'}\``，協議定案後只改這裡和 `message.ts`。
- `subscribe` 加泛型：`subscribe<K extends keyof MessageMap>(action: K, cb: (m: MessageMap[K]) => void)`。
- 注意：專案**沒有 tsconfig / typescript 依賴**，Vite 只剝型別不檢查（同既有的 `src/stores/index.ts`、`src/i18n/lang.ts`）。型別目前只當文件與 IDE 提示；要真的檢查需另加 tsconfig + vue-tsc，不在本次範圍。

### 2. 連線設定 resolver — `src/core/wsClient/config.ts`（新增）

```ts
// 唯一決定「連哪裡、帶什麼驗證」的地方。後端定案後只改這個檔案。
export const resolveWsConfig = (): { url: string; params: Record<string, string> } | null
```

- 暫定實作：`import.meta.env.VITE_WS_URL`（standalone 用 `VITE_WS_URL_STANDALONE`，比照 `src/utils/https.js:18` 的 baseURL 判斷），params 帶 `localStorage.token`。
- 回傳 `null`（env 沒設）→ 不連線。**目前所有 `.env.*` 都沒有這個變數，所以上線後不會有任何連線行為。**
- 若之後改成「login/getBalance 回傳 socketUrl + socketToken」，只改這裡（從 accountStore 取）。

### 3. 連線生命週期 — `src/composables/useWsLifecycle.js`（新增），在 `src/App.vue` setup 呼叫一次

App.vue 永不卸載，等同全域；比照 App.vue 現有的 `isLogin` watcher 寫法：

- `watch(() => appStore.token, ...)`（用 token 而非 isLogin：401 重新登入是 token → null → 新 token，要能換新驗證重連）
  - token 有值且 `resolveWsConfig()` 非 null → `ws.setUrl / setParams` → `close(1006)` → `connect()`（範本 `useWebsocket.wsConnect` 的做法）
  - token 為 null → `ws.close()`（1000，不重連）。401 → `setLogout` 會自動走到這裡，不用改 `setLogout` 或 `https.js`。
- `forbiddenCb`（重連用盡）：先只 `console.warn`；不影響既有 REST 流程，頁面照舊靠輪詢運作。
- 重連成功（第二次以後的 `onopen`）發一個 `RESYNC` 內部通知：斷線期間漏掉的推播要靠一次 REST 補齊（見下方接入點）。wsBase 加一個 `onReconnected` callback option 即可，不需要 event bus。

### 4. 訊息 handler 註冊點 — `src/core/wsClient/handlers.js`（新增，先空殼）

- 匯出 `registerWsHandlers(ws)`，在 `useWsLifecycle` 裡呼叫；每個 action 一個 handler，handler 只呼叫既有 store action（表格見下）。
- 協議未定 → 這次只放註解範本，不註冊任何 action。

---

## 接入點設計（這次只列，不改）

原則：**handler 寫進既有 store action，元件不動；上線初期 WS 與現有輪詢並行，確認穩定後再拿掉輪詢。**

| 假設推播 | 目前怎麼保持新鮮 | WS handler 應呼叫的入口 |
|---|---|---|
| 期數狀態變更（封盤、換期） | 卡片倒數到 0 才打 API：`src/views/home/lottery/card.vue:243-291`、`src/views/game/mobile-lottery-selector/index.vue:213-276` | `lotteryStore.applyLotteryPeriodToCategories(data, view)`（`src/stores/modules/lottery.js:645`，已接受完整 period payload、比對 lotteryCode、保留收藏、不重設 TTL） |
| 遊戲頁換期 | 遊戲 header 的 900ms 倒數 → `countdownEnd` → `src/views/game/index.vue:576-596` `countdownEndEvent` | 同 `countdownEndEvent({ silent: true, nextLotteryPeriodId })`；只處理目前 `lotteryCode` 相符的訊息 |
| 開獎結果 | 5 秒輪詢 `startResultDrawingPolling`（`src/utils/lottery-display.js:228-241`）；yeekee 等 3 秒（`src/views/yeekee/index.vue:60-66`）；keno `fetchNewestResult`（`src/views/result/keno-result.vue:26-46`） | 首頁/選單：`applyLotteryPeriodToCategories`；yeekee/keno 頁：各自的 fetch 函式（要先抽到 store 或用 subscribe 在元件內接） |
| 餘額變動 | 只有登入、點擊、下注成功後才刷新；**結算後完全不會刷新** | `accountStore` 直接寫 `user.balance`（或呼叫 `getBalanceData()`，`src/stores/modules/account.js:25`，已有 in-flight 去重） |
| 熱門號 / 關閉號 / 賠率變動 | 只在進遊戲頁與下注後拉 `getListHotNumber`；變動要等下注失敗（300026 / 300049）才知道 | 合併進 `lotteryStore.listHotNumber`，只處理目前 `lotteryPeriodId` 的訊息；賠率變動沿用 `isPayoutChanged` 標記（`src/views/price/confirm.vue:146-165`） |
| 踢線 / session 失效 | 等任一 API 回 401 | `appStore.setLogout(true)` + `router.push(home)`，跟 `src/utils/https.js` 的 401 分支一致；同樣要防重複觸發 |
| 斷線重連（RESYNC） | — | 首頁：`resetLotteryCategoriesMemory()` 交給首頁 watcher 重抓（同 `src/layouts/main.vue` 背景喚醒的做法）；遊戲頁：`getLotteryDetail(query, null, { silent: true })`；餘額：`getBalanceData()` |

註：`src/hooks/useVisibilityRefresh.js`（`src/layouts/main.vue:38-40`）處理背景喚醒；WS 上線後，分頁回前景若 socket 已斷，重連成功的 RESYNC 會涵蓋同一件事，兩者可並存。

---

## 要修改 / 新增的檔案

- 新增：`src/core/wsClient/`（index.ts、wsBase.ts、wsObservables.ts、utils.ts、config.ts、handlers.js、types/）
- 新增：`src/composables/useWsLifecycle.js`
- 修改：`src/App.vue` — setup 裡呼叫 `useWsLifecycle()`（一行）

---

## 驗證

1. `pnpm build:dev` 通過；沒設 `VITE_WS_URL` 時 Network 面板沒有任何 ws 連線（零影響）。
2. 本機假 server：在 scratchpad 用 node + `ws` 套件起一個會回 echo、能手動推訊息、能手動斷線的 server；暫時設 `VITE_WS_URL=ws://localhost:8080`（`.env.dev` 被 sandbox 擋讀寫，由使用者自行設定）後 `pnpm dev`：
   - 登入後建立連線；登出（Header 的登出）→ close code 1000、不重連
   - 用 Local Overrides 讓任一 API 回 `{"code":"401"}` → 連線關閉；tc 重新登入後用新 token 重連
   - 關掉 server → 依 3s/6s/12s… 退避重連；重開 server → 連上且觸發 RESYNC
   - server 停止回應（不關連線）→ 心跳逾時 → 自動重連
   - `localStorage.wsDebug = 'true'` 後 console 可看到收發 log
3. client 單元行為（DevTools console 對 `window._ws` 操作）：同一 listener `unsubscribe()` 呼叫兩次不會刪到別人；一個 listener throw 不影響其他 listener。
