# feature/thai-fast-lottery → staging

> 12/01 補建。以下三筆是事後依當時 session 的驗證紀錄補寫，數值都是當時實測；之後每次 commit 都會直接追加。

## 0a123bc feat(thai-fast): O1 mobile board dropdown, O9/O20 mobile pills, O25 Type numbers fits first screen
- 日期：2026-12-01
- 改了什麼：
  - O1：PC 保留上注區／下注區分頁；手機改回下拉（`button.tf-board-select`，34px、主色框），選完自動收合。
  - O9：手機玩法列頁籤 36px（軌道 44px）。
  - O20 ②：手機輸入方式按鈕改用 PC 的 game-type-pills 樣式，一列等分、高 40px，文字過長顯示省略號。
  - O25：Type numbers 輸入框 PC 112px／手機 76px，手機間距收緊、隱藏 Numbers 膠囊；Add 按鈕顯示實際注數（「Add N entries」）。
  - 新增 `grid-selection.js` 的 `createAddEntryCounter`：注數規則跟 store 的 `setBettingList` 一致（Reverse 換成直選、每個號碼的 tod、排序後去重、同數字 ROLL 擋掉、封號不算、沒有 ticket 分組的選項不算），號碼表和 Type numbers 共用。
  - 移除已無引用的 i18n key `tf-batch-add`（en／th）。
- 影響範圍：只有快速泰彩（THAI_FAST_30S／1M／90S）的投注區；共用的 choose／type 頁只在快速泰彩分支用到新 counter。
- 測試結果：
  - 環境：localhost:5174（pnpm dev），PC 1440、手機 393／360（同源 iframe）。
  - O1：手機下拉切換上注區／下注區正常，選完收合。
  - O9：頁籤 36px、軌道 44px。
  - O20 ②：按鈕 40px、PC 樣式；泰文「โต๊ด24กลับ」寬 64px，在 360px 寬可用的 72px 內放得下。
  - O25：手機輸入框 76px，Numbers 膠囊隱藏；Add 的注數和實際加入一致：FIX FRONT 20／20、另外三組 2／2、4／4、6／6（修正前 FIX FRONT 顯示 40 實加 20）。
  - 回歸：Hanoi 點號碼可加入、再點可移除。
  - console：無錯誤。
  - code review：subagent review 後修正注數不一致（排序去重、同數字 ROLL、TF_TOD 封號 key），通過。
- 截圖：無（未保存）
- 未修／待確認（low）：注數沒扣掉注單裡已有的重複號碼和 3000 上限；tod 不符時「Add 0 entries」按鈕仍可按（目前 UI 走不到）；換玩法後同時有 tod 12、21 時，21 會被略過（注數是對的）。

## 48558ff fix(history): restore THAI_LOTTO table layout, keep cards for Thai Fast only
- 日期：2026-12-01
- 改了什麼：
  - 開獎歷史的「Draw results」標題和卡片清單，條件從 `isThaiLotto`（含 THAI_LOTTO）改成 `isThaiFast`。
  - 歷史頁的 `isThaiHistory` 只認快速泰彩：THAI_LOTTO 不再多一圈邊框，表格在手機可以左右捲動。
  - 補回 d7367ab 刪掉的手機表格規則（column-gap 0、12px）。
  - 刪掉沒用到的 `history-draw-card-hint`、`history-results-loaded`（en／th）和對應 CSS。
- 影響範圍：THAI_LOTTO 的歷史頁和遊戲頁 Info 彈窗的歷史分頁回到加快速泰彩之前的表格；快速泰彩不變。
- 測試結果：
  - 環境：localhost:5174，PC、手機 393（iframe）。
  - /history/THAI_LOTTO：沒有「Draw results」、沒有卡片，表格 25 列；手機字級 12px、欄距 0，沒有左右溢出。
  - /history/THAI_FAST_1M：「Draw results」標題（18px）、搜尋列、50 張卡片都在。
  - 比對：script 中 THAI_LOTTO 的欄位、日期格式、每頁筆數、API 參數和加快速泰彩前（89c5bcf~1）相同；手機表格 CSS 和 d7367ab~1 相同。
  - console：無錯誤。
  - code review：本 session review，無問題。
- 截圖：無
- 未修／待確認：無

## a11b34c temp
- 日期：2026-12-01（Jack 切分支前自己做的 WIP commit）
- 內容：開獎歷史頁第 2 批 O26、O27、O28、O33
  - O26：日期欄改用 NDatePicker（同 Award 頁設定，dd/MM/yyyy、未來日不可選、Clear／Today 主色文字連結；樣式全在該 picker 的 theme-overrides，main.css 的全域 `.n-date-picker` 只在本元件內蓋掉）；查無結果顯示 `tf-hist-empty`。
  - O27：返回列改 Award 圖示、拿掉「Draw results」（歷史頁和 Info 彈窗）、30s／1min／1.5min 頻率分頁（router.replace，鍵盤 ←／→）。
  - O28：PC 日期 200px、期號 240px；搜尋後顯示 Date／Round 條件標籤（可個別移除）和 Reset，表單的 Clear 拿掉。
  - O33：More details 分類標籤改淡灰底無框。
  - 全彩種（畫面不變）：歷史頁 `lotteryID` 跟著 `route.params.id`；`loadHistory` 改成新查詢一律送出、只採用最後一次回應。
  - en／th 各新增 11 個 key（泰文待確認翻譯）。
- 影響範圍：快速泰彩的歷史頁和 Info 彈窗歷史分頁；上面兩項全彩種改動。
- 測試結果：
  - 編譯：`pnpm build:dev` 成功（✓ built in 8s）。
  - 環境：localhost:5174，PC 1440、手機 393（iframe），Info 彈窗。
  - O26：日期框 200×40、圓角 7px、框線 rgb(203,217,229)；面板圓角 8px、選中日期 6px；Clear／Today 32px、#0099FF、無框；12/2 以後 39 格停用；查無結果文字和虛線框符合設計稿。
  - O27：award.webp 圖示；分頁外框 232×40、每個 72×32、選中 #0099FF 底白字；手機每個 110×36、在標題下方；點擊和鍵盤切換時網址、標題、圖示、清單都更新，條件清空，history 沒有多出紀錄。
  - O28：日期 x=106 寬 200、期號 x=316 寬 240；標籤 28px 高，可移除，Reset 清空全部。
  - O33：border 0、背景 #EAF0F6、圓角 4px、11px、600；Info 彈窗數值相同。
  - 手機 393：scrollWidth = clientWidth = 393；日曆面板 290 寬，沒有超出。
  - 回歸：THAI_LOTTO、HANOI_LOTTO 歷史頁仍是表格加 Rate 圖示，沒有分頁和搜尋列；Award 頁日期選擇器不變（132×34 膠囊、Now 按鈕 22px 有框）。
  - console：無新錯誤。
  - code review：subagent review，無 high。
- 截圖：當時存在系統暫存資料夾，未搬到本資料夾（可能已被清）。
- 未修／待確認：
  - M1（中）完整期號搜尋沒驗日期（`20271231-5` 可設未來日；`20261332-5` 溢位，日曆和標籤／API 不一致）。
  - L2 移除 Date 標籤後期號框仍是完整期號；L3 ≤600px 日期欄獨佔一行；L4 裝置時區比玩家慢時 Today 選到昨天；L5 API 失敗也顯示查無資料；L6 移除標籤／Reset 後焦點掉到 body；L7 未知 THAI_FAST id 時分頁無法用鍵盤進入；L8 手機 Info 彈窗日曆面板待實機確認。
  - Nit：`history-draw-results` 已無人用；`resetSearch`／`clearSearchDate` 重複。
  - 待 Jack 確認：「Draw results」兩處都拿掉；Clear 改 Reset；條件標籤也在 Info 彈窗；選日期就直接查詢。
  - 待後端：staging `listLotteryPeriodHistory` 不理會 `nth`，期數查詢沒效果。
  - commit 訊息是 `temp`，開 MR 前要改或開 Draft。
- **12/02 註記**：branch 已 reset 回 `48558ff`，這筆 commit 不在 branch 上了。內容加上 M1／L2／L3／L5／nit 修正都還在 worktree，未 commit；之後重新 commit 時開新的一筆，這筆只留作驗證紀錄。

## 113a4b8 feat(thai-fast): history page O26–O28, O33, O34; award icon on all history pages
- 日期：2026-12-02（取代已 reset 的 a11b34c temp；內容＝a11b34c＋review 修正＋O34＋O27 全站圖示）
- 改了什麼：
  - O26：日期欄改用 NDatePicker（同 Award 頁設定，dd/MM/yyyy、未來日不可選、Clear／Today 主色文字連結，樣式都在該 picker 的 theme-overrides）；查無結果顯示 `tf-hist-empty`，載入失敗顯示 `tf-hist-load-error`。
  - O27：30s／1min／1.5min 頻率分頁（router.replace，鍵盤 ←／→）；拿掉「Draw results」（歷史頁和 Info 彈窗）。
  - O27（全站，設計 C16）：所有彩種歷史頁返回列圖示 Rate → Award。
  - O28：PC 日期 200px、期號 240px；條件標籤（可個別移除）＋ Reset，取代表單 Clear；完整期號驗證（真實日期、不晚於玩家時區今天、期數 > 0）；移除 Date 標籤或從日曆換日期時，期號框改成只留期數；≤600px 日期／期號各半一行。
  - O33：Big／Small、Odd／Even、生肖改淡灰底無框標籤（12px）。
  - O34：字級對齊站台規範：分頁、日期框、期號框、Search、Clear／Today、查無結果、條件標籤、Reset 14px；標籤 ✕、分類標籤 12px。期號框／Search 在 Info 彈窗也 14px（與日期框一致，設計稿只寫歷史頁）。
  - 全彩種（畫面不變）：歷史頁 `lotteryID` 跟著 `route.params.id`；`loadHistory` 只採用最後一次回應、接住錯誤（console.error）、Load more 失敗時頁數退回並保留按鈕。
  - i18n（en／th）：新增 `tf-hist-today`、`tf-hist-empty`、`tf-hist-load-error`、`tf-hist-showing`、`tf-hist-filter-date`、`tf-hist-filter-round`、`tf-hist-remove-filter`、`tf-hist-reset`、`tf-hist-freq-aria`、`tf-freq-30s／1m／90s`（泰文待確認）；刪除 `history-draw-results`。
- 影響範圍：快速泰彩歷史頁與遊戲頁 Info 彈窗歷史分頁；所有彩種歷史頁的標題圖示；共用 `loadHistory` 的請求／錯誤處理。THAI_LOTTO、HANOI 等表格版面不能變。
- 測試結果：
  - 環境：localhost:5174（pnpm dev），PC 1195、手機 320／360／700（同源 iframe）。12/01 a11b34c 的 O26／O27／O28／O33 量測見上一筆，這次未重量。
  - M1：`20271231-5`、`20261332-5`、`20260230-3`、`20261130-0` → 錯誤訊息、無條件標籤；`20261201-5` → Date 01/12/2026＋Round 5。
  - L2：移除 Date 標籤後期號框 `20261201-5` → `5`，再按 Search 日期不回來。
  - 日期選取：搜 `20261201-5` 後日曆選 12/2 → 標籤 Date 02/12＋Round 5、期號框 `5`，再按 Search 仍是 02/12。
  - L3：320／360 寬日期與期號各 118／138px 同一行、Search 下一行滿寬；700 寬三者同一行；三種寬度 scrollWidth 都沒溢出。
  - L5：模擬網路失敗 → 「Couldn't load draw results. Please try again later.」；恢復後 Reset 回 50 張卡。
  - Load more 失敗：按鈕保留，重試送出的仍是 page 1，卡片 50 → 100。
  - O34：分頁、日期框、期號框、Search、條件列、標籤、Reset 14px；標籤 ✕、分類標籤 12px。
  - O27：THAI_FAST_1M、THAI_LOTTO、HANOI_LOTTO 都是 award.webp。
  - 回歸：THAI_LOTTO、HANOI_LOTTO 表格 25 列、無搜尋列與分頁；Award 頁日期選擇器 132×34 不變。Info 彈窗這次沒重開（只有字級改動）。
  - API：staging `listLotteryPeriodHistory` 帶 `periodDate` 有效（90S 某日 total 960），帶 `nth`（數字／字串）或 issueNumber、round 等名稱都被忽略（total 26312 同未篩選）。
  - console：除模擬失敗那筆 `[lottery-history] load failed` 外無錯誤。
  - code review：subagent review，無 high；中 1（日曆換日期期號框殘留完整期號）、低 1（Load more 失敗跳頁／按鈕消失）已修並實測。
- 截圖：`feature-thai-fast-lottery/hist-m1-invalid-issue.jpg`、`hist-l5-load-error.jpg`、`hist-l3-mobile-360.png`、`hist-o27-thai-fast-award.png`、`hist-o27-thai-lotto-award.png`
- 未修／待確認：
  - 待後端：`nth` 沒有篩選，Round No. 搜尋無效（前端請求正確）。
  - 待確認：三個頻率分頁寫死，某品牌沒開 THAI_FAST_90S 時仍會出現；泰文翻譯。
  - 低：360 寬期號框 placeholder 被截；L4 裝置時區比玩家慢時 Today 選到昨天；L6 移除標籤／Reset 後焦點掉到 body；L7 未知 THAI_FAST id 時分頁無法用鍵盤進入；L8 手機 Info 彈窗日曆待實機。
  - Nit：日期不存在／未來日的錯誤訊息仍是格式提示；期號框草稿會被 Date ✕ 覆蓋；Search 按鈕 class 名 `lottery-history__clear`。
  - 設計決定照實作 commit（Jack 未提異議）：「Draw results」兩處都拿掉、Clear 改 Reset、條件標籤也在 Info 彈窗、選日期就直接查詢。

## a4c0339 fix(thai-fast): dedupe history load-more pages shifted by new draws
- 日期：2026-12-02
- 改了什麼：
  - 開獎歷史 Load more 接新的一頁時，用 `lotteryPeriodId`（沒有則用 `issueNumber`，再沒有則用 `lotteryCode-periodDate-nth`）去掉已在清單裡的期別。原因：API 用 page／size 從最新一期往回位移，第一頁載入後開出新的一期，下一頁開頭就會跟目前清單結尾重疊。
  - 只對快速泰彩生效（`isThaiFast`）；要全站套用拿掉該判斷即可。
- 影響範圍：快速泰彩歷史頁與 Info 彈窗歷史分頁的 Load more；其他彩種照原本直接接上。
- 測試結果：
  - 環境：localhost:5174（pnpm dev），PC，/history/THAI_FAST_30S。
  - 第一頁 1195～1146 期；等 69 秒後按 Load more，API 原始回應（`page: 1`）從 1147 開始，1147、1146 與第一頁重複（問題重現）。
  - 畫面：98 張卡片、沒有重複期號，接縫 1147 → 1146 → 1145 → 1144 連續不缺期。
  - 回歸：其他彩種走原本的接法（程式分流，未另外實測）。
  - console：無新錯誤（`BaseButton` 無法解析、`inject()` 兩筆 Vue warn 來自登入相關元件，與本次無關）。
  - code review：未做（改動 16 行，自行檢查）。
- 截圖：無
- 未修／待確認：
  - 低：第一頁載入後新開超過一頁（50 期）才按 Load more，整頁都是重複，按下去畫面不會變，要再按一次。
  - 第一頁不會自動加入新期數，屬第 3 批 O29。

## 584b902 fix(history): dedupe load-more pages for all lotteries
- 日期：2026-12-02
- 改了什麼：a4c0339 的 Load more 去重從只限快速泰彩改成所有彩種（拿掉 `appendHistoryPage` 的 `isThaiFast` 判斷）。比對鍵不變：`lotteryPeriodId` → `issueNumber` → `lotteryCode-periodDate-nth`。
- 影響範圍：所有彩種的歷史頁與遊戲頁 Info 彈窗歷史分頁的 Load more。只會拿掉清單裡已有的期別，不重疊時結果和以前相同。
- 測試結果：
  - 環境：localhost:5174（pnpm dev），PC。
  - API 資料：YK5、YK15、HANOI_LOTTO、THAI_LOTTO、LAOS_LOTTO 各取 25 筆，`lotteryPeriodId` 都有值且不重複。KENO 系列（BEIJING／TAIWAN／CANADA_BCLC）staging 回 code 300002，無法測。
  - YK5 實測：第一頁 24 列（Round 50～27），等新的一期開出後按 Load more，API 回傳的 `page: 1` 從 Round 27 開始（與第一頁最後一列重複，問題重現）；畫面 47 列、無重複，交接處 29 → 28 → 27 → 26 → 25 連續。
  - 回歸：HANOI_LOTTO Load more 24 → 48 列（API 回 24 筆全部加上）；THAI_LOTTO 24 → 42 列（API 回 18 筆，total 42）；兩者都沒有重複列、沒有少資料。快速泰彩的程式路徑和 a4c0339 實測時相同，這次未重測。
  - console：無錯誤。
  - code review：未做（改動 3 行，自行檢查）。
- 截圖：無
- 未修／待確認：同 a4c0339（新開超過一頁才按 Load more 時整頁重複，畫面不變，要再按一次）。

## bd4b94b fix(thai-fast): O12 header shows Awaiting Draw while the board is closed
- 日期：2026-12-03
- 改了什麼：
  - O12 頁首：快速泰彩封盤到開獎之間，改顯示既有的紅色鎖頭加「Awaiting Draw 倒數」（PC、手機都是）。原本頁首一直停在封盤倒數 00:00:00，封盤分支永遠不會出現。拿掉 `awaitingDrawLabel`，快速泰彩的頁首文字從 Board Closed 改成 Awaiting Draw。
  - O12 封盤卡文案照設計稿改成「Round N · Awaiting Draw 倒數」和「Betting reopens for Round N+1」。期號不是純數字時，改用原本的 `tf-board-next-round`。
  - i18n：`tf-board-draw-in` 改成 `tf-board-reopens`（en／th）。泰文「เปิดรับแทงงวด {0}」是草稿，標在待確認翻譯（O12）。
  - 手機：拿掉 `.game-header__mobile-time.game-title--awaiting-draw` 的 `flex-basis: 100%`，倒數跟 Rule、Round 留在同一行。
- 影響範圍：只有快速泰彩的頁首（`views/game/header/index.vue`，非快速泰彩的條件和文字不變）、封盤卡（`bet-content/index.vue`）、`thai-fast/workspace.css`。KU 版面共用頁首，所以 KU 封盤時也會顯示 Awaiting Draw（沒有實測）。
- 測試結果：
  - 環境：localhost:5174（mode dev），THAI_FAST_30S，PC 1440；手機用同站 393px iframe
  - 發現：staging 比對（12/03，第 1600 期）封盤卡出現時頁首仍是「Betting closes in:」，沒有 `.game-title--awaiting-draw`
  - PC 封盤（第 1648 期）：頁首「🔒 Awaiting Draw 00:00:01」，文字、倒數、鎖頭都是 rgb(255, 4, 79)。封盤卡「Round 1648 · Awaiting Draw 00:00:01」和「Betting reopens for Round 1649」
  - PC 開獎後：頁首回到「Betting closes in: 00:00:26」，下一期封盤卡消失
  - 手機封盤：「Awaiting Draw 00:00:02」14px，和 Rule 同一行（y=58，Rule 在 y=54）。`.game-header__2` 高度封盤前後都是 40px。修正前會換到第二行
  - 回歸：沒有實測其他彩種。非快速泰彩的 v-if 條件和文字跟原本一樣（只有 `isThaiFast` 分支改了）
  - console：只有載入時就有的 `Failed to resolve component: BaseButton` 和 `inject() can only be used inside setup()`，跟這次修改無關
  - code review：未做
- 截圖：無
- 未修／待確認：泰文 `tf-board-reopens` 待確認翻譯；KU 版面封盤沒有實測

## 085e3b7 fix(thai-fast): O20 collapsed Quick pick / Contains digit card is one row on mobile
- 日期：2026-12-03
- 改了什麼：O20 ⑤⑥ 手機（≤768px）的 `.tf-bulk--mobile`／`.tf-bulk--contains`：padding 改 `0 12px`，margin-bottom 改 12px，`.tf-bulk__head` min-height 44px，`.tf-bulk__body` padding-bottom 12px。收合時只剩一行標題。
- 影響範圍：只動快速泰彩手機號碼表的 Quick pick（3D／2D 直選 Number grid）和 Contains digit（2 位 โต๊ด Number grid）卡片。PC 的 Contains digit 卡不能收合，維持 padding 12px、margin-bottom 16px。
- 測試結果：
  - 環境：localhost:5174（mode dev），THAI_FAST_90S，PC 1440；手機用同站 393px iframe
  - 發現：staging 比對（12/03）U08、U13、U18、U21、L02、L05、L08 手機收合卡 371x70（padding 12px、mb 16px），設計約 46px
  - 手機 Front 3 Top → Number grid（Quick pick）：收合 371x46、展開 371x210、再收合 371x46，padding 0px 12px、mb 12px
  - 手機 Front 2 Top → Number grid（Quick pick）：收合 371x46、展開 371x210
  - 手機 Front 2 Top Tod → Number grid（Contains digit）：收合 371x46、展開 371x164，截圖確認展開後數字鈕上下間距正常
  - 回歸：PC Contains digit 952x108，padding 12px、mb 16px，跟原本一樣；PC 號碼表 `.tf-bulk--table` 不受影響
  - console：無錯誤
  - code review：未做
- 截圖：無
- 未修／待確認：無

## 0de9a4f fix(thai-fast): O10/O14 rule example and history numbers use the result-strip tokens
- 日期：2026-12-03
- 改了什麼：
  - Rule 彈窗範例開獎 `.tf-guide-draw-grid`：頭獎改 `--color-primary`（原本 #b13d50），其他號碼改 `--font-color`（原本 #244e74），letter-spacing 改 0（原本 .04em）。
  - 玩法範例步驟 `.tf-example-step > strong`：改 `--font-color`（原本 #214c73）。
  - 歷史卡快速泰彩（`.thai-result-card--fast`）：Front 3、Last 3、2D Lower 號碼改 `--font-color`。原本沒指定顏色，吃到卡片的 #213a50。
- 影響範圍：ThaiFastGuide／ThaiFastExample 只在快速泰彩出現（rule 元件、info-popup、rule 頁、play-help 都用 isThaiFastLottery 判斷）。歷史卡只動 `--fast`，正式泰彩不變。
- 測試結果：
  - 環境：localhost:5174（mode dev），THAI_FAST_90S，PC 1440
  - 發現：staging 比對（12/03）TF-O06 Rule 範例頭獎 rgb(177,61,80)、其他號碼 rgb(36,78,116)、字距 0.8px；TF-O07 History 非頭獎號碼 rgb(33,58,80)
  - Rule 彈窗：頭獎 589227 rgb(0,153,255)；259 / 552、375 / 927、06 rgb(61,61,61)；letter-spacing normal
  - 範例步驟號碼 227／722：rgb(61,61,61)
  - History 彈窗：頭獎 587891 rgb(0,153,255)；178、307、325、758、87 rgb(61,61,61)；截圖版面正常
  - 回歸：沒有實測正式泰彩（只動 `--fast` 和快速泰彩專用元件）
  - console：無錯誤
  - code review：未做
- 截圖：無
- 未修／待確認：手機寬度沒有量 Rule／History 彈窗（只改顏色和字距，沒有改版面）

## 385714f feat(game): bet-count badge on the mobile Enter Price button
- 日期：2026-12-03
- 改了什麼：手機底部 Enter Price 按鈕加注數徽章 `.game-mobile-footer__enter-count`：白底、主色字、12px、20px 高膠囊，0 注不顯示。數字一般彩種取 `order.totalTicket`，PH 模式取 `phMobileCartState.count`。設計來源是 TF-S01 修改後的手機圖和原型 `.tfp-badge`，O 規格裡沒有這項；Jack 決定全站都做。
- 影響範圍：所有彩種的手機底部 Enter Price 按鈕（`views/game/index.vue`）。PC 不受影響。
- 測試結果：
  - 環境：localhost:5174（mode dev），手機 393px 同站 iframe
  - 發現：staging 比對（12/03）TF-S01 手機加 3 注後按鈕只有「Enter Price」，沒有徽章
  - Thai Lottery 1.5min 加注前：「Enter Price」，沒有徽章
  - Type numbers 加 3 注（1234 5678 9012）：「Enter Price」＋徽章「3」，20x20、白底、rgb(0,153,255)、12px，按鈕維持 267x46，截圖跟設計圖一致
  - 回歸：Hanoi Lotto（封盤、0 注）沒有徽章、按鈕停用
  - console：無錯誤
  - code review：未做
- 截圖：無
- 未修／待確認：非快速泰彩加注後的徽章沒有實測（Hanoi 封盤），邏輯跟快速泰彩相同；PH 模式沒有實測

## 54d0001 fix(rule): restore the original rule styling for non-Thai-Fast lotteries
- 日期：2026-12-03
- 改了什麼：拿掉 `src/components/rule/index.vue`、`src/components/lottery/info-popup/index.vue`、`src/views/rule/index.vue`（2 處）非快速泰彩 `v-else` 上的 `class="lottery-rules-prose"`，恢復成 d7367ab 之前的寫法。`reading.css` 不動，快速泰彩 ThaiFastGuide「完整規則」裡的 `.lottery-rules-prose` 照舊（Jack 選 A 案）。
- 影響範圍：所有非快速泰彩彩種的規則：Rule 頁、遊戲頁 Rule 彈窗（info-popup）、`components/rule`。恢復原本的編號清單，沒有卡片外框，文字顏色回到原本。快速泰彩不變。
- 測試結果：
  - 環境：localhost:5174（mode dev），PC 1440
  - Rule 頁 Yeekee 5 Minutes：編號清單、沒有卡片外框，截圖是原本的樣子
  - Rule 頁 Thai Lotto：`rate-content__list` 是 decimal，`.rate-content__section` border 0、背景透明
  - Rule 頁 Thai Fast Lotto：仍是 guide，完整規則 `.rate-content__section` 1px 外框、rgb(249,251,253) 底，清單 disc（不變）
  - Hanoi Lotto 遊戲頁 Rule 彈窗：沒有 `lottery-rules-prose`，清單 decimal
  - 回歸：staging 的 /rule 會被導回首頁，沒拿到修改前的對照；PH 模式的 `ul.number-list` 沒有實測
  - console：無錯誤
  - code review：未做
- 截圖：無
- 未修／待確認：PH 模式規則沒有實測

## 3167c60 feat(thai-fast): history page O29–O32 one row per draw, new-draw notice, load progress
- 日期：2026-12-09
- 改了什麼：依 12/09 設計稿（版本 1796794432-1067；O30 改成每期附日期、不做日期群組，O31 改用 BaseDataTable 列樣式）：
  - 新增 `components/lottery/history/thai-result-row.vue`（O30／O31）：PC 一期一列（期號＋「dd MMM yyyy · HH:mm:ss」、頭獎、Front 3、Last 3、2 digits、展開箭頭），列樣式 #F7F8F9、6px 圓角、列距 8px，表頭 #DBE3E7；手機兩行附小標；點整列展開 Issue＋Front／Last 3 Top 計算（O33 標籤）。
  - `components/lottery/history/index.vue` 新增 `layout` prop。`rows` 時：
    - 表頭。
    - O29：沒有篩選、分頁在前景時，每期輪詢第一頁。新期數先累計成「N new draw results · Show」，按了才插入並標示 1.6 秒；第一頁全是新的就整頁重載。輪詢有自己的世代計數（Load more 不會中斷），卸載時停止。
    - O32：「Showing N of M draws」（M＝pagination.total 扣掉還沒插入的新期數）、全部載完的結尾文字、手機 Back to top。
  - `views/history/index.vue` 傳 `layout="rows"`（只有快速泰彩生效；遊戲內 History 彈窗不傳，維持卡片）。
  - O34：頭獎 24／20px、號碼 18／16px。
  - i18n 新增 `tf-hp-*` 共 10 個（en／th，泰文標待確認翻譯 O29–O32）。
- 影響範圍：只有快速泰彩的歷史頁 /history/THAI_FAST_*。遊戲內 History 彈窗（卡片）、其他彩種的歷史頁（表格）不變。
- 測試結果：
  - 環境：localhost:5174（mode dev），PC（innerWidth 1413）；手機用同站 393px iframe；THAI_FAST_30S
  - PC 列 1258x56、rgb(247,248,249) 底、6px 圓角、列距 8px；表頭 42px、rgb(219,227,231) 底、rgb(129,137,145) 14px；頭獎 24px rgb(0,153,255)；日期時間 12px rgb(91,107,123)，例：「Round 1539／09 Dec 2026 · 12:49:00」
  - 展開：aria-expanded=true；內容「Issue 20261209-1539 Top results are calculated from the 1st prize. Front 3 Top 705 Digit sum 7 + 0 + 5 = 12 Small Even Monkey No Win Last 3 Top 997 …」；標籤 rgb(234,240,246)、無框、12px
  - O29：等到「↑2 new draw results · Show」（36px、rgba(62,204,247,.12)、主色 14px），等待期間第一列維持 Round 1539；按 Show 後第一列 Round 1541，前兩列 `is-new`、1.6 秒後拿掉，原本展開的列維持展開；進度 50／99,459 → 52／99,461
  - O32：Load More 後 100 列、「Showing 100 of 99,461 draws」（前後頁重疊已去重）
  - 篩選：Round 1500 → chip「Round: 1500」，新結果提示隱藏；Reset 回 50 列。期號沒有真的過濾＝已知後端忽略 nth
  - 手機 393：列 345x122 兩行，頭獎 20px、號碼 16px、小標 Front 3／Last 3／2 digits 12px，表頭 display none、列距 6px；Back to top 從 y=6121 捲到 0
  - code review（/code-review medium）找出 3 個重要問題，已修：卸載時有輪詢在進行中會一直輪詢下去；切回前景會多出一條輪詢；Load more 會讓進行中的輪詢作廢又不重排。修正後實測：Load more 之後輪詢照 0／27／58／89 秒繼續，出現「↑3 new draw results」，M 維持 99,519（扣掉還沒插入的）；router 換到首頁後 42 秒內 0 個歷史請求
  - 回歸：遊戲內 History 彈窗 50 張 thai-result-card、0 個 tf-hp__row、沒有提示和進度列；Hanoi 歷史頁仍是表格，沒有 tf-hp 搜尋和進度
  - console：只有原本就有的 BaseButton／inject／captcha-verification 警告
- 截圖：無
- 未修／待確認：
  - 日期篩選下的 Showing N of M 和結尾文字沒有實測（NDatePicker 唯讀，沒用腳本選日期）
  - 結尾文字照設計寫「earliest draw of the day」，但不篩日期時清單是所有天數（實際約要按 2,000 次 Load More 才會出現），要不要改待 Jack 決定
  - 清單為空時看不到新結果提示（review nit，不篩日期時清單不會是空的，沒改）
  - 「切回前景多一條輪詢」只靠程式碼保證，沒有實測背景分頁
  - 泰文 tf-hp-* 待確認翻譯
