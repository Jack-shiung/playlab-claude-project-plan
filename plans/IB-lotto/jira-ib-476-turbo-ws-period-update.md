# IB-476：Turbo 彩種改用 STOMP WS 換期

> 預計另存：`/Users/jack/Desktop/project/plans/IB-lotto/jira-ib-476-turbo-ws-period-update.md`
> 分支 `feature/IB-lotto-new`。上一份計畫（IB-551）已經存在 `plans/IB-lotto/jira-ib-551-awaiting-draw-refresh.md`。

## Context
IB-476 要新增 14 支 Turbo 高頻彩（PH 2D/3D/4D/6D × 1/3/5 分鐘，以及 `TU_1M_KENO`、`TU_3M_KENO`）。
這些彩種 1～5 分鐘就開一期，後端改用 STOMP 推播期數狀態，前端不再靠計時器打 API 換期。

Jack 給的流程：
1. 訂閱 `/topic/lottery-period-info.${lotteryCode}`。收到 `m.data.status === 'PENDING_RESULT'` 時，`publish('/app/lotteryDetail', { lotteryPeriodId: m.data.nextLotteryPeriodId })`。
2. 訂閱 `/user/queue/lottery-detail`，收到回應後用 `useLotteryStore().applyLotteryPeriodToCategories` 更新列表。
3. 倒數結束後的更新機制依 WS 狀態切換：連線正常時用新機制，沒連上時保留舊機制。

Jack 的決定：
- **漏推播：** ~~WS 連著時開獎倒數延到 `drawTime + 10s` 才退回 `requestUpdate`~~。11/09 Jack 決定拿掉這個保底。
  - 開獎倒數歸零時如果 WS 還連著，就什麼都不做，等 `/user/queue/lottery-detail` 推來下一期直接替換。
  - 歸零時 WS 已經斷線，照舊 `requestUpdate(nextLotteryPeriodId)`。
  - `WS_DRAW_FALLBACK_MS` 已經刪除。
- **訂閱位置：** 只在列表元件掛載時訂閱，也就是首頁彩種列表和遊戲頁的手機彩種選單。
- **回應格式：** `/user/queue/lottery-detail` 是 `{ code, data }`，`data` 和 `getLotteryDetailByPeriod` 回的一樣。

## 現況（會沿用的既有機制）
- `src/core/wsClient/client.ts`
  - `wsClient.status` 是 readonly ref，值為 `'connected'` 才算連線正常。
  - `publish()` 沒連線時回傳 false。
  - 斷線重連後會照登記表自動重訂。
- `src/hooks/useWsSubscribe.ts`：destination 可以傳 getter，值是 null 就不訂，元件卸載時自動取消。`/topic/` 不帶 `auto-delete`，其他 destination 帶。
- `src/stores/modules/lottery.js`
  - `applyLotteryPeriodToCategories(data, view)`：用 lotteryCode 找到所有 category 裡的那一筆，換成 clone，再同步該 view 的 cache（`keepTimestamp`）。
  - `syncLotteryCategoryCache(view, { keepTimestamp: true })`：該 view 沒有 cache 時，`updateApiCacheData` 什麼都不做。
- `src/utils/lottery-display.js` 的 `startLotteryCountdown` 有 `retryAt` 選項：只延後 onFinish，畫面上的開獎倒數仍然對著 `drawTime`。
- 計時器在兩個地方，邏輯相同：
  - `src/views/home/lottery/card.vue` 的 `ensureLotteryDisplayTimers`
  - `src/views/game/mobile-lottery-selector/index.vue`
- 計時器裡的高頻彩舊流程：
  - **投注倒數**（`START_BETTING`）歸零 → `requestUpdate(本期 id)` 重抓本期 → 拿到新物件後，watch 重跑，開始開獎倒數。
  - **開獎倒數**（`AWAITING_DRAW`）歸零 → `requestUpdate(nextLotteryPeriodId)`。

## 修改

### 1. `src/constants/lotteryCategory.js`：Turbo 彩種清單
```js
// 改用 WS 推播換期的彩種（IB-476）
export const WS_PERIOD_LOTTERY_CODES = new Set([ 'PH_2D_TU_1M_LOTTO', ... , 'TU_1M_KENO', 'TU_3M_KENO' ])
```

### 2. `src/utils/lottery-display.js`：判斷要走哪個機制
```js
// 連線正常而且是 Turbo 彩種，換期交給 WS 推播
export const isWsPeriodUpdate = (item) =>
  WS_PERIOD_LOTTERY_CODES.has(item?.lotteryCode) && wsClient.status.value === 'connected'
export const WS_DRAW_FALLBACK_MS = 10 * 1000
```
在 onFinish 被呼叫或啟動倒數的那一刻判斷，所以 WS 中途斷線時，下一次倒數會自動退回舊機制。

### 3. 新增 `src/hooks/useLotteryPeriodWs.ts`：訂閱和 publish
```ts
useLotteryPeriodWs({ view: 'home' | 'selector', enabled?: MaybeRefOrGetter<boolean> })
```
- 對 14 支彩種各呼叫一次 `useWsSubscribe(() => enabled ? '/topic/lottery-period-info.' + code : null, onPeriodInfo)`。
- **`onPeriodInfo(m)`**
  - `m.data.status === 'PENDING_RESULT'` 而且有 `nextLotteryPeriodId` 時，`wsClient.publish('/app/lotteryDetail', { lotteryPeriodId })`。
  - 用 module 層級的 `Set` 擋掉同一個 `nextLotteryPeriodId` 重複 publish。同一期可能推好幾次，首頁和選單也可能同時掛著。
  - publish 回傳 false 就從 Set 移除，讓下次推播可以重送。
- **`useWsSubscribe(() => enabled ? '/user/queue/lottery-detail' : null, onLotteryDetail)`**
  - `onLotteryDetail(m)`：取 `m?.data`，沒有 `lotteryCode` 就略過。
  - 然後 `lotteryStore.applyLotteryPeriodToCategories(data, view)`。
  - 再對另一個 view 補一次 `syncLotteryCategoryCache(另一個 view, { keepTimestamp: true })`，因為 `lotteryByCategory` 是共用的，兩邊的 cache 都要同步。另一個 view 沒有 cache 時不會做任何事。
- 在 `src/hooks/index.js` 加上 export。

### 4. 掛載位置
- `src/views/home/lottery/index.vue`：`useLotteryPeriodWs({ view: 'home' })`
- `src/views/game/mobile-lottery-selector/index.vue`：`useLotteryPeriodWs({ view: 'selector', enabled: () => props.modelValue })`。選單關閉時不訂閱，計時器原本就會停掉。

### 5. `card.vue` 和 `mobile-lottery-selector/index.vue` 的計時器（兩邊同樣改法）
- **投注倒數 onFinish**（高頻彩分支）：
  - `isWsPeriodUpdate(item)` 成立：不打 API，改在本地呼叫 `stopLotteryCountdownForItem(item)`，再重跑一次 `ensureLotteryDisplayTimers`。這時用時間判斷已經是 `AWAITING_DRAW`，開獎倒數就會照常開始顯示。
    - card：`ensureLotteryDisplayTimers(item)`
    - selector：`ensureLotteryDisplayTimers()`
  - 不成立：照舊 `requestUpdate(lotteryPeriodId)`。
  - **實作時調整：** 不重跑 `ensureLotteryDisplayTimers`，改成兩邊各抽一個 `startDrawCountdown(item)` 直接啟動開獎倒數。
    - selector 的狀態用每秒才更新一次的 `now.value` 判斷，倒數剛歸零時可能還算成 `START_BETTING`。
    - 這時重跑 ensure 會再啟動一次投注倒數，馬上又歸零觸發 onFinish，形成同步遞迴。
- **開獎倒數**：
  - 啟動時，如果 `isWsPeriodUpdate(item)`，傳入 `retryAt: drawTime + WS_DRAW_FALLBACK_MS`。
  - onFinish 照舊是 `requestUpdate(nextLotteryPeriodId)`，作為漏推播時的保底。
  - 推播先到時，`applyLotteryPeriodToCategories` 會換成新物件，watch 會把舊 item 的倒數停掉，所以不會重複抓。
- 結果開獎中的 5 秒輪詢（`RESULT_DRAWING` 的 `startResultDrawingPolling`）和非高頻彩的 `safeRefresh` 都不動。

## 不在範圍內
- 遊戲頁本身的 `lotteryDetail`（下注區的倒數和換期）這次不接 WS，只處理列表。
- `src/stores/modules/lottery.js` 的 `sortLotteryByCategory` 目前有一段 Jack 自己加、還沒 commit 的 debug 過濾（把 Turbo 彩種濾掉，只留 PH_2D_TU_1M）。不動它，commit 時也不帶進去。commit 前提醒 Jack。
- `src/core/wsClient/index.ts` 裡 Jack 還沒 commit 的 HMR、`window.$ws` 改動，不動。

## 驗證
1. `./node_modules/.bin/vite build --mode dev.ph.tc --outDir <scratchpad>/ib476-ws` 可以編譯。
2. `pnpm dev:ph:tc`，登入後開 Lotto 頁，在 DevTools → Network → WS 確認：
   - 有 14 個 `/topic/lottery-period-info.*` 和 1 個 `/user/queue/lottery-detail` 的 SUBSCRIBE。topic 不帶 `auto-delete`。
   - 收到 `PENDING_RESULT` 後送出一次 `SEND /app/lotteryDetail`，body 是 `nextLotteryPeriodId`。
   - 收到 lottery-detail 回應後，卡片換成下一期；Network 的 XHR 沒有出現 `getLotteryDetailByPeriod`。
3. **斷線退回舊機制**：在 console 執行 `window.$ws.disconnect()`，之後換期要回到打 API 的舊流程。
4. **漏推播保底**：在 console 暫時取消 topic 訂閱，或後端暫停推播。`drawTime + 10s` 後要打 `getLotteryDetailByPeriod(next)`。
5. **手機彩種選單**：用手機寬度打開遊戲頁的選單，確認 SUBSCRIBE 出現、會換期。關閉選單後要送出 UNSUBSCRIBE。
6. **回歸**：非 Turbo 的高頻彩（例如 `TAIWAN_KENO`）和一般彩種的換期，行為要和修改前一樣。
7. 不 commit，等 Jack 指示。

## 11/09 追加：拆成首頁列表與遊戲頁兩個 composable
- 共用層 `src/hooks/lotteryPeriodWs.ts`
  - `acquireLotteryPeriodTopic(code)`：topic 訂閱用引用計數，同一支彩只送一次 SUBSCRIBE。
  - `onLotteryDetail(listener)`：`/user/queue/lottery-detail` 只訂一次，再分發給各個 listener。user queue 如果訂兩次，broker 可能把訊息輪流分給兩邊，其中一邊會漏掉。
  - PENDING_RESULT 時 publish 的去重也放在這一層。
- `useLotteryListPeriodWs({ view, enabled })`：首頁列表和手機彩種選單用，就是原本的 `useLotteryPeriodWs` 改名，依列表內容增減訂閱。
- `useGamePeriodWs(onNextPeriod)`：遊戲頁用，只訂目前的 Turbo 彩種。只處理同一支彩、而且期號比現在大的資料。
- 遊戲頁收到推播時（Jack 選「直接用推播資料」）：
  - `lotteryStore.applyLotteryDetail(data)` 直接換掉 `lotteryDetail`，並 `updateLotteryPeriodStatus(true)`。熱號和 KENO 統計在背景補抓，抽成 `fetchLotteryDetailExtras`，`getLotteryDetail` 也改用它。
  - 接著 `router.replace` 更新 query 的 `lotteryPeriodId`。
  - `home/lottery/index.vue` 的 `<Game>` key 改用 `selectedGameKey`。如果 store 已經是 query 那一期（原地換好了），就只同步 query，不重建 `<Game>`。
- 遊戲頁的 `countdownEndEvent`：
  - `isWsPeriodUpdate` 成立時，封盤只在本地呼叫 `updateLotteryPeriodStatus()`，開獎倒數歸零什麼都不做。
  - 不成立時照舊。
- 實測（本地 PH dev，`PH_2D_TU_1M_LOTTO` 的 modal）：
  - 換期 565277→565278、565278→565279 都只打了 `listHotNumber`，沒打 detail，`<Game>` 也沒有重建。
  - header 會依序顯示 `CAN_BET` → `CANNOT_BET` 加開獎倒數 → 下一期。
  - 第一次換期（565276→565277）多打了 2 次 detail，看起來是走了舊流程，原因沒有確認，之後沒有重現。

## 11/09 追加：STOMP error `not_found NOT_FOUND - no queue 'lottery-detail-user<session>'`
- 原因：`/user/queue/lottery-detail` 帶了 `auto-delete`。最後一個訂閱者 UNSUBSCRIBE 後，RabbitMQ 刪掉 queue。
  - 之後在**同一條連線**上再 SUBSCRIBE 就一定回 ERROR not_found，broker 並關掉整條連線。實測隔 1.1 秒再訂也一樣，換成新連線才正常。
  - 實際觸發的情況：離開首頁再回來、遊戲頁切換 Turbo 彩種、category 清空後重抓。
- 修法（`src/hooks/lotteryPeriodWs.ts`）：user queue 第一次有 listener 時才訂，訂了之後就不再取消。
  - `onLotteryDetail` 回傳的函式只移除 listener。
  - 斷線重連時，wsClient 的登記表會在新連線上重訂。
  - topic 照舊用引用計數取消和重訂，實測沒有問題。
- 驗證：
  - 離開首頁 1.5 秒再回來、開關遊戲 modal：都沒有 ERROR，user queue 沒有被取消。
  - 接著的換期：10 次 SEND 對到 10 次 MESSAGE，卡片正常換期。

## 11/09 追加：背景期間 WS 暫停造成推播遺失
- **A. 背景時不退回舊流程**
  - `WsClient.suspended`：WS 是因為切到背景才暫停（`wanted` 且 hidden）。
  - `isWsPeriodUpdate()` 改成：WS 已連線，或 `suspended` 時，都算 WS 模式。
  - 這樣背景計時器不再打 API。原本背景中拿到的「下一期」常常已經過期，會一期一期追著打。
- **B. 重連成功時補一次**
  - `lotteryPeriodWs.ts` 監看 `wsClient.status` 變成 connected（不含第一次連上），通知各使用者（`onWsReconnect`）。
  - 本地先用 `isStaleWsPeriod`（Turbo 彩種且 `drawTime <= now`）判斷哪些過期，沒有過期就不打 API。
  - 列表：過期項目所在的 category 各打一次 `refreshLotteryCategory`。同一個 category 同時只抓一次（module 層級的 Map 擋重複）。
  - 遊戲頁：呼叫 `getLatestLotteryPeriod({ lotteryCode })`。比手上的期號新，就 `requestLotteryDetail(latestId)` 走 WS，回應會同時更新遊戲頁和列表。
- **實測**（用覆寫 `document.visibilityState` 加上 `visibilitychange` 模擬背景）：
  - 首頁背景約 100 秒、過了 2 期：背景期間 Turbo 沒有打任何 API。回前景後只打 PH、KENO 各 1 次 `listLottery`，565363 直接跳到 565365。
  - 遊戲 modal 背景約 35 秒：回前景後打 1 次 `getLatestLotteryPeriod`，透過 WS 換到 565366，網址同步更新，只補抓熱號。
  - 背景期間看到的 `getLotteryDetailByPeriod`，請求 body 的期號是 Greece、Taiwan、Slovakia Keno（非 Turbo 高頻彩）的下一期，是這些彩種原本的舊流程，不是這次改動造成的。
- **殘留問題**：回前景時如果 WS 一直重連不上，就不會觸發 B。Turbo 卡片會停在過期的那期，要等 WS 連上，或靠 TTL、背景超過 30 分鐘的全量重抓。

## 11/09 追加：手機彩種選單打開時資料已過期（未驗證）
- 問題：選單關著時沒有訂閱，打開的那一刻才訂，所以這段期間已開獎的推播都收不到，卡片停在 `Awaiting Draw 00:00:00`。首頁從 15 分鐘 cache 掛載回來時也一樣。
- 修法（`useLotteryListPeriodWs.ts`）：訂閱從無到有建立的那一刻（`topicReleases` 從 0 變成有），也執行一次 `catchUp()`。
  - `catchUp()` 就是重連補抓用的那一個，只重抓有過期 Turbo 項目的 category。
  - `catchUp` 移到 watch 之前定義，因為 watch 帶 `immediate`，放在後面會在定義前就被呼叫。
- `dev.ph.tc` 編譯通過。**還沒在瀏覽器驗證**，Jack 11/10 上班再測：
  - 遊戲頁（手機寬度）選單關著，等超過一期再打開。應該只打一次該 category 的 `listLottery`，卡片直接換到最新一期。
  - 沒有過期項目時打開選單，不應該打任何 API。
