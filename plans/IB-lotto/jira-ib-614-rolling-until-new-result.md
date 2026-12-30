# IB-614 延續：等開獎到新結果入庫前，號碼持續滾動（待做，只有分析）

狀態：2026-12-23 分析完成，未改 code。使用者先去處理 bug，回來再決定下面三點後開工。
分支：feature/IB-lotto-new（IB-614 f2a604d 已 merge 進 staging）。

## 需求
Turbo 彩種在 Awaiting Draw 倒數時，「最新開獎」號碼要滾動；因為等 WS 回應有時間差，要判斷拿到新的開獎結果後才停止滾動。

## 現況（2026-12-23 看 code + dev 實測）
| 位置 | 等開獎倒數 | 開獎後～換期前（約 1 秒） | 換期後～新結果到（約 1–2 秒） |
|---|---|---|---|
| PH 2D/3D/4D/6D 遊戲頁 header | 不滾，顯示上一期 | 不滾，上一期 | 不滾，顯示**再上一期**（舊） |
| KENO 橫幅 | 滾 | 停，閃出上一期 | 停，**再上一期**（舊） |
| 首頁卡片／手機選單 | 滾 | 滾 | 停，**再上一期**（舊） |

- KENO 橫幅：`views/game/header/index.vue:84` `:pending="isAwaitingDraw"`，只看時間（betEndTime < now < drawTime）。
- PH header 號碼 `BaseLotteryNumber`（index.vue 約 92、167 行）沒接 `rolling`；元件本身已支援 `rolling` prop（`components/base/lottery-number/index.vue`）。
- 首頁卡片 `views/home/lottery/card.vue:218 isResultDrawing`、手機選單 `views/game/mobile-lottery-selector/index.vue:139`：靠 `getLotteryStatus`，now >= drawTime 時落到 AWAITING_DRAW 會滾；換期後 RUNNING → START_BETTING 就停，顯示舊結果。
- 參考實作：快速泰彩 `views/game/thai-fast/result-strip.vue`（封盤到下一期開盤滾動）。

## 判斷「新結果到了」
`previousPeriod.nextLotteryPeriodId === lotteryPeriod.lotteryPeriodId` → 上一期結果是最新的。
- dev 實測：PH_2D_TU_1M 剛換到 1330281，previousPeriod = 1330279、其 nextLotteryPeriodId = 1330280 ≠ 1330281（落後那段）；其他 Turbo 換期後都相等。
- 不用期號 +1（期號不保證遞增）；不用時間差（PH Turbo 的 betStartTime 是當天 00:00，算不出上一期開獎時間）。
- 剛進頁面 / 重新整理也適用。

要滾的條件（**只限 WS Turbo，`WS_PERIOD_LOTTERY_CODES`**）：
1. 本期已封盤（now > betEndTime）→ 涵蓋等開獎倒數，和開獎後還沒換期那段；或
2. `previousPeriod.nextLotteryPeriodId !== lotteryPeriod.lotteryPeriodId` → 換期了，新結果還沒到。
都不成立 → 停止滾動，顯示新號碼。

**範圍一定要限 WS Turbo**：SLOVAKIA_KENO、GREECE_KENO、TAIWAN_KENO 也是 isHighFrequency，但 previousPeriod 平常就落後一期（例：prevNext 1338837、本期 1338838、prevId 1338836），套條件 2 會一直滾。這三支維持現在只看時間的滾動。

## 建議做法
- `utils/lottery-display.js` 加共用判斷 `isLatestResultPending(item, { now })`。
- 遊戲頁 header：PH 號碼接 `:rolling`；KENO 橫幅 `pending` 改用此判斷（標籤 ? 跟著）。header 已有 900ms interval，時間條件可沿用它驅動重算。
- 首頁卡片 / 手機選單 `isResultDrawing` 加上條件 2。

## 待使用者決定
1. 範圍：只改遊戲頁 header，還是首頁卡片／手機選單一起？（建議一起，判斷共用）
2. 放棄滾動的上限：PENDING_SETTLE 沒推（WS 斷線、後端慢）時條件 2 會一直成立。建議換期後最多滾 30 秒，之後顯示手上的舊結果；或一直滾到結果出來。
3. 滾動時旁邊的期號：現在顯示舊那期的期號，配滾球會誤導。封盤到換期這段可用本期 issueNumber（正在開的那期）；換期後只能靠 header 記住的期號，剛進頁面不知道。建議：滾動時顯示正在開的那期，不知道就先不顯示。

## 驗證（開工後）
Playwright localhost:5555（dev.ph.tc）：PH 4D TU 1M、KENO TU 1M、PH 2D TU 3M（mobile 393）、首頁卡片；量「停止滾動」與 PENDING_SETTLE 推播 / 新號碼出現的時間差；確認 SLOVAKIA/GREECE/TAIWAN KENO 不會一直滾；console 無新錯誤。
