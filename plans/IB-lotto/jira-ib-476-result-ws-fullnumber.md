# 結果頁：用 WS 補開獎號碼並跟著推播更新

> 定稿後另存：`/Users/jack/Desktop/project/plans/IB-lotto/jira-ib-476-result-ws-fullnumber.md`
> 分支 `feature/IB-lotto-new`。上一份計畫（review 修正）已存在 `plans/IB-lotto/jira-ib-476-ws-review-fixes.md`。

## Context
結果頁 `src/views/result/index.vue` 用 `getLotteryPeriodHistoryByDate` 拿當天結果，有 15 分鐘快取加 SWR。
開獎後 API 或快取裡沒有 `fullNumber`，PH 卡片就一直顯示 `--`；Turbo 每 1、3、5 分鐘開一期，卡片也不會跟著換。

Jack 要的流程：
1. **第一次拿到 API 列表後**：沒有 `fullNumber` 的期，透過 `/app/lotteryDetail` 去要，回應走 `/user/queue/lottery-detail`。這就是他 527–584 行測試的行為。
2. **之後**：每支 lotteryCode 訂 `/topic/lottery-period-info.<code>`，有推播就去拿那期的結果來更新卡片。

已確認：
- 範圍是 **PH 模式下的全部彩種**。非 PH 模式畫面讀的是 `result` map，不啟用。
- Turbo 推來列表上沒有的新一期時，**把卡片換成最新一期的結果**。只換開獎時間比較新的。

### 測試程式現在的問題（hook 要避開）
1. **重複訂閱 user queue**：`useWsSubscribe('/user/queue/lottery-detail')` 和 `lotteryPeriodWs.ts` 的共用訂閱同時存在。
   - broker 會把訊息輪流分給兩個訂閱者，遊戲頁或列表會漏掉換期。
   - 離開結果頁時會 UNSUBSCRIBE，auto-delete 會刪掉 queue。之後在同一條連線上再訂，就會 not_found，整條 WS 斷線。這是最嚴重的問題。
2. **`watchEffect` 每次都把整個 Set 重送**，沒有去重，也沒有重試間隔。WS 還沒連上就送的話會直接丟掉，之後也不會補。
3. **`previousPeriod.fullNumber` 退路會寫錯期**：它是要求那一期的上一期。
4. **`updateList` 用 category + lotteryCode 比對**：FAVORITE 區塊不會更新，也沒有檢查回來的是不是同一期或比較新的一期。
5. **還沒開獎的期也會馬上送**：回應裡沒有號碼就從 Set 刪掉，之後不會再要。

### 推播內容
依 `docs/ws-connection-flow.md`，topic 推的是 `{ lotteryPeriodId, nextLotteryPeriodId, status }`，不保證帶 `fullNumber`。
`feature.vue` 讀的 `m.data.fullNumber` 不一定存在，所以號碼一律用 `/app/lotteryDetail` 拿。

## 修改

### A. 新增 `src/hooks/ws/useResultPeriodWs.ts`

```ts
export const useResultPeriodWs = ({
  periods,      // MaybeRefOrGetter<Array<{ lotteryPeriodId, lotteryCode, drawTime, fullNumber? }>>：列表攤平後的期數
  subscribe,    // MaybeRefOrGetter<boolean>：要不要訂 topic（只在選的是今天時為 true）
  onResult,     // (data: LotteryDetailData) => void：拿到帶 fullNumber 的那期資料
  enabled = true,
}) => void
```

**等待中的期** `waiting: Map<lotteryPeriodId, { lotteryCode, dueAt }>`，來源有兩個：
- **列表**：watch `periods`，把沒有 `fullNumber` 的期加進來，`dueAt = drawTime`。已經有號碼或已經不在列表上的期就移除，例如換了日期。
- **推播**：topic 推來 `lotteryPeriodId` 時：
  - 那期已經有號碼（在列表上而且有 `fullNumber`），就不處理。
  - 否則加進 `waiting`，`dueAt = now`（推播代表那期已經到開獎階段）。

**要資料**：`tick()`
- `wsClient.suspended` 時跳過。
- 對 `waiting` 裡 `dueAt <= now` 的期呼叫 `requestLotteryDetail(id)`。它已經有 10 秒去重和重送，沒有訂閱 user queue 時也不會送。
- `now - dueAt` 超過 `WS_RESULT_MAX_WAIT_MS`（30 分鐘）的期移除，之後交給 API 快取到期重抓。
- `waiting` 不是空的時候跑 `setInterval(tick, 10s)`，空了就停。
- `waiting` 有變動時，以及 `onWsConnected` 時，各立刻 tick 一次。
- 回應沒有號碼的話，下一輪會自然重送，每 10 秒一次。

**收回應**：`onLotteryDetail(listener)`，沿用 `lotteryPeriodWs.ts` 的共用 user queue，不自己訂。
- `waiting` 不是空的才掛 listener，空了就釋放。
- 回應的 `lotteryPeriod.lotteryPeriodId` 不在 `waiting` 裡就略過。遊戲頁或列表的換期回應也會分發到這裡，靠這一步擋掉。
- `lotteryPeriod.fullNumber` 沒有值就略過，等下一輪。
- 有值就 `onResult(data)`，然後從 `waiting` 移除。不用 `previousPeriod`。

**topic 訂閱**：
- 每支 PH lotteryCode 直接用 `wsClient.subscribe('/topic/lottery-period-info.<code>', handler)`。
  - 不走 `acquireLotteryPeriodTopic`，因為它收到 PENDING_RESULT 會順便要下一期，結果頁不需要，會多打一堆請求。
  - `/topic` 重複訂閱沒有問題：每個訂閱各有一個 queue、都收得到，也不帶 auto-delete，取消不會影響別人。
- `subscribe` 為 true 時才訂。代碼組合用排序後 join 的字串當 key，有變才增減訂閱，寫法同 `useLotteryListPeriodWs`。
- `onScopeDispose` 時清掉計時器、listener、topic 訂閱和 `offConnected`。

在 `src/hooks/index.js` 加上 `export * from './ws/useResultPeriodWs'`。

### B. `src/views/result/index.vue`
- 刪掉 527–584 行的測試程式：`requestIds`、`hasSendList`、`updateList`、`useWsSubscribe('/user/queue/lottery-detail')`，以及兩個 `watchEffect`。
- 移除用不到的 import：`wsClient`、`useWsSubscribe`、`watchEffect`，以及 template 已經註解掉的 `Feature`。
- 新增 `isToday`：比較 `format(date.value, 'dd/MM/yyyy')` 和 `getDisplayTodayLocalMidnight()` 的日期。
- 掛上 hook：
  ```js
  useResultPeriodWs({
      enabled: isPHMode,
      subscribe: isToday,
      periods: () => list.value
          .filter(section => section.category !== 'FAVORITE')   // FAVORITE 是複本
          .flatMap(section => section.lotteryPeriodList),
      onResult: applyPeriodResult,
  })
  ```
- 新增純函式 `mergePeriodResult(periodList, data)`：對 `lotteryCode` 相同的每一筆
  - **同一期**：補 `fullNumber`。回應有 `result` 也一起帶上。
  - **不同期，卡片還沒有號碼，或回應的 `drawTime` 比較新**：換成新一期，也就是 Turbo 的情況。
    （實測：Turbo 在 API 裡給的是當天最後一期，狀態是 RUNNING，drawTime 在隔天 00:59，所以沒有號碼的卡一律換。）
    - 保留卡片原有的欄位：名稱、收藏狀態、`nth` 等。
    - 覆寫 `lotteryPeriodId`、`drawTime`、`fullNumber`、`result`。`result` 沒有值時沿用 `preResult` 佔位。
  - **回應的期比較舊**：不動。期號不保證遞增，所以用 `drawTime` 比。
- `applyPeriodResult(data)`：
  - 對所有區塊（含 FAVORITE）跑 `mergePeriodResult`，寫回 `list.value`。
  - 同一份邏輯用 `getAnyApiCache(getResultCacheKey())` 加 `updateApiCacheData` 更新原始快取，不改 timestamp。這樣回到這頁時不會閃 `--`。
- `feature.vue` 不動，是 Jack 的另一個做法。

## 已知限制
- 背景或斷線期間漏掉的推播不會補。
  - Turbo 回前景後，下一期推播（最多 5 分鐘）就會換上。
  - 一天一期的彩種，等 API 快取到期由 SWR 重抓。
  - 需要的話可以再加：回前景時重抓列表。
- topic 如果只在 PENDING_RESULT 推一次，號碼要靠之後每 10 秒輪詢 `/app/lotteryDetail` 拿到。最多等 30 分鐘。

## 驗證
1. `./node_modules/.bin/vite build --mode dev.ph.tc --outDir <scratchpad>/result-ws` 能編譯。
2. `pnpm dev:ph:tc`，打開結果頁，日期選今天：
   - 首次載入時沒號碼的已開獎期，會送 `/app/lotteryDetail`，拿到後從 `--` 變成號碼。
   - Turbo 1M 每一期開獎後，卡片換成新一期的日期和號碼。FAVORITE 區塊也跟著換。
   - 還沒到開獎時間的期不會送請求。沒號碼時每 10 秒重送一次，每期一次。
3. 換成昨天：topic 訂閱取消，不送請求。
4. 離開結果頁：WS 不斷線（沒有 not_found），到遊戲頁 Turbo 換期正常。
5. 回到結果頁：快取已經有新號碼，不會閃 `--`。
6. 切到背景：不送請求。回前景連上後立刻補一次。
7. 不 commit，等 Jack 指示。
