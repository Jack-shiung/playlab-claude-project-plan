# IB-614 Turbo 彩種不重新整理時「最新開獎」落後一期

## Context

Jira IB-614（QA，PH）：停在下注頁不重新整理，上方「最新開獎」固定落後一期（1 分彩約 64 秒、3 分彩 184 秒、5 分彩 308 秒才更新）。
後端已優化開獎速度（ZSET、processOngoingSettlePeriodJob 改 5 秒），Edgar 12/17 指派前端處理。

**Root cause（已用 Playwright 擷取 localhost:5555 的 WS frame 確認，PH_4D_TU_1M）**
- `lotteryPeriodWs.ts:69 onPeriodInfo` 只處理 `PENDING_RESULT`：用 `nextLotteryPeriodId` publish `/app/lotteryDetail`，拿下一期資料換期。
- 這時剛封盤的那期還沒開獎，回應的 `previousPeriod` 是**再上一期**：
  `PENDING_RESULT 1229229` → detail 1229230 的 `previousPeriod = 1229228`。
- 約 1～2 秒後 topic 推 `PENDING_SETTLE`（帶 `nextLotteryPeriodId`、`result`、`fullNumber`）。
  **這時再 publish 一次 1229230，回來的 `previousPeriod` 就是 1229229（status PENDING_SETTLE、fullNumber 2683）**，兩期都驗證過。前端目前不處理 PENDING_SETTLE。
- 就算再要一次，現有程式也會擋掉：
  - `requestLotteryDetail` 同一期 10 秒內只送一次（`WS_DETAIL_RETRY_MS`），PENDING_SETTLE 通常在這 10 秒內。
  - `useGamePeriodWs.ts:34 onDetail` 期號跟目前相同就 return。
- 「最新開獎」的資料來源：header `previousDrawInfo`（`views/game/header/index.vue:277`）、首頁卡片 `components/base/lottery-number`、遊戲頁 history，都讀 `previousPeriod`。
  （`latestLotteryResult` 的 API 呼叫已註解掉，預設沒有 fullNumber，不影響。）

## 做法：PENDING_SETTLE 時再要一次本期 detail，只更新 previousPeriod

### 1. `src/hooks/ws/lotteryPeriodWs.ts`
- `onPeriodInfo` 多處理 `LOTTERY_PERIOD_STATUS.PENDING_SETTLE`：用訊息的 `nextLotteryPeriodId` 再 publish `/app/lotteryDetail`。
- 這次不吃 `requestedPeriodIds` 的 10 秒去重，改用另一個「已刷新過的封盤期號」Map（key = 訊息的 `lotteryPeriodId`，沿用 `REQUESTED_ENTRY_TTL_MS` 清理），同一期 PENDING_SETTLE 推多次只送一次。
  其餘條件照舊：`detailSubscribed` 才送；publish 失敗就從 Map 移掉。
- 連線時 `requestedPeriodIds.clear()` 那裡一起清。
- 如果 PENDING_RESULT 漏收，這一次 request 也剛好完成換期（`onDetail` 走原本的換期路徑），不用另外處理。
- 更新檔頭註解的流程說明（第 3 點：PENDING_SETTLE 再要一次，補上剛開的號碼）。

### 2. `src/stores/modules/lottery.js` — 新 action `applyLotteryPreviousPeriod(data)`
- 只在 `data.lotteryCode`、`data.lotteryPeriod.lotteryPeriodId` 都跟目前 `lotteryDetail` 相同時動作。
- `data.previousPeriod` 要有 `fullNumber`，而且 `drawTime` 不比手上的 `previousPeriod` 舊；內容相同（同期號、同 fullNumber、同 status）就不動。
- 直接改 `this.lotteryDetail.previousPeriod`，**不換掉整個 lotteryDetail、不呼叫 `updateLotteryPeriodStatus(true)`**：
  `applyLotteryDetail` 會重抓封號並 `mapGameTypeChoose()`，可能清掉玩家正在選的號碼；也不 bump `lotteryDetailSeq`。
- KENO（`lotteryCode` 含 KENO）：`lotteryStatistic` 是依歷史開獎算的，同樣在換期時抓到舊的 → 這裡順便 `getLotteryStatistic` 重抓一次（失敗就略過）。
- 回傳是否有更新。

### 3. `src/hooks/ws/useGamePeriodWs.ts` — `onDetail`
- 期號跟目前相同：改成呼叫 `lotteryStore.applyLotteryPreviousPeriod(data)`（原本直接 return）。
- 換期還在進行中（`applyingPeriodId === nextId`，正在等封號 API）時又收到同一期：原本直接丟掉；改成暫存這份 data，換期完成後（`applied` 為 true）再用它跑一次 `applyLotteryPreviousPeriod`。
  後端開獎變快後 PENDING_SETTLE 只比 PENDING_RESULT 晚 1～2 秒，這個情況會發生。
- 比較舊的期（drawTime 較早）照舊擋掉。

### 4. 首頁列表 / 手機選單（`useLotteryListPeriodWs.ts`）
- 不用改：`onDetail` → `applyLotteryPeriodToCategories` 本來就允許同一期覆蓋（`lottery.js:1005` 註解：同一期開獎時間相同照常更新），卡片的 `previousPeriod` 會一起換。
- 實測時確認卡片倒數沒有重複或閃動。

## 不做
- COMPLETED 推播不處理：PENDING_SETTLE 的回應已經帶號碼，COMPLETED 只代表派彩完成（puma 的結論）。
- 不直接拿 topic 訊息的 `result` / `fullNumber` 拼 previousPeriod：用 detail 回應的格式最一致（例如 topic 的 `issueNumber` 是 `20261217`，detail 的 previousPeriod 是 `20261217-974`）。

## 驗證（Playwright，localhost:5555 dev.ph.tc）
1. `vite build --mode dev.ph.tc` 成功。
2. 遊戲頁 PH 4D Turbo 1 Min，不重新整理跑 3 期：在頁面掛 WS frame 監聽，記錄 PENDING_SETTLE 推播時間，和 header「最新開獎」DOM 換成該期 fullNumber 的時間。
   預期：推播後 1 秒內更新（原本約 60 秒後）。
3. 換期當下有選號碼 / 輸入金額：刷新 previousPeriod 後選號、金額都還在；封號（listHotNumber）沒有被清掉。
4. KENO Turbo 1m：開獎球號橫幅和統計跟著更新。
5. PH 2D Turbo 3 Min：同樣在開獎後幾秒內更新。
6. 首頁卡片：Turbo 彩種的最新號碼在開獎後幾秒內更新，倒數沒有異常。
7. 回歸：正常換期（期號、倒數、可下注狀態）不變；非 Turbo 彩種（不走 WS）不受影響；console 無新錯誤。
8. 手機寬度 393 看一次 header。

## 收尾
- 計畫定稿後複製到 `/Users/jack/Desktop/project/plans/IB-lotto/jira-ib-614-ws-pending-settle-refresh.md`。
- 分支：`feature/IB-lotto-new`（已切換；HEAD 含 staging 的 IB-280 merge，比 origin 多 7 個 commit）。
  `.gitignore`、`src/components/base/router/index.vue` 的修改照舊不 commit。
- Commit 標題：`fix: [IB-614] refresh latest draw result on PENDING_SETTLE push`；commit 後補 MR 筆記。
