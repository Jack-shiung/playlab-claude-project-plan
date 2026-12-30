# IB-551：非高頻彩開獎後，卡片不會自己切換

> Jira 指派人是 Christine。這份是 Jack 要求的分析和修改計畫，目前**還沒動手**。分支 `feature/IB-lotto-fix`。

## 問題（QA 回報，2026-10-29 staging，時間皆為 UTC+8）
| 彩種 | 封盤 | 開獎 | 結果寫入 | 卡片顯示 |
| --- | --- | --- | --- | --- |
| Taiwan 4D | 20:00 | 20:45 | 20:46:33 | 到 21:45 都還是 Awaiting Draw，號碼是前一期的 4580 |
| Lao Lotto | 21:20 | 21:30 | 21:31:36 | 到 21:45 都還是 Awaiting Draw，號碼是前一期的 740618 |
| PH 2D（對照組） | — | 21:00 | — | 21:20 換成下一期，所以 QA 認為頁面有重抓資料 |

期望（IB-123「已開獎，等待下一期開放投注」）：顯示本期開獎號碼，右上角顯示下一期資訊。

---

## 分析結論

### 一句話
**是前端的問題。** 非高頻彩封盤之後，前端沒有安排任何「開獎後重抓」的動作，卡片就一直停在封盤那一刻抓到的資料，直到有別的事情剛好觸發重抓。後端在這個時段會回正確的下一期，只是前端沒有去抓。

### 1. 卡片什麼時候會重抓資料
`src/views/home/lottery/card.vue` 的 `ensureLotteryDisplayTimers`（約 244–292 行）只安排兩種計時器：

| 計時器 | 適用彩種 | 觸發時間 | 觸發後做什麼 |
| --- | --- | --- | --- |
| 投注倒數 | 全部 | `betEndTime` | `safeRefresh()`：重抓**這張卡所屬的 category** |
| 開獎倒數 | 只有高頻彩（`isShowDrawingTime`，如 Keno） | `drawTime` | `requestUpdate(nextLotteryPeriodId)`：抓下一期 |

非高頻彩（Taiwan 4D、Lao Lotto、各種 Stock…）封盤後就**沒有任何計時器**。

除了這兩個計時器，只有下面幾種情況會重抓。都不是「開獎」本身觸發的：
- category cache 的 15 分鐘 TTL 過期後，使用者切換 tab（`src/stores/modules/lottery.js:30`、`src/views/home/lottery/index.vue` 的 `handleChangeTabs`）。TTL 只是被動門檻，時間到了也不會自己重抓。
- 分頁在背景超過 30 分鐘後切回前景（`src/layouts/main.vue` 的 `useVisibilityRefresh`）。
- **同一個 category 裡有別的彩種倒數歸零**，順帶重抓了整個 category。

### 2. 為什麼顯示的是「Awaiting Draw ＋ 前一期號碼」
卡片手上的資料停在封盤那一刻，也就是「本期還沒開獎」的版本：
- `lotteryPeriod` 是本期，status 是 `RUNNING`，沒有結果。
- `previousPeriod` 是**前一期**，Taiwan 4D 就是 10/28 的 4580。

時間過了 `drawTime` 之後：
- `getLotteryStatus`（`src/utils/lottery-display.js` 147–151 行）判斷 `now > drawTime`，最後落到 `AWAITING_DRAW`，所以顯示 Awaiting Draw。
- `getLotteryResultNumber`（69–83 行）優先拿 `previousPeriod.fullNumber`，所以顯示前一期的號碼。

卡片的顯示邏輯本身沒有錯，錯在它看的是一份過期的資料。

### 3. QA 的時間點完全對得上
在本地 PH dev 讀 store 資料，確認了各彩種所屬的 category：

| 彩種 | 所屬 category（PH 站） |
| --- | --- |
| LAOS_LOTTO | `POPULAR`、`LAO` |
| PH_2D_LOTTO | `POPULAR`、`PH` |
| TAIWAN_4D_LOTTO | 只有 `TW` |

- **21:20 PH 2D 換期：** 21:20 正是 **Lao Lotto 的封盤時間**。Lao 的投注倒數歸零後重抓了 `POPULAR`，PH 2D 也在 `POPULAR`，所以順帶換成下一期。QA 看到的「頁面有重抓」其實只是 `POPULAR` 這一個 category 被重抓。
- **Lao Lotto：** 21:20 被重抓時還沒開獎（21:30 才開），所以拿到的仍是 Awaiting Draw。之後沒有任何計時器，就停在那裡了。
- **Taiwan 4D：** 只在 `TW`。最後一次重抓是 20:00 封盤那次，21:20 那次重抓沒有包含它，所以從 20:00 一路停到 21:45。

### 4. 為什麼判斷後端沒問題
今天 17:04 在本地讀 store 資料時，NIKKEI_NOON 剛好處在「已開獎、下一期未開放」的狀態：
- 上一期在 11/02 14:05 開獎。
- API 回的 `lotteryPeriod` 是 **11/03 14:05 才開放的下一期**，`previousPeriod` 是剛開獎那一期。
- 這時 `getLotteryStatus` 判斷 `now < betStartTime`，得到 `NEXT`，所以卡片顯示 NEXT 和本期號碼。這正是 IB-123 期望的畫面。

也就是說，只要前端在開獎後重抓一次，就會拿到正確的資料。

### 5. 還沒確認的
- QA 回報的那兩期，在「開獎到結果寫入」這 1～2 分鐘內，API 回的是 `PENDING_RESULT` 還是仍然是 `RUNNING`，目前沒有實測。下面的修法兩種情況都能處理，可以趁今晚 20:45 Taiwan 4D 開獎時在 staging 看一次。
- 遊戲頁的手機彩種選單（`src/views/game/mobile-lottery-selector/index.vue`）用的是同一套計時邏輯，有同樣的問題。

---

## 修改計畫

### 1. `src/utils/lottery-display.js`：新增共用的 helper
```js
// 非高頻彩封盤後沒有 nextLotteryPeriodId 可換，只能在開獎後重抓 category。
// drawTime 還沒到就等到 drawTime；已經過了但後端還沒切狀態，就每 15 秒重試，
// 超過 drawTime 30 分鐘就停止重試，交回 TTL 和背景喚醒的機制。
export const AWAITING_DRAW_RETRY_MS = 15 * 1000
const AWAITING_DRAW_RETRY_LIMIT_MS = 30 * 60 * 1000

export const getAwaitingDrawRefreshAt = (item, now = Date.now()) => {
  const drawTime = item?.lotteryPeriod?.drawTime
  if (!drawTime) return null
  if (now < drawTime) return drawTime
  if (now - drawTime > AWAITING_DRAW_RETRY_LIMIT_MS) return null
  return now + AWAITING_DRAW_RETRY_MS
}
```

### 2. `src/views/home/lottery/card.vue`：`ensureLotteryDisplayTimers`
- 在高頻彩的開獎倒數區塊後面，新增非高頻彩的分支：
  ```js
  if (!isShowDrawingTime(item) && displayStatus === LOTTERY_DISPLAY_STATUS.AWAITING_DRAW && !startedCountdown.has(item)) {
    const retryAt = getAwaitingDrawRefreshAt(item)
    if (retryAt) {
      startedCountdown.add(item)
      startLotteryCountdown(item, { t, drawIng: true, retryAt, onFinish: safeRefresh })
    }
  }
  ```
  - `startLotteryCountdown` 本來就支援 `retryAt`，它只決定什麼時候觸發 `onFinish`，不影響顯示。
  - 非高頻彩的 label 不讀 `drawCountdown`，所以畫面不會改變。
- 底部的 cleanup 原本是「`isShowDrawingTime && AWAITING_DRAW && started` 才 return」，改成「`AWAITING_DRAW && started` 就 return」。不改的話，剛啟動的開獎計時器會被下面的 `stopLotteryCountdownForItem` 關掉。

**重抓之後的流程**（都是既有機制，不需要新增）：
- 重抓後換成新物件，watch 會再跑一次 `ensureLotteryDisplayTimers`：
  - API 回 `PENDING_RESULT`：進入既有的 RESULT_DRAWING，每 5 秒輪詢。
  - 還是 `RUNNING` 而且已經過了 `drawTime`：15 秒後再重試。
  - 回下一期：顯示 NEXT 和本期號碼。
- `safeRefresh` 本身有 1 秒 debounce，也有 `isOwnActiveTab` 閘門。卡片不在目前的 tab 時不會打 API；切回該 tab 時，watch 的 `activeCategory` 會重新跑，計時器也會重新啟動。

### 3. `src/views/game/mobile-lottery-selector/index.vue`：同樣的兩處改動
- `onFinish` 改成 `() => refreshLotteryCategory(section.category)`。
- 選單關閉時（`!props.modelValue`），原本就會停掉所有計時器。

## 不在範圍內（要回報）
- NEXT 狀態右上角目前顯示 `Next` 加上下一期的 `betStartTime`（開放投注時間）。IB-123 和 QA 的描述寫的是「下一期開獎日期」。依 Jack 的決定這張單先不改，請 PM 確認後再處理。

## 驗證
1. `./node_modules/.bin/vite build --mode dev.ph.tc --outDir <scratchpad>/ib551` 和 `--mode dev.tc` 都要能編譯。
2. **本地模擬**（PH dev，已登入）：在 DevTools 用 JS 把某個非高頻彩的 item 複製一份，`betEndTime` 改成已經過去、`drawTime` 改成 `now + 20s`，再把 category 陣列換成新的，讓 watch 觸發。
   - 20 秒後 Network 要出現一支該 category 的 `listLottery`。
   - 回來的資料還原成真實的期數，卡片恢復正常。
   - 再模擬一次 `drawTime` 已經過去：要每 15 秒重抓一次；超過 30 分鐘的情況則不重抓。
3. **staging 實測**：
   - 20:40 開著 Lotto 頁不動。
   - 20:45 要立刻打 `listLottery?category=TW`。結果寫入後，Taiwan 4D 卡片換成本期號碼並顯示 NEXT。
   - 21:30 Lao Lotto 同樣測一次。
   - 順便記下開獎到寫入之間 API 回的 status。
4. **手機彩種選單：** 用手機寬度打開遊戲頁的彩種選單，用同樣方式模擬一次。
5. **回歸：** 高頻彩（Keno）開獎倒數換期、START_BETTING 倒數，行為都要和修改前一樣。
6. 不 commit，等 Jack 指示。
