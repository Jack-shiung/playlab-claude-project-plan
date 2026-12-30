# IB-476：Turbo WS 換期 code review 修正

> 定稿後另存：`/Users/jack/Desktop/project/plans/IB-lotto/jira-ib-476-ws-review-fixes.md`
> 上一份計畫（Turbo WS 換期實作）已存在 `plans/IB-lotto/jira-ib-476-turbo-ws-period-update.md`。
> 分支 `feature/IB-lotto-new`。

## Context
IB-476 的 9 個 commit 經過 code review，找到 10 個問題，大多出在 Turbo 彩種的 WS 換期。
共同的根本原因是：「走 WS 還是打 API」只在計時器歸零那一刻判斷一次。推播或回應沒來，就再也沒有人處理。

Jack 的決定：
- **第 2 項：** 等封號和 KENO 統計回來才換期。失敗的話照樣換期，封號先清空，背景再重試一次。
- **第 9、10 項：** 這次不做，只修 bug。
- **退回 API 的時間：** 沿用之前定的 `drawTime + 10 秒`。

## 修改

### A. 漏推播時退回 API（第 1、3 項）

**`src/utils/lottery-display.js`**：新增兩個判斷，`isWsPeriodUpdate` 本身不改。
```js
export const WS_DRAW_FALLBACK_MS = 10 * 1000
// WS 模式下開獎倒數延後到 drawTime + 10s 才觸發 onFinish；推播先到，卡片會被換掉，計時器就不會觸發
export const getWsDrawRetryAt = (item) =>
  isWsPeriodUpdate(item) ? Number(item.lotteryPeriod.drawTime) + WS_DRAW_FALLBACK_MS : undefined
// 切到背景時不打 API，等回前景重連後由補抓處理
export const shouldWaitWsCatchUp = (item) =>
  WS_PERIOD_LOTTERY_CODES.has(item?.lotteryCode) && wsClient.suspended
```

**`card.vue`、`mobile-lottery-selector/index.vue` 的 `startDrawCountdown`：**
- 傳入 `retryAt: getWsDrawRetryAt(item)`。畫面上的倒數仍然對著 `drawTime`，`startLotteryCountdown` 已經支援這個參數。
- onFinish 從 `if (isWsPeriodUpdate(item)) return` 改成 `if (shouldWaitWsCatchUp(item)) return`，其餘照舊 `requestUpdate(nextLotteryPeriodId)`。

改完後的結果：
- 推播先到：卡片被換成新物件，watch 停掉舊的計時器，不會打 API。
- 推播漏了、回應沒來，或連線一直卡在 `connecting`：10 秒後退回打 API。第 3 項因此只剩最多 10 秒的延遲。
- 在背景：不打 API，維持現在的行為。

**`src/views/game/index.vue` 的 `countdownEndEvent`：**
- WS 分支收到開獎倒數結束（`payload.nextLotteryPeriodId`）時，記下目前期號，排一個 10 秒的 `drawFallbackTimer`。
- 計時器觸發時：
  - `wsClient.suspended` 就略過。
  - `lotteryDetail` 的期號還是同一期，就走原本的換期流程。
- 原本 `payload.nextLotteryPeriodId` 那段（`router.replace` 加上 `getLotteryData`）抽成 `switchToNextPeriod(nextId)`，兩邊共用。
- `onBeforeUnmount` 時清掉計時器。

### B. 去重改成可以重送（第 1 項的 WS 端）
**`src/hooks/ws/lotteryPeriodWs.ts`：**
- `requestedPeriodIds` 從 `Set` 改成 `Map<id, requestedAt>`。同一期超過 `WS_DETAIL_RETRY_MS`（10 秒）沒有回應，就允許再送。
- 每次送出時，順便清掉超過 1 分鐘的舊 entry。
- 連上時 `clear()` 的行為保留。

效果：回應遺失後，補抓要同一期時不會再被去重擋掉。這也是之前擱著的「`requestedPeriodIds` 改成 Map」那一項。

### C. 換期前先拿到封號（第 2、8 項）
**`src/stores/modules/lottery.js`：**
- `fetchLotteryDetailExtras`：`getListHotNumber` 和 `getLotteryStatistic` 改用 `Promise.all` 同時發。
- `getLotteryDetail`：query 裡已經有 `lotteryPeriodId` 時，extras 和 detail 同時發，不用等 detail 回來。
- `applyLotteryDetail(data)` 改成 async，回傳 `true` 或 `false`：
  1. 先檢查資料完整（見 D），然後 `const seq = ++lotteryDetailSeq`。
  2. `await fetchLotteryDetailExtras(...)`，失敗就回 null。
  3. `seq !== lotteryDetailSeq` 就回 false。代表等待期間又換了期，或使用者切了別支彩。
  4. 寫入 `lotteryDetail`，寫法和現在一樣。`listHotNumber` 用 `extras?.listHotNumber ?? []`，然後 `updateLotteryPeriodStatus(true)`。
  5. extras 失敗時，背景重試一次。回來時要確認還是同一期，才寫回 `listHotNumber` 和統計，沿用現在的 `.then` 寫法。
- 等待期間舊期已經封盤，畫面停在 CANNOT_BET 和開獎倒數 00:00，不影響下注。

**`src/views/game/index.vue` 的 `useGamePeriodWs` callback：** `applyLotteryDetail` 回傳 true 才 `router.replace`。

**`src/hooks/ws/useGamePeriodWs.ts` 的 `onDetail`：** 加上 `applyingPeriodId`，同一期正在處理時，重複的推播就略過，避免多打一次 extras。

### D. 擋掉不完整的回應（第 4 項）
- **`lotteryPeriodWs.ts` 的 `onLotteryDetailMessage`：**
  - 需要 `data.lotteryCode`、`data.lotteryPeriod.lotteryPeriodId` 和 `drawTime` 都存在，才分發給 listener。
  - 否則 `console.warn('[ws] invalid lottery-detail', m?.code)` 後丟掉。
  - 用資料完整度判斷，不用 `code`，因為 WS 的成功碼還沒跟後端確認。
- **`applyLotteryPeriodToCategories` 和 `applyLotteryDetail`：** 開頭加同樣的檢查。API 那條路徑也一起受保護。

### E. 遊戲頁載入完才補抓（第 5 項）
**`src/hooks/ws/useGamePeriodWs.ts`：**
- 新增 `watch(() => [lotteryCode, isLoading, lotteryPeriodId])`。detail 載入完成，而且 `wsClient.status === 'connected'` 時，呼叫 `catchUp()`。
- 這樣涵蓋兩種情況：掛載時 WS 已經連著，以及載入比連線晚完成。
- `catchUp` 原本就只在 `isStaleWsPeriod`（`drawTime` 已過）時才動作，所以正常開頁不會多打 API。

### F. 列表補抓不重設 TTL、不倒退（第 6 項）
**`src/stores/modules/lottery.js`** 新增 `refreshLotteryCategoryPeriods(category)`：
1. `fetchLotteryListByCategory(category)`，沿用 generation 檢查。
2. 用 lotteryCode 和目前的 list 比對：手上那筆的 `drawTime` 比較新，就保留手上那筆。收藏狀態沿用 `applyLotteryPeriodToCategories` 的 fallback 鏈。
3. 兩個 view 都執行 `syncLotteryCategoryCache(view, { keepTimestamp: true })`。

**`useLotteryListPeriodWs.ts` 的 `catchUp`：** 改呼叫這個 action。首頁和選單手動刷新用的 `refreshLotteryCategory` 不動。

### G. 舊期不蓋新期（第 7 項）
**`getLotteryDetail` 的 silent 路徑：** 結果回來時，如果同一支彩，而且結果的 `drawTime` 比目前 `lotteryDetail` 的舊，就丟掉。

效果：`<Game>` 就算因為 `isUpdatedInPlace` 誤判而被重建，靜默重抓也不會把新期蓋回舊期。
殘留的情況：網址可能落後一期。重新整理後會先載入網址那一期，再由 E 的補抓跳到最新一期。

## 不在範圍內
- **第 9、10 項：** 重複程式碼，以及把判斷收進 store。card 的 `displayVersion` 也不動。
- **首頁手動刷新：** `refreshLotteryCategory` 本身也會重設 TTL。這是原本就有的行為，不是 IB-476 造成的。
- **其他還沒 commit 的檔案：** `result/`、`.gitignore`、`router/index.vue` 都不碰。

## 驗證
1. `./node_modules/.bin/vite build --mode dev.ph.tc --outDir <scratchpad>/ib476-fix` 可以編譯。
2. **正常推播：** `pnpm dev:ph:tc`，首頁、選單、遊戲頁都要在推播後換期，Network 不能出現 `getLotteryDetailByPeriod`。
3. **漏推播：** 本地暫時把 `requestLotteryDetail` 改成直接 return（不 commit）。
   - 卡片、選單、遊戲頁都要在 `drawTime + 10s` 打 API 換期。
   - 遊戲頁可以下注新的一期。
4. **背景：** 切到背景超過一期再回來。背景期間不能一期一期打 API，回前景後由補抓一次換到最新一期。
5. **舊期連結：** WS 連著時，開 `/game?lotteryCode=PH_2D_TU_1M_LOTTO&lotteryPeriodId=<舊期>`，要跳到最新一期。
6. **封號：** WS 換期時，Network 的 `listHotNumber` 要先回來，畫面才變成可下注。封號畫面顯示的要是新的一期。
7. **TTL：** 回前景補抓後，lottery category 的 apiCache timestamp 不能變。
8. **回歸：** 非 Turbo 的高頻彩（例如 `TAIWAN_KENO`）、快速泰彩和一般彩種的換期，行為要和修改前一樣。
9. 不 commit，等 Jack 指示。
