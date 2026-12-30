# 泰國快速彩 UI 優化 第二階段（O13 調整、O17–O20、O23）

## Context

設計稿 artifact（R6EmLBjCEQuuHCSKe19Xxr，版本 1795753179-b55b）的建議從 16 項變成 23 項。

已經決定的事：
- **O6**：維持 PM 的做法，賠率卡只顯示目前分頁的賠率，沒有收合（5e2ea89）。不照設計稿的「預設 6 張」。
- **O21**（先選再按 Add）、**O22**（動作列統一）：先暫停。所以這一階段**不改加入注單的行為**：號碼表、Position、Sum／2-Sided 選項點一下還是直接進注單，再點一下取消。
- **O13**：設計稿改了，要從按鈕改成 info 圖示＋文字連結。

注意：artifact 目前的首頁換成了模擬站，看不到總覽頁。設計稿數值以 `review/tfopt/tfopt.json`、`README.txt` 為準（scratchpad 有下載）。

## 範圍原則

- 只影響快速泰彩：
  - 共用檔案的邏輯用 `isThaiFastLottery` 分流。
  - 樣式掛在 `.thai-fast-game` 底下；teleport 到 body 的抽屜用 `tf-` 專用 class。
  - 可以放在 `src/views/game/thai-fast/` 的就放那裡。
- 每一項都寫明：其他彩種為什麼不受影響，以及**未來要全站共用時該怎麼做**。
- 不動 KU 版面（`thai-fast-ku/`）。
- 不 commit `.gitignore`、`router/index.vue`、`price/confirm.vue`。`confirm.vue` 有 Jack 未 commit 的 debug 改動，這一階段也不用改它。

## 分批（每批一個 commit，先給 Jack 看過再 commit）

### 第 5 批：O13、O19（小）

**O13 說明入口改成 info 圖示＋文字連結**
- 位置：`src/views/game/thai-fast/section.vue`。
- `game-btn__rule` 按鈕改成無底色的連結樣式：圓形 info 圖示（`/static/icons/info.webp`）＋主色文字，同列靠右，min-height 44px，hover 時加底線。
- 文字：新增 `tf-how-to-win`（en「How to win」、th 草稿）。
  - 不改 `tf-help-how-win` 的值，因為彈窗標題和 `rate-card.vue` 的 aria-label 也在用它。
- 影響範圍：`section.vue` 只有快速泰彩會載入。
- 未來全站共用：把連結抽成 `components/base` 的 `BaseHelpLink`（圖示＋文字＋click），其他彩種的 Rule 入口要不要換是另一個設計決定。

**O19 規則／歷史彈窗**
- 位置：
  - `src/components/lottery/history/index.vue`
  - `src/components/lottery/history/thai-result-card.vue`
  - `src/components/rule/thai-fast-guide.vue`
- 改法：
  - 歷史彈窗：快速泰彩不顯示說明句 `<p>` 和「N results loaded」。判斷用 `isThaiFast`，**不用 `isThaiLotto`**：`lottery-history--thai`／`isThaiLotto` 對正式泰彩（THAI_LOTTO）也成立。
  - 2D Lower 號碼：改成 18px 白底小框、字距 0。`thai-result-card` 也是正式泰彩在用，所以在快速泰彩時加 `thai-result-card--fast` class，樣式寫在這個 class 底下。
  - Rule：拿掉 `thai-fast-guide.vue` 開頭的 `tf-rule-hero` 介紹卡。這個元件只有快速泰彩用。
- 影響範圍：正式泰彩的歷史彈窗和結果卡不變（要實測 THAI_LOTTO）。
- 未來全站共用：
  - 歷史彈窗：條件從 `isThaiFast` 改成 `isThaiLotto`，正式泰彩也會拿掉說明句和筆數。
  - 結果卡：把 `--fast` 的樣式搬到 `thai-result-card__bottom` 本身。
  - `history-round-card-hint`、`history-draw-card-hint` 沒人用時再刪掉。

### 第 6 批：O20 手機投注區精簡（中）

- 位置：
  - `section.vue`
  - `entry-modes.vue`
  - `choose/index.vue`（圖例）
  - 百位列所在的號碼表元件
  - `quick-digits.vue`（或使用它的元件）
  - `workspace.css`
- 改法（都只在 ≤768px）：
  1. How to win 連結和上／下注區切換放在同一列。要拿掉 O9 那段「換到下一行」的手機樣式。
  2. 輸入方式改成三等分的分段鈕。
     - **高度待 Jack 決定**：設計稿是 36px，O9 定的觸控目標是 44px。建議維持 44px。
  3. 圖例只在本期號碼表有變賠或封號號碼時顯示：`choose/index.vue` 的 `tf-number-legend` 加 `v-if`。這一段已經在快速泰彩分支裡。
  4. 百位 000–900 改成單排橫向滑動，切換時 `scrollIntoView({ inline: 'nearest' })`。
  5. Quick pick／Contains digit 預設收合：標題列是 `aria-expanded` 的按鈕。
     - 收合狀態記在 `preferences`（`isThaiFastSectionOpen`），換期才不會被重設。
  6. 區塊間距 16→12px。
- 影響範圍：`entry-modes`、`quick-digits` 只有快速泰彩會用。`choose/index.vue` 的圖例本來就在快速泰彩分支。百位列如果是共用的號碼表元件，橫向滑動的 class 只在 `isThaiFastGame` 時加上。
- 未來全站共用：分段鈕可以做成 `BaseTabs` 的 size 變體（`size="sm"`）。圖例判斷搬到共用的 choose 元件，所有彩種都只在有變賠或封號時顯示。

**調查結果（subagent，11/27）與修正**

- **更正**：`quick-digits.vue` 是 Big／Small／Odd／Even 那一排，不是 Quick pick，⑤ 不動它。
  - ⑤ 要收合的是 `choose/type-2.vue` 的 choose-pre 區（FIX FRONT／BACK、Contains digit）。
  - Quick pick 卡片屬於 O17。
- ① `section.vue` 的手機 media 改法：
  - `.tf-board-section__bar` 改 `nowrap`。
  - `.tf-board-switch` 改 `flex: 1 1 auto; min-width: 0`。
  - `.tf-board-section__help` 改 `flex: none; margin-left: 0; font-size: 13px`。
  - 393px 放得下；360px 以下只留圖示，按鈕加 `aria-label`。
- ② `entry-modes.vue:86-93`：
  - `__options` 改成 `grid-auto-flow: column`，灰底軌道。
  - `__btn` 維持 44px，透明底；`.active` 主色底。要加 `!important`，因為 `game-type-pills`／`btn-effect` 是全域樣式。
  - 泰文按鈕字太長時加 `ellipsis`。
- ③ `choose/index.vue:21`：加 `hasFlaggedNumbers` computed（範圍跟 `getHotNumberClass` 的 activePlayStyleCodes 一致，1D 位置要比對 prefix），模板改 `v-if="isDesktop || hasFlaggedNumbers"`。
- ④ `choose/type-3up.vue:3-14` 是共用元件（Hanoi 3D／4D 也在用）：
  - `n-scrollbar` 有 inline 的 `height: 98px`，CSS 蓋不掉。
  - 改成 `v-if="isThaiFastGame"` 時渲染 `div.tf-hundreds`，其他彩種照舊用 n-scrollbar。
  - 子項 64×44px，點擊時呼叫 `scrollIntoView({ inline: 'nearest' })`。
- ⑤ `type-2.vue:4-14`：
  - `collapsible = isThaiFastGame && !isDesktop`。
  - 標題改成 `aria-expanded` 的按鈕，收合狀態用 `isThaiFastSectionOpen('choose-pre:' + id)`，預設收合。
  - 其他彩種照舊用 `div.choose-pre__section-title`。
  - 注意：O17 之後快速泰彩的 FIX 會換成包號，這段要跟 O17 一起調整。
- ⑥ 間距 12px：`.tf-entry-modes`、`.choose-input__wrapper`、type-2 外層的 `mb-5`、`.tf-hundreds`、圖例。
- 未來全站共用（補充）：
  - 圖例判斷抽成 `utils/hotNumber.js` 的 `hasFlaggedHotNumber`。
  - 百位滑動、choose-pre 收合改用 prop（`scrollableHundreds`／`collapsiblePre`）控制，不再判斷 `isThaiFastGame`。

### 第 7 批：O23 Straight Set 改用站上 Numpad（中，碰共用元件）

- 位置：
  - `src/components/numpad/index.vue`：共用，呼叫端只有 `type/index.vue`（PH 用自己的 numpad，見下方更正）。
  - `src/views/game/type/thai-fast-pad.vue`：straightSet 分支。
- Numpad 新增 prop（共 4 個，見下方更正），**預設值等於現在的行為**：
  - `minLength`：預設 = `maxBetLength`。
  - `autoSubmit`：預設 `true`，填滿就送出。
  - `hideClear`：預設 `false`。
- Straight Set：
  - 傳 `minLength=2`、`autoSubmit=false`、`hideClear`，改成接收 `update` 事件。
  - 格數 = 勾選玩法中最長的位數，第 3、4 格選填（虛線框）。
  - 送出沿用現有的 Add 按鈕：O22 暫停，所以不改按鈕文字和排列。
  - 尺寸：PC 鍵盤限寬 360px、號碼格 56px、按鍵 40px；手機號碼格 48px、按鍵 44px。樣式掛在 `.thai-fast-game`。
- 影響範圍：唯一的呼叫端不傳新 prop，全部走預設值，行為不變（要實測 Hanoi 的 Type No.、PH 的 Lucky 按鈕樣式）。
- 未來全站共用：其他彩種要「先輸入再按加入」時，傳同樣的 prop 就可以，不用再改 Numpad。

**調查結果（subagent，11/27）與修正**

- **更正**：PH 沒有用共用 Numpad。`ph/components/bet-place.vue:353` import 的是 PH 自己的 `./numpad.vue`。
  - 共用的 `components/numpad/index.vue` 只有 `type/index.vue:142` 一個呼叫端（所有非 PH 彩種，加上快速泰彩的打號碼）。
  - 但 Numpad 的 `<style>` 沒有 scoped，PH 的 `bet-summary.vue:29` 也直接用 `.numpad-lucky-btn`，所以新樣式一律寫在 `.thai-fast-game .tf-numpad` 底下。
- **要 4 個 prop，不是 3 個**：實體鍵盤只在 `selectedType === 'type'` 時有作用（`numpad/index.vue:378`），但 Straight Set 在 Choose 模式也會出現。
  - 加 `typeModeOnly`（預設 `true`），條件改成 `!typeModeOnly || selectedType === 'type'`。
  - `type/index.vue` 用 v-show 藏起來的 Numpad 也一直在聽鍵盤，所以加 `:enabled="!gameTypeLevel2?.padType"`。padType 只有快速泰彩有，其他彩種還是 `true`。
- 各 prop 和事件：
  - `minLength`：預設 `null`，實際用 `effMin = minLength ?? maxBetLength`。
  - `autoSubmit=false`：
    - 包住 `moveToNextInput` else 分支（:263-272）的送出和重設。
    - Lucky number 跳過自動送出和 650ms 重設。
    - 刪除鍵在格子全滿時清掉最後一格（`deleteNumber` :279-290 原本找不到游標格會沒反應）。
  - `hideClear`：`visibleNumberList` 濾掉 clear，加 `--no-clear` class，刪除鍵 `grid-row: span 2`。
  - `update` 事件：`watch(numberInputList)` emit 拼好的字串。
  - `defineExpose({ reset })`。
- thai-fast-pad straightSet：
  - `<Numpad class="tf-numpad" :data="{ maxBetLength: setSlotCount }" :min-length="2" :auto-submit="false" hide-clear :type-mode-only="false" @update="setNumber = $event" />`。
  - `setSlotCount` = 勾選玩法中最大的 `setLength`，最少 2。
  - `resetSelection` 時呼叫 `reset()`。
  - 拿掉原本的 `<input>` 和它的樣式。
- 現有呼叫端不受影響：`type/index.vue:142` 沒有傳新 prop，全部走預設值；`update` 沒人聽。要實測 Hanoi 的 Type No.（Lucky、實體鍵盤）和 PH 的 Lucky 按鈕。

### 第 8 批：O17 號碼表整列／整欄包號（大）

- 位置：
  - `src/views/game/choose/type-2.vue`（2D）和 3D 號碼表：共用元件，其他彩種在用。
  - 新增 `src/views/game/thai-fast/bulk-pick.js`：選取集合與三態計算。
  - 新增手機 Quick pick 元件，放在 `thai-fast/` 底下。
- 改法：
  - PC：號碼表變成 11 欄 grid，第一列是 All＋尾數 *0–*9，左側一欄十位 0*–9*。三態只用底色。3D 作用在目前的百位。
  - 手機：號碼表上方加 Quick pick 卡片（預設收合，Tens／Ending 切換＋10 顆 44px 數字鈕、All 文字連結，部分選取時顯示已選數）。
  - 點擊：
    - 全選的那一組 → 整組從注單移除。
    - 其他狀態 → 補上還沒加入的號碼（略過封號，賠一半的照加）。
    - **O21 暫停，所以包號直接寫進注單**，走現在單點號碼的同一條路。
  - 號碼表下方：「Selected N」＋ Clear（清除本玩法的號碼）。
  - 2D 直選的 FIX FRONT／FIX BACK 兩排，快速泰彩改成包號；2D Tod 維持現在的「Contains digit」一排。
- 影響範圍：
  - 包號的 UI 和 FIX 換掉，都包在 `isThaiFastGame` 分支。
  - 其他彩種的號碼表、FIX FRONT／BACK 不變（要實測 Hanoi 2D、3D）。
- 未來全站共用：
  - `bulk-pick.js` 不依賴快速泰彩，可以直接搬到 `src/composables`。
  - 號碼表用 prop `bulk` 控制，不再看 `isThaiFastGame`。
  - **要先和 PM 確認**：其他彩種的 FIX FRONT／BACK 有沒有對應的玩法語意，要不要一起換成包號。
- O21 之後恢復時：包號改成寫進 draft，按 Add 才進注單。點擊處理集中在 `bulk-pick.js` 的一個函式，到時候只要換寫入目標。

**調查結果（subagent，11/27）**

現在的流程：
- 單點加入：`type-2.vue:143 selectNumber` → `toggleThaiFastNumber`（:111）→ `sendThaiFastNumbers`（:106，略過 Tod 重號、`expandGridNumbers` 展開 Reverse）→ `choose/index.vue:292 listenBetNumbers` → `lotteryStore.setBettingList`。
  - `setBettingList` 的細節：同一次加入共用 `_batchId`；封號每號跳一則錯誤（:510）；上限 3000 筆（:559）。
- 3D：`type-3up.vue:84`，路徑相同。
- 反白從注單算：`grid-selection.js` 的 `getGridTicketKeys`／`getGridValueState`。
- 取消：`removeGridNumbers` ＋ `calculateTotalTicket()`。

新檔案（都放在 `thai-fast/`）：
- `bulk-pick.js`：純函式，不 import store。
  - `getBulkSets`、`getBulkState(s)`：三態，`eligible` 不含封號和 Tod 重號。
  - `toggleBulk(set, ctx, target)`：全選 → 整組移除；其他 → 先過濾封號和已選號碼，再一次 `setBettingList`。所以不會每個封號跳一則錯誤，注單也合成一張卡。
- `grid-selection.js` 補：`getGridClosedSet`（判斷規則同 `getHotNumberClass`，只掃一次）、`countGridPlay`、`clearGridPlay`。
- `use-grid-bulk.js`：type-2 和 type-3up 共用。
- 元件：`bulk-table.vue`（PC，11 欄，用 slot 保留原號碼格的 class）、`quick-pick.vue`（手機）、`bulk-digits.vue`（Tod 的 Contains digit）。

共用元件怎麼改：
- `type-2.vue`：
  - 前置列改成 `v-if="isThaiFastGame"` 和 `v-else`，`v-else` 一字不動。
  - `visiblePreList` 快速泰彩回傳 `[]`。
  - PC、直選、沒有搜尋時換成 `BulkTable`。
  - Tod 的 Contains digit d 就是 `rows[d]`，因為正規化後 row d、col d 是同一組注。
- `type-3up.vue`：作用在目前百位 `selectedNumberType.list`（100 格），不用搜尋過濾後的列表。快速泰彩 3D 號碼表只有直選和 Reverse，4D 沒有號碼表。
- 有搜尋字時隱藏包號，回到原本的 n-grid。
- 封盤時外層已經 `inert`，包號鈕也會一起停用。

待決定：
- 包號遇到 Reverse 時要不要像單點一樣展開？
- 略過封號時要不要跳一則「已略過 N 個封號」？要新增 i18n。
- Clear 會清掉這個玩法的全部號碼，包括打號碼和 combo 加的。要不要先跳確認？

### 第 9 批：O18 注單卡精簡（大，碰 store 資料）

- 位置：
  - `src/views/game/type/index.vue`、`src/views/game/choose/index.vue` 的 `addThaiFastBets`（快速泰彩專用函式）：加入時多記 `source`。
  - `src/views/game/ticket/index.vue`：已有 `isThaiFast` 分支。
  - `src/views/price/components/price.vue`：手機 Enter Price 抽屜，已有 `isThaiFast` 分支。
  - 新增 `thai-fast/slip-card.vue`。
- 改法：
  - 加入注單時，每一筆帶上 `source`：`{ rows: [{ label, values }], count }`。只有 Auto sets、Tod、包號、Big·Small 快選才有。
  - 卡片預設顯示：玩法、注數 · 賠率 · 每注金額，有逐注改價時標 Custom price；整組刪除；More details。
  - 展開後：
    - 同一個 source 的注都還在 → 顯示 source 和注數，可以整批刪除。
    - 只剩一部分 → 改用號碼膠囊列出剩下的。超過 8 個收合成 +N。
  - 拿掉位數拆解、Entries 列、編號和每注的「-」。
  - 手機抽屜用同一套卡片，逐注改價表收在「Edit amount for each bet」（`tf-slip-edit-each` 已經有）。
- 送出：`confirm.vue` 組送單資料時是逐欄位取值（`betContent: element2.betNumber` 等），多出來的 `source` 不會送給後端，所以不用改 `confirm.vue`。實作時再確認一次。
- 影響範圍：`source` 只有快速泰彩的加入函式會寫入。注單和抽屜的新卡片都在 `isThaiFast` 分支，其他彩種的注單不變。
**調查結果（subagent，11/27）**

現在的資料：
- `ticketList` 是固定分組 `[{ id: displayGameType, list }]`。
- 每一筆在 `setBettingList`（`lottery.js:488-503`）建立，帶 `_ticketUid`、`_batchId`。重複、封號、超過 3000 筆的會被丟掉，所以實際加入數可能比產生的少。

`source` 怎麼寫入：
- 新增 `thai-fast/slip-source.js` 的 `addWithSource(store, source, addFn)`：
  1. 先記下現有的 uid。
  2. 執行加入。
  3. 找出這次新增的注單，依玩法分組標上 `source = { id, rows: [{ label(i18n key), params?, values }], count }`。
  - 這樣**不用改 `setBettingList`**。
- 各 pad 在 emit 的 entry 上多帶一個選填的 `source: { rows }`：
  - combo-pad：Auto sets、Tod；Tod 多一列型態。
  - thai-fast-pad：จัดชุดเลขตรง、PAIR 數字池、รอดNด่าน。
  - type-2：FIX 和含數字。
  - batch-input：只有用到 generate 時才帶。
  - type-1 的大小單雙不帶：一個數字一注，而且要帶就得一次送一批，會碰到 O21。

送單和保存：
- 送單：`confirm.vue:206-221` 逐欄位取值，`source` 不會送出。`confirm.vue:284-293` 改賠率時直接改原物件，`source` 會留著。
- **會存進 localStorage**：persist 沒有排除 `ticketList`。3000 注的 4D 組合大約多 0.5–0.75MB。
- 換期會保留：`keepTicketListOnPeriodChange` 沿用原本的分組物件。

`slip-card.vue`：
- props：`group`、`currency`、`editable`；emit：`remove(tickets[])`。
- 賠率：只有一種顯示該值，多種顯示最小–最大。
- 金額：只有一種顯示每注金額，多種顯示「Custom price per bet」。
- 依 `source.id` 分組：
  - `list.length === source.count`（整組都在）→ 顯示 source 列，可以整批刪除。
  - 只剩一部分，或沒有 source → 號碼膠囊，超過 8 顆收成 +N。
- 刪除：`removeThaiFastTickets` → 每筆呼叫 `removeBettingNumber`（1 碼號碼表要靠它取消反白）→ 最後呼叫一次 `calculateTotalTicket`。
- 樣式寫成 scoped，抽屜 teleport 到 body，所以不依賴 `.thai-fast-game`。

換進哪裡：
- 桌面：`ticket/index.vue:17-20` 的 `CompactTicketList` 換成 SlipCard。`CompactTicketList` 本身不改，`confirm.vue` 和 KU 版還在用。
- 手機：`price.vue` 只在 `isThaiFast && !isDesktop` 時，在表格前面放卡片，加一個「Edit amount for each bet」切換鈕，原本的表格包 `v-show`。桌面的逐注改價彈窗也是這個檔案，維持表格。
- 更正：`price.vue` 現在沒有「Edit amount for each bet」區塊，只有 i18n key。

風險：
- localStorage 變大（見上）。
- 卡片順序會變成 `TICKET_LIST_IDS` 的順序，不是加入順序。
- 手機表格收起來後，看不到 confirm 回寫的 `isPayoutChanged`。卡片要有警示樣式，或在有變賠時自動展開。
- 整批刪除 3000 注大約 9M 次比較，可以接受，但不要在迴圈裡用 splice。

待決定：
- `source` 要每筆注單各存一份（會存進 localStorage），還是在 store 加一張 `ticketSources` 對照表（要改 state）？
- 卡片順序：照玩法分組固定，還是照加入順序？

- 未來全站共用：
  - `setBettingList` 可以接選填的 `item.source`，取代 uid 比對。
  - `source` 是一般欄位，其他彩種的加入流程（`setBettingList` 等）也可以帶上。
  - `slip-card.vue` 搬到 `components/lottery/`。
  - ticket／price 拿掉 `isThaiFast` 分支，舊的明細表要決定保留還是淘汰。

## 不在這一階段

- O21、O22：暫停。
- O6：維持 PM 版本，不收合。
- 之前留下的待確認：泰文翻譯草稿、手機上／下注區分頁高度。

## 驗證（每一批都做）

- **頁面**：`pnpm dev`，Thai Lottery 1.5min 和 30s，PC 1440 和手機 393 各看一次。
- **其他彩種**：
  - 每批都看 Hanoi Lotto。
  - O19 加看 THAI_LOTTO 的歷史彈窗。
  - O23 加看 PH 的 Numpad。
  - O17 加看 Hanoi 的 2D／3D 號碼表和 FIX。
- console 沒有錯誤。
- 不下注、不按 Confirm。

## 待 Jack 決定

1. O20 ② 輸入方式分段鈕的高度：36px（設計稿）還是 44px（O9）？建議 44px。
2. O17：其他彩種的 FIX FRONT／BACK 這次不動，只有快速泰彩換成包號。可以嗎？

## 決定（2026-11-27 Jack）

- O18：`source` 用 **B 案**。注單只記 `sourceId`，store 另外存一張 `ticketSources` 對照表。只有快速泰彩的加入函式會寫入；清空和刪除注單時要一起清理對照表。
- 其他照建議：
  - O20 分段鈕 44px。
  - O17：只有快速泰彩把 FIX 換成包號；Reverse 展開；略過封號時提示「已略過 N 個封號」；Clear 先確認。
  - O18：卡片照玩法排序（維持現狀）。
  - O19：歷史卡的頭獎改成主色。
- O20 ①（手機上 How to win 跟上下區同一列）提前到第 5 批，跟 O13 一起做。

## 進度

- 第 5 批（O13、O19、O20 ①、歷史卡頭獎主色）：完成、已驗證，未 commit。
- 第 8 批 O17：完成、已驗證，未 commit。
  - 新檔：`thai-fast/bulk-pick.js`、`use-grid-bulk.js`、`bulk-table.vue`、`bulk-button.vue`、`bulk-digits.vue`、`bulk-foot.vue`。
  - 改動：`grid-selection.js`、`choose/type-2.vue`、`choose/type-3up.vue`、`workspace.css`，以及 en／th 新增 `tf-bulk-*`。
  - 手機的 Quick pick、Contains digit 已經預設收合（O20 ⑤ 跟包號相關的部分已經做掉）。
- 第 5 批 → 03f6d96；O17 → 89ccb71（code review 後修正：別的分頁已下過的號碼略過、Quick pick 軸記住、Tod 略過數去重、封號格鍵盤、刪孤兒 i18n）。
- 第 7 批 O23：完成、已驗證，未 commit。
  - Numpad 新增 `minLength`／`autoSubmit`／`hideClear`／`typeModeOnly`、`update` 事件、`reset()`。
  - type/index.vue 藏起來的 Numpad 加 `:enabled="!gameTypeLevel2?.padType"`。
  - thai-fast-pad straightSet 改用 Numpad，刪掉 `tf-set-placeholder`。
- O23 → 1d144ed（code review 後修正：只收數字鍵、封盤 inert 時不收鍵盤、號碼格可被螢幕閱讀器讀出）。
  - 格數照設計稿：勾選玩法中最長的位數（Jack 11/27 決定）。
  - 已知差異：跟舊版、KU 不同，只勾 Last 2 Top 時只有 2 格；改勾玩法讓格數變了，已輸入的數字會清掉。之後要改成固定 4 格，只要改 `setSlotCount`。
- 修正（未 commit）：3D 號碼表切到 Last 4 Top 時，改顯示 Auto sets 並讓它亮起（A 案）。改 `choose/index.vue` 的 `isComboView` 和 `entry-modes.vue` 的 `currentInput`；記住的 chooseView 不變。
- 不動（Jack 11/27）：Straight Set 加的 2D／3D／4D_TOP 號碼，在 Last 2／3／4 Top 號碼表不亮，單點會跳「Already in your slip」。同一分頁用 Type numbers／Auto sets 加的會亮。
- 546f749：3D 號碼表切到 Last 4 Top 改顯示 Auto sets。
- O24 → 26c2d9b。O20 ②③④⑥ → 943ada5（code review 後修：找號碼切百位時捲動、泰文分段鈕 4 個選項退回兩欄並加 ellipsis、圓角 6px、拿掉 scroll-snap）。
- 第 9 批 O18：完成、code review 後已修、已驗證，未 commit（等 Jack 確認）。
  - 新檔：`slip-card.vue`、`slip-source.js`。
  - store 新增 `ticketSources`、`addTicketSource`、`pruneTicketSources`；`initTicketList` 會重設，`calculateTotalTicket` 結尾會清掉沒人用的來源。
  - 來源接在 choose／type 的 addThaiFastBets、listenBetNumbers、addBatchNumbers，以及 combo-pad、thai-fast-pad、use-grid-bulk。
  - 桌面 ticket/index 改用 SlipCard；手機 price.vue 加卡片和 Edit amount for each bet。
- O18 改回 A 案（Jack 11/27）。當初選 B 是怕 localStorage 變大，但注單根本沒存進 localStorage：`main.js` 用 `app.use(createPinia())`，沒掛 `stores/index.ts` 的 persistedstate plugin，各 store 的 `persist` 設定都沒作用。
  - A 案：同一次加入的注共用同一個 `ticket.source` 物件；lottery store 不改（已還原）。
- O18 → 0759b92（A 案；review 後再修 combo-pad 的型態列條件、source id 加時間）。設計稿除 O21／O22（暫停）外全部完成。
- O21／O22：完成、已驗證，未 commit。
  - 待加入存在 preferences（`getThaiFastDraft`），choose/index 用 provide 給號碼表；選項盤有自己的一份。
  - 共用動作列 `draft-actions.vue`；拿掉 `bulk-foot.vue`。
  - code review 後修正：scope 改成分頁＋排序後的玩法、Tod 同一注去重、Type numbers 按鈕維持「Add numbers」、封號不算也不送、Reverse 列、aria、間距。
  - Jack 11/27 決定：盤面不看注單，已在注單的號碼和選項照樣可以選，按 Add 時由 store 擋重複並提示（例如「2D TOP: Already in your slip: 12」），跟原本加入時的行為一樣。沒有淺藍外框。

## 12/01 開獎歷史頁（設計稿 O26–O33）— PENDING（Jack 12/01 先暫停，切分支處理急件）

- 第 1 批（O1、O9、O20 ②、O25）→ `0a123bc`；THAI_LOTTO 歷史頁改回表格 → `48558ff`。兩個都還沒 push。
- **第 2 批（O26、O27、O28、O33）：已實作，未 commit，留在 worktree `temp/newGames` 的 working tree。**
  - 改動：`views/history/index.vue`、`components/lottery/history/index.vue`、`history/thai-result-card.vue`、`en.js`、`th.js`（en／th 各 11 個新 key，泰文標「待確認翻譯」）。
  - 已過：`pnpm build:dev` 編譯、code review（無 high，三條限制都守住）、畫面驗收（PC 1440／手機 393／Info 彈窗／THAI_LOTTO、Hanoi、Award 頁回歸）全部符合設計稿。
  - O27 路由連動（`lotteryID` 改 computed）對所有彩種生效；`loadHistory` 改成「新查詢一律送出、只採用最後一次回應」，也是全彩種，畫面不變。
  - 日期選擇器樣式全走該 picker 的 theme-overrides；`main.css` 的全域 `.n-date-picker { max-width:140px; ... }` 只在本元件內蓋掉。
- **恢復時先修（建議）**：
  - M1（中）`handleSearchRound` 的完整期號（`20271231-5`、`20261332-5`）沒驗日期：可設未來日、溢位日期，標籤／API 和日曆不一致。修法：拆出後驗合法日期＋round-trip＋不大於 `getTodayValue()`，不過就 `tf-round-invalid`。
  - L2 移除 Date 標籤後，期號框仍是完整期號，再 Search 日期會跑回來 → `removeDateFilter` 把 searchRound 改成 `String(appliedRound)`。
  - L3 ≤600px：768 media 的 `.tf-hp .tf-hp__search .lottery-history__field { flex: 1 1 140px }` 壓過 600 的 50%，日期欄獨佔一行 → 600 media 補同 specificity 規則。
  - L5 API 失敗也顯示「No draw results found」→ 加 `loadError` 排除。
  - Nit：刪 `history-draw-results`（已無人用）、`resetSearch`／`clearSearchDate` 合併。
  - 其他 low（可後補）：L4 裝置時區比玩家時區慢時 Today 選到昨天；L6 移除標籤／Reset 後焦點掉到 body；L7 未知 `THAI_FAST_*` id 時分頁無法用鍵盤進入；L8 手機 Info 彈窗（NDrawer）日曆面板需實機確認；N3 `role=status` 動態插入不會被唸；N5 方向鍵連按落在同一分頁。
- **待 Jack 確認的決定**：
  1. 「Draw results」標題在歷史頁和 Info 彈窗都拿掉（設計稿只寫歷史頁）。
  2. 表單的 Clear 拿掉，改由條件標籤旁的 Reset；日曆裡的 Clear 只清日期。
  3. 條件標籤在 Info 彈窗也顯示（欄寬不縮成 200／240，維持撐滿）。
  4. 選日期就直接查詢（原型是按 Search 才查）。
- **待後端**：staging `listLotteryPeriodHistory` 不理會 `nth`（前端有送 `nth:700`，回來仍從最新一期開始），期數查詢沒效果。
- 截圖（暫存，可能被清）：`/var/folders/dp/20g6p0rj1xl83dkmb0yjp6jr0000gn/T/claude-chrome-screenshots-sEhqtu/screenshot-17961044*～17961048*`。
- 第 3 批（O29–O32）還沒開始：O32 總期數、O29 新期數偵測要先確認 API。
