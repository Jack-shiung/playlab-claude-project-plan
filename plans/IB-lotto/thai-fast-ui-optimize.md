# 泰國快速彩 UI 優化（O1–O16）實作計劃

## Context

設計稿 artifact（R6EmLBjCEQuuHCSKe19Xxr `#tfopt`）用 UI Designer 的規則檢查了 staging 上的泰國快速彩頁面，提出 16 項調整：
- 設計 token
- WCAG AA 對比、44px 觸控目標、焦點框
- 元件狀態、RWD

設計稿是用 CSS/JS 覆蓋檔做的，原文寫「工程分支好了再轉成 Vue」。這份計劃就是把 16 項轉進 `feature/thai-fast-lottery`。

規則：
- 不改原站配色（主色 #0099FF、8px 圓角、Neutral_04 邊框）。
- 只影響快速泰彩：樣式都掛在 `.thai-fast-game` 底下，共用元件裡的邏輯用 `isThaiFastLottery` 分流。

範圍：
- 只改預設版面（`src/views/game/thai-fast/*`）。
- KU 版面（`thai-fast-ku/`，只有 `?thaiFastDesign=ku` 才會出現）不動。

設計稿原始資料已存在 scratchpad，實作時照抄數值：
- `.../scratchpad/artifact-files/c316877d-4bce-4dfc-b5f2-535f4d1eca3f/review/tfopt/tfopt.json`
- `.../scratchpad/artifact-files/c316877d-4bce-4dfc-b5f2-535f4d1eca3f/tfopt-all.css`
- `.../scratchpad/artifact-files/c316877d-4bce-4dfc-b5f2-535f4d1eca3f/tfopt-all.js`

設計稿的 JS 是用 DOM 操作模擬的，不會照搬，全部改寫成 Vue 的 template 或 state。

## 分批（每批一個 commit，由風險低到高）

### 第 1 批：只改 CSS（`src/views/game/thai-fast/workspace.css` 與各元件的 scoped style）

**O3 說明文字對比與字級**
- `workspace.css` 已經有 `--tf-muted`，把它改成 #5b6b7b，避免同一個顏色寫很多遍。
- 有些 class 的顏色寫死在元件裡（`tf-batch__hint`、`tf-combo__hint`、`tf-combo__count`、`thai-fast-pad__hint`、`bet-option-pad__explanation`／`__hint`），改成用 `--tf-muted`。
- 拿掉 opacity，最小字級 12px。
- `bet-option-pad` 是共用元件，不改它的 scoped style，用 `.thai-fast-game .bet-option-pad__*` 覆蓋。

**O4 停用按鈕**
- 範圍：`combo-pad.vue:178` 的 `.tf-combo__btn:disabled`、`batch-input.vue` 的 `.tf-batch__btn.btn-primary:disabled`、`workspace.css:245` 的 `.thai-fast-pad__add:disabled`。
- 一律改成：不透明、底色 #e8edf2、字色 #5f7183。

**O5 單一選項填滿欄寬**
- `bet-option-pad.vue` 的 grid 加一個 `bet-option-pad__grid--1`（只有 1 個選項時），不用 `:has()`。
- 樣式寫在 `.thai-fast-game` 底下。

**O8 鍵盤焦點**
- 在 `.thai-fast-game` 底下的 button、`[role=button]`、`[role=tab]`、input、textarea 加 `:focus-visible` 外框：2px 主色、offset 2px。

**O9 手機觸控與頁籤提示（≤768px）**
- 照設計稿：按鈕和號碼鍵統一 44px 高。
- 頁籤可以橫向捲動的提示：在 `.tf-section-pills-viewport::after` 加漸層。`workbench.vue` 已經有 `updateScrollHint`，捲到最右邊時漸層要隱藏，跟現有的捲動箭頭用同一個狀態。

**O10 開獎號碼改用設計 token**
- 位置：`workspace.css:140–141`。
- 頭獎改 `--color-primary`，其他號碼改 `--font-color`。
- 開獎滾動中（`.is-rolling`）的號碼用主色、opacity .55。

**O14 開獎號碼字距**
- `tf-result-cell strong`、`--prize` 的 `letter-spacing` 都改成 0，手機版那段也一起改。

**O11 前後期切換**
- 位置：`workspace.css:339–346`。
- 現在是 `::before` 畫的 ‹ ›，改成 SVG 的 ←／→ 線條箭頭，沒有外框。
- 停用時 #C5CCD2，hover 時主色。
- `result-strip.vue` 的兩個按鈕補上 `aria-label`／`title`：Previous / Next round。

**O2 輸入方式收成一張卡片**
- 位置：`entry-modes.vue` 的 scoped style。
- 兩列包進同一張淺底卡片，中間虛線分隔，列名 13px、用 muted 色。
- 選項改成 grid：PC 每格 160px，手機兩欄等寬。

### 第 2 批：快速泰彩專用元件的結構

**O1 上／下注區改用 BaseTabs**
- 位置：`src/views/game/thai-fast/section.vue`。
- `n-popover` + `tf-board-select` 換成 `<BaseTabs :data="BOARDS" class1="flex-1" @changeTab="...">`。
  - BaseTabs 在 `src/components/base/tabs/index.vue`，`bet-content` 的 Type No.／Choose No. 用的就是它。
  - 實作前先看 BaseTabs 的 props，確認能把目前這區設成選中，並給 `role="tab"`、`aria-selected`。
  - 如果 BaseTabs 不支援預設選中，就在 section.vue 用同樣的 `.tabs-wrapper`／`.tabs-pill` 結構自己寫一個，不改共用的 BaseTabs。
- 移除 `boardMenuOpen`、`selectBoard` 的 popover 和對應樣式。切換仍然 emit `change-section`。
- 寬度：PC 360px，手機 100%。

**O13 玩法說明按鈕**
- 位置：同一個 header。
- 原本只有圖示的 `tf-board-section__info` 改成 Rule／History 同款按鈕。
  - class：`game-btn__rule app-scale-effect`。
  - 圖示 `/static/icons/rule.webp`。
  - 文字用 `$t('tf-help-how-win')`。
- 放在同一列最右邊（`margin-left: auto`）。

**O15 號碼計數膠囊**
- 位置：`batch-input.vue:15`。
- 加 `:class="{ 'is-empty': !parsed.valid.length }"`。
- 文字和數字間隔 6px。
- 數字膠囊：高 24px、最小寬 72px、淺藍底主色字。0 筆時灰底灰字。

**O16 下拉選單圓角與內距**
- 範圍是快速泰彩的 NPopover：
  - `workbench.vue:10` 的玩法下拉
  - `header/index.vue` 的開獎頻率下拉，在 `isThaiFast` 分支裡
- 加 `class="tf-menu-popover"`。
- CSS：`.n-popover.tf-menu-popover { --n-border-radius: var(--br-2); --n-padding: 4px; }`。
- 不動全站的 `themeOverrides`。
- 現有的 `.tf-duration-menu`（`workspace.css:327–335`）已經有 `padding: 4px`，要整理成同一套，避免重複。

### 第 3 批：共用元件裡的快速泰彩分支（`src/views/game/closed-number/index.vue`）

**O6 賠率卡漸進揭露**
- 位置：`.game-payout-card__grid`（第 36 行）。
- 加 `isPayoutCollapsed` ref，只有 `isThaiFast && filteredPayoutRateList.length > 6` 時才收合。
- 收合時只顯示前 6 張，可以用 `v-for` 的 slice 或 `.is-collapsed` class。
- grid 下面加按鈕，文字用 i18n：`tf-payout-show-all`（"Show all {0} payout rates"）、`tf-payout-show-fewer`。
- 換玩法時要回到收合狀態：watch `selectedGame.id`。
- 其他彩種的條件不成立，畫面完全不變。

**O7 封號表空狀態**
- 第 338 行現在是：快速泰彩沒資料時回傳一列 `['-','-','-']`。
- 改成回傳空陣列，在 template 用 `v-if` 顯示 `<div class="tf-closed-empty">{{ $t('tf-closed-empty') }}</div>`，文字是 "No closed or half-pay numbers this round"。
- 只在 `isThaiFast` 時這樣做。

### 第 4 批：封盤狀態（O12）

**頁首**
- `header/index.vue:118`、`:149` 已經有 `isAwaitingDraw` 分支，裡面有紅字和鎖頭。
- 只需要確認快速泰彩走這個分支時，鎖頭也是紅色（`.game-title__lock` 用 `--color-danger`）。手機倒數字級 14px，`workspace.css:185` 已經有。

**注區**
- 位置：`workspace.css:266`。
- `.tf-board__sections.is-closed` 改成：容器本身不調淡，裡面的 `.tf-board-section` 灰階、不能點。
- 開獎列不灰階，好讓滾動號碼看得到。

**封盤提示卡**
- 位置：`bet-content/index.vue:10–13`、`workspace.css:267–289`。
- 改成白底、16px 圓角、陰影的卡片。內容依序：
  1. 紅色鎖頭：`<BaseIcon name="lock">` 包在 `tf-board__closed-icon` 裡
  2. 標題：Board Closed
  3. 回合，加上開獎倒數（紅字）
  4. 「下一期開放」提示
- 開獎倒數：`header/index.vue` 已經在算 `drawCountDownTime`，不要在 bet-content 重算一份。
  - 優先：抽成共用的 composable，或從 `@/utils/lottery-display` 現有的函式算出來。
  - 不可行的話：用 `lotteryPeriod` 的開獎時間配一個簡單的倒數 ref。
- 新增 i18n key（en／th）：`tf-board-draw-in`、`tf-board-next-round`。

### i18n

新增的 key 都要 en 和 th 兩份：
- `src/i18n/locales/en.js`
- `src/i18n/locales/th.js`

泰文我先寫草稿，在 commit 說明和回報裡標成「待確認翻譯」。

新增的 key：
- `tf-payout-show-all`
- `tf-payout-show-fewer`
- `tf-closed-empty`
- `tf-board-draw-in`
- `tf-board-next-round`
- O11 的 Previous / Next round 這兩個 aria 字串

## 不改的東西

- 共用的 `BaseTabs`、naive-ui 全站主題、`bet-option-pad` 的 scoped style。共用元件只加快速泰彩才會啟用的 class 或分支。
- KU 版面 `thai-fast-ku/`。
- 不 commit `.gitignore`、`router/index.vue`、`confirm.vue`。

## 驗證

用 `pnpm dev`（localhost:5174）開 Thai Lottery 1.5min，PC 1440 和手機 393 各看一次，對照設計稿的 9 組代表畫面：
- U01、U09、U13、U28、U36、U40、L01、S01、O03

每一項的檢查點：
- **O1**：上注區／下注區切換後，換期還記得選了哪一區。
- **O6**：Top 3 直選預設顯示 6 張、展開／收合正常、換玩法後回到收合。
- **O7**：沒有封號時顯示說明文字。
- **O12**：30 秒彩種等一次封盤，看提示卡、灰階、開獎倒數、開獎後恢復。
- **O8**：用 Tab 走一輪，看得到焦點框；滑鼠點擊不出現焦點框。
- **O9**：手機版按鈕高 44px；頁籤捲到最右邊時漸層消失。
- **O3**：用 DevTools 檢查說明文字的對比 ≥ 4.5:1。

確認沒有影響到其他地方：
- 其他彩種（Thai Lotto、Hanoi）的封號／賠率卡、bet-option-pad、頁首，跟改之前一樣。
- `?thaiFastDesign=ku` 版面正常。
- console 沒有錯誤。

不下注，不按 Confirm。

## 完成後

- 計劃另存成 `/Users/jack/Desktop/project/plans/IB-lotto/thai-fast-ui-optimize.md`（沒有單號，用任務名稱命名）。
- 4 批各自 commit，commit 前先讓 Jack 看過。

## 完成狀態（2026-11-25）

16 項全部完成，分 4 個 commit（都還沒 push）。11/26 PM 調整 O6，多一個 commit：

| commit | 內容 |
|---|---|
| e4aa89c | 第 1 批：O2、O3、O4、O5、O8、O9、O10、O11、O14，另外補了選中按鈕的藍色底邊和陰影 |
| 87cccb0 | 第 2 批：O1、O13、O15、O16 |
| 48b7bd4 | 第 3 批：O6、O7 |
| 44a505e | 第 4 批：O12 |
| 5e2ea89 | 11/26：賠率卡只顯示目前分頁的玩法，O6 收合拿掉 |

跟計劃不同的地方：
- O1：沒用 BaseTabs。它掛上去會選第一個並送出 changeTab，下注區重建時會被切回上注區。改成在 section.vue 用同樣的 class 自己寫。
- O6：11/26 PM 提出賠率卡只顯示目前玩法分頁的賠率（上／下注區各看自己的分頁，手機版跟著最後點的那一區），篩完後張數很少，收合功能拿掉（5e2ea89）。封號表不動。
- O13：按鈕文字沿用 `tf-help-how-win`（How this play wins），不是設計稿的「How to win」。
- O16：naive-ui 把圓角變數寫在 inline style，加上站上全域規則 `.n-popover-shared { padding: 0 !important }`，所以直接設 border-radius，內距由 `.tf-duration-menu` 給。
- O12：開獎倒數沒有抽成 composable，在 bet-content 用 countDownDisplay 配一個 1 秒的計時器。

待確認：
- 泰文翻譯：tf-closed-empty、tf-board-draw-in、tf-board-next-round。
- 手機版上／下注區分頁高 32px，沒有到 44px（設計稿就是這樣）。
- 手機寬度的封盤提示卡還沒實際看過。
