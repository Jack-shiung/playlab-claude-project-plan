# 首頁改成 per-card 更新（getLotteryDetailByPeriod）

## Context

現在首頁的更新是「**倒數歸零 → 刷整個 category**」：`card.vue` 的 `safeRefresh` → `emit('refresh', category)` → `content.vue` → `index.vue:fetchLotteryList` → `lotteryStore.refreshLotteryCategory(category)` → `listLottery({ category })`，然後 `this.lotteryByCategory = { ...舊, [category]: 新陣列 }` 整包換掉。

三個問題：

1. **一張卡到期，整個分類重拉。** 桌機 HOME 現在渲染 9 個 section，每個 section 一個 `card.vue` 實例、各自一份 debounce，`isOwnActiveTab()` 在 `activeCategory === 'HOME'` 時對所有實例都回 true（`card.vue:202`），所以同一秒可能打出多個 `listLottery`。
2. **整包重賦值。** 每次 `refreshLotteryCategory` 都做一次 `this.lotteryByCategory = {...}`，等於整張首頁的所有 Content 都 reactive 失效。
3. **同一支彩在多個 category 出現時各自獨立更新**，彼此不知道對方剛剛才拉過同一期。

改成每張卡自己打 `getLotteryDetailByPeriod({ lotteryPeriodId })`，只更新自己那一筆。

### 已實測確認的前提

用瀏覽器攔 app 自己發的請求比對兩個 endpoint 的回應（不是推測）：

| | 結果 |
|---|---|
| `getLotteryDetailByPeriod` 的 `data` vs `listLottery` 的陣列元素 | **欄位集合完全相同** —— 頂層 13 個 key、`lotteryPeriod` 內 22 個 key，兩邊零差異 |
| `isHighFrequency` | 兩個 endpoint 都有，值為 `true`（後端已上線） |
| `lotteryPeriod.nextLotteryPeriodId` | 兩個 endpoint 都有且**已有值**（例：期號 328522 → next 328523） |
| `previousPeriod` / `playStyleResList` / `isFavorite` / `lotteryCategory` | detail 都有 |

所以 detail 的 `data` 可以直接當 list item 用，不需要 merge 或補欄位。

## 已確認的決定

- **換期只看 `nextLotteryPeriodId` 在不在，不看 `isHighFrequency`。** 後端沒給的彩種就維持現狀不換期。
- **去重用「針對同一個 periodId 的 debounce」**，包在外層。
- **更新失敗靜默保留舊資料**，下一輪再試；單一彩種壞掉不影響其他卡。
- **初次載入仍然是 `listLottery`** —— 需要它才知道每個 category 有哪些彩種。只有「timer 驅動的刷新」改成 per-card。
- **`refreshLotteryCategory` 保留給使用者主動操作**（切 FAVORITE 分頁 `index.vue:167`、按收藏 `index.vue:311`）。收藏會改變清單*成員*，per-period 更新表達不了。
- **範圍只有首頁。** `mobile-lottery-selector` 維持既有的 category 刷新，兩邊機制會不一樣。

---

## 1. store：per-period 更新 + debounce 去重（`src/stores/modules/lottery.js`）

### 1.1 一個機制同時做 debounce 與 in-flight 去重

module 層 map，key 是 `lotteryPeriodId`。**entry 保留到請求 settle 才刪**，所以視窗內的呼叫者共用 promise，請求飛行中的呼叫者也共用同一個 promise —— 不需要再疊 `apiCache`。

```js
const periodUpdateQueue = new Map();   // `${lotteryPeriodId}` -> { timer, promise }
const PERIOD_UPDATE_DEBOUNCE_MS = 300;
```

```js
requestLotteryPeriodUpdate(lotteryPeriodId, { delay = PERIOD_UPDATE_DEBOUNCE_MS } = {}) {
  if (!lotteryPeriodId) return Promise.resolve(null);
  const key = String(lotteryPeriodId);

  // 視窗內或請求進行中 → 直接共用，不重排 timer
  // （每次呼叫都重排會讓一連串呼叫無限延後請求）
  const existing = periodUpdateQueue.get(key);
  if (existing) return existing.promise;

  let timer;
  const promise = new Promise((resolve) => {
    timer = setTimeout(() => resolve(this.fetchAndApplyLotteryPeriod(lotteryPeriodId)), delay);
  }).finally(() => periodUpdateQueue.delete(key));

  periodUpdateQueue.set(key, { timer, promise });
  return promise;
}
```

`fetchAndApplyLotteryPeriod` 內部自己 catch，永不 reject，所以呼叫端不需要 try/catch：

```js
async fetchAndApplyLotteryPeriod(lotteryPeriodId) {
  let data = null;
  try {
    const res = await getLotteryDetailByPeriod({ lotteryPeriodId });
    data = res?.data || null;
  } catch (error) {
    return null;   // 靜默：保留舊資料，下一輪重試
  }
  if (!data?.lotteryCode) return null;

  this.applyLotteryPeriodToCategories(data);
  return data;
}
```

`getLotteryDetailByPeriod` 已經 import 在 `lottery.js:6`。

### 1.2 寫回：比對 `lotteryCode`，不是 `lotteryPeriodId`

**這是最容易寫錯的一點**：拉 `nextLotteryPeriodId` 時回來的是*另一期*，期號和卡片目前持有的不一樣，所以只能用 `lotteryCode` 找要換掉哪一筆。

```js
applyLotteryPeriodToCategories(data) {
  const code = data.lotteryCode;
  const next = { ...this.lotteryByCategory };
  let changed = false;

  Object.keys(next).forEach((category) => {
    const list = next[category];
    const index = list?.findIndex(item => item.lotteryCode === code) ?? -1;
    if (index < 0) return;

    const previous = list[index];
    const isFavorite = data.isFavorite ?? data.isFavourite ??
      previous.isFavorite ?? previous.isFavourite ?? false;

    const copy = [...list];
    // 每個 category 各一份 clone，不能讓多個 category 指向同一個物件 ——
    // card.vue 把 _countdownInterval 寫在 item 上，共用物件會讓一張卡的
    // stopLotteryCountdown 把另一張卡的倒數關掉（既有的 favourite 淺拷貝就是這個病）。
    copy[index] = { ...data, isFavorite, isFavourite: isFavorite };
    next[category] = copy;
    changed = true;
  });

  if (!changed) return;
  this.lotteryByCategory = next;
  this.syncLotteryCategoryCache();   // 不同步的話，15 分鐘 TTL 內重掛會還原成舊期
}
```

`isFavorite` 的 fallback 鏈比照既有的 `lottery.js:691-695`，避免把使用者剛才樂觀更新的收藏狀態蓋掉。

**一次賦值換掉多個 category 的同一支彩** —— 順帶解掉 Context 的第 2 點。

## 2. `createDrawingFetchCount` 加 `targetPeriodId`（`src/utils/lottery-display.js`）

需求 2 的判斷條件和現有的 `retryAt` 完全相同（`count > 0`），所以放進同一個 factory：

```js
// 第一次更新（count 0，時間點就是 drawTime）打自己的期號 —— 這一次是為了拿本期結果。
// drawTime 過了之後（count > 0）改打 nextLotteryPeriodId，讓卡片換到下一期。
// 只看 nextLotteryPeriodId 在不在，不看 isHighFrequency。
targetPeriodId(item) {
  const count = counts.get(keyOf(item))?.[periodOf(item)];
  const period = item?.lotteryPeriod;

  return count > 0
    ? (period?.nextLotteryPeriodId ?? period?.lotteryPeriodId)
    : period?.lotteryPeriodId;
},
```

`retryAt` 與 `targetPeriodId` 就是同一個 `count > 0` 分支的兩個面向，讀起來對稱。

## 3. `card.vue`：三個更新觸發點改成 per-card

`safeRefresh` 改成 `requestUpdate(periodId)`，保留原本的閘門（`isOwnActiveTab()` + `visibilityState`），把 1 秒 debounce 交給 store（store 已按 periodId 合流，per-component debounce 是多的）：

```js
const requestUpdate = (lotteryPeriodId) => {
  if (!isOwnActiveTab()) return false
  if (typeof document !== 'undefined' && document.visibilityState === 'hidden') return false
  lotteryStore.requestLotteryPeriodUpdate(lotteryPeriodId)
  return true
}
```

三個呼叫點：

| 觸發 | 打哪個 periodId |
|---|---|
| START_BETTING 倒數結束（`:250`） | 自己的 `lotteryPeriodId`（本期剛封盤，還沒開） |
| RESULT_DRAWING 輪詢（`:262`） | 自己的 `lotteryPeriodId`（在等本期結果） |
| 開獎倒數／重試迴圈 `onFinish`（`:250` 那段的 drawIng 分支） | `drawingFetchCount.targetPeriodId(item)` |

**順序很重要**：`targetPeriodId` 要在 `update()` **之前**取，否則第一次（drawTime 當下）就會跳去打 next，拿不到本期結果。

```js
onFinish: () => {
  const periodId = drawingFetchCount.targetPeriodId(item)   // 先取
  drawingFetchCount.update(item)                            // 後加
  requestUpdate(periodId)
},
```

**重試迴圈的閘門從 `isShowDrawingTime` 改成 `hasNextLotteryPeriod`**（新的小 helper，或直接寫 `!!item?.lotteryPeriod?.nextLotteryPeriodId`）。這是為了落實「換期只看 `nextLotteryPeriodId`」：

| | 開獎倒數**文字** | 重試迴圈 | 結果 |
|---|---|---|---|
| 高頻彩（有 next） | 顯示（`isShowDrawingTime`） | 跑 | 照現狀，且會換期 |
| 低頻彩但有 next | 不顯示，純 `Awaiting draw` | 跑 | **新增**：會換期（順帶解掉這批彩種卡在 AWAITING_DRAW 的問題） |
| 沒有 next | 不顯示 | 不跑 | 維持現狀不換期 |

顯示與重試變成兩個獨立判斷。`getLotteryLabel:150` 的 `isShowDrawingTime` 不動，所以低頻彩不會多出開獎倒數文字；`drawIng: true` 寫進 `lotteryPeriod.drawCountdown` 但沒人讀，無害。

低頻彩第一輪的 `comparisonTime` 是真正的 `drawTime`（`retryAt` 為 null），可能是幾小時後才觸發 —— 這是對的，結果在那之前本來就不存在。

`onBeforeUnmount` 不變（`drawingFetchCount.clear()`）。

## 4. 移除 timer 驅動的 category 刷新鏈

- `card.vue`：`emit('refresh', props.category)` 拿掉，`defineEmits` 移除 `'refresh'`
- `content.vue:41-43`：`fetchLotteryList` 與 `'refresh'` emit 拿掉，`:11` 的 `@refresh` 綁定拿掉
- `index.vue`：三個 `@refresh="fetchLotteryList"`（`:49`、`:61`、`:82`）與 `fetchLotteryList`（`:178-181`，含裡面那行 `console.log`）拿掉

`refreshLotteryCategory`（`index.vue:316`）與 store 的 `refreshLotteryCategory` **保留** —— 切 FAVORITE 分頁與收藏操作還要用。

---

## 驗證

沒有測試框架，走 dev server + 瀏覽器：`pnpm dev:ph:tc`（現在跑在 5174）。用 devtools Network 面板 filter `getLotteryDetailByPeriod` 與 `listLottery` 數請求。

| # | 情境 | 修改前 | 修改後（預期） |
|---|---|---|---|
| 1 | 單張 KENO 卡倒數歸零 | 一次 `listLottery`，整個 category 換掉 | 一次 `getLotteryDetailByPeriod`，**零次** `listLottery`，只有那一筆變 |
| 2 | 桌機 HOME，同一支彩出現在 3 個 section，同時到期 | 3 次 `listLottery` + 3 次整包重賦值 | **1 次** `getLotteryDetailByPeriod`（debounce 合流），1 次賦值，3 張卡同時更新 |
| 3 | 高頻彩 drawTime 當下的第一次更新 | — | 請求 body 的 `lotteryPeriodId` = **自己的**期號；回應帶本期 `fullNumber`，球號出現 |
| 4 | 同一期第二次以後的更新 | — | 請求 body 的 `lotteryPeriodId` = **`nextLotteryPeriodId`**；卡片換期，`:key` 變動觸發重建，倒數重新從新期的 drawTime 算 |
| 5 | 低頻彩（有 next，如 PH_4D）到 drawTime | 零 timer、永遠卡在 Awaiting draw | 重試迴圈跑起來並換期；label 仍是純 `Awaiting draw` 不帶秒數 |
| 6 | 低頻彩（後端沒給 next） | 卡住 | **仍然卡住**（本次刻意不修） |
| 7 | 把 API 打壞（devtools 阻擋該 endpoint） | — | 卡片保留舊資料、無 console error、下一輪照樣重試 |
| 8 | 按收藏 / 切 FAVORITE 分頁 | `listLottery` | 仍然 `listLottery`（清單成員會變，不能用 per-period） |
| 9 | 切到瀏覽器其他 tab | 背景持續打 | 期間不發請求 |
| 10 | 首頁離開再回來 | — | 沒有殘留 timer；`periodUpdateQueue` 內的 pending timer 不會對已卸載的元件造成錯誤 |

最後 `pnpm build:dev:ph` 要通過。

### 需要留意的回歸點

- **`getLotteryCardKey` 含期號**（`card.vue:131`），所以換期時 Vue 會銷毀重建那張卡。要確認重建後 `drawingFetchCount.init` 因為 periodId 變了而歸零（既有邏輯就是這樣），新期的第一輪才會等真正的 drawTime。
- **`syncLotteryCategoryCache` 一定要跟著呼叫**，否則 15 分鐘 TTL 內離開再回首頁會還原成更新前的期號。
- **`isFavorite` 不要被 detail 回應蓋掉**樂觀更新的值。
