# 泰國快彩（新功能）staging 比對報告：2026-12-03

- 設計稿：artifact R6EmLBjCEQuuHCSKe19Xxr，版本 1796275109-bf28。O1–O34 的規格跟 12/02 那版逐字相同。
- 線上：https://staging.iblotto.com
  - 部署的 bundle 包含 feature/thai-fast-lottery 全部 commit（merge 344a177）和 IB-575（aad0a77）。
  - 本地分支 rebase 後是 e020b39，跟 staging 同一版。
- 範圍：設計稿「泰國快彩（新功能）」的 75 個畫面，每個畫面都看 PC 1440 和手機 393 兩種寬度。
- 方法：
  - 每個畫面量計算後的樣式（同一支量測腳本），並對照設計圖上排的「修改後」。
  - 手機版用同站 393px iframe 量。
  - TF-R01–R06 要真的下注才會出現，所以只比原始碼和部署的 bundle。
- 安全：沒有下注，沒有按 Send Ticket／Confirm。S01–S03 為了看畫面加過注單，之後逐筆刪除，最後是 0 item(s)、Multi-round 1。

## 結論

| 分類 | 畫面數 | 說明 |
|---|---|---|
| 全部符合 | 51 | U01–U07、U09–U12、U14–U17、U19、U20、U22–U27、U36–U41、L01、L03、L04、L06、L07、L09–L11、O01–O05、O08、S02、S03、R01–R06 |
| 有確認的差異 | 13 | 見下方「要修的」 |
| 只差在設計圖跟規格不一致 | 11 | U28–U35、L12–L14：staging 照 O22 規格做 |

「全部符合」也包含只有小差異的畫面（見下方「小差異」），以及看不出 O6 差異的畫面。

## 要修的（已確認）

1. **O12 封盤時頁首沒有切換**（TF-S04，PC 和手機都是）
   - 30 秒彩第 1600 期實測：封盤卡出現了，但頁首還是「Betting closes in:」。沒有 `.game-title--awaiting-draw`，也沒有紅字和鎖頭。
   - 程式碼裡有這個分支（`views/game/header/index.vue:118`、`:149`），但封盤那幾秒 `isAwaitingDraw` 沒有變成 true。
   - 另外，快速泰彩分支的文字是 `tf-board-closed`（Board Closed），設計稿是「Awaiting Draw」。
2. **O12 封盤卡的文案**（TF-S04）
   - staging：「Round N · Draws in 00:00:0x」和「The next round opens right after the draw」（`en.js:739–740`）。
   - 設計稿：「Round N · Awaiting Draw 00:00:0x」和「Betting reopens for Round N+1」。
   - 卡片樣式（白底、16px 圓角、陰影、紅色鎖頭）和投注區灰階都符合。
3. **O20 手機號碼表的 Quick pick／Contains digit 收合後太高**
   - 畫面：U08、U13、U18、U21、L02、L05、L08。
   - staging 收合時是 371x70：padding 12px、margin-bottom 16px。
   - 設計約 46px：padding 0 12px、margin-bottom 12px，收合時標題列下方不留間距。
   - 位置：`views/game/thai-fast/workspace.css:407`。
4. **O10／O14 Rule 彈窗的範例開獎**（TF-O06）
   - staging：頭獎 #b13d50（酒紅），其他號碼 #244e74，letter-spacing .04em（`components/rule/reading.css:18–19`）。
   - 設計稿：頭獎主色、其他號碼用 `--font-color`，字距 0。
5. **O10 History 彈窗的非頭獎號碼顏色**（TF-O07）
   - staging 是 rgb(33,58,80)，設計稿是 `--font-color` #3D3D3D。
   - 頭獎主色和字距 0 已經正確。
6. **手機 Enter Price 按鈕少了數量徽章**（TF-S01）
   - 設計稿在按鈕上有「3」的徽章，staging 沒有。
   - 這項是 agent 回報的，我沒有再實測。

## 還沒做（已知，第 3 批）

- **TF-H01／H02**：
  - O29 新結果提示、O30 依日期分組、O31 一期一列、O32「Showing N of M」都還沒做。
  - 歷史頁目前還是卡片加 Load More。
- **O34 跟著 O31 的字級**：
  - 頭獎 PC 是 30px（要 24px），手機是 26px（要 20px）。
  - 手機號碼是 18px（要 16px）。
  - 要等 O31 改成一期一列時一起改。

## 設計圖跟規格不一致（staging 照規格，建議請設計師確認）

- **Run Top（U28–U35）、Run Bottom（L12）、2D 2-Sided（L13–L14）的 PC 動作列**：
  - 設計圖的「修改後」是數量置中自成一列，Clear／Add 在下一列靠左。
  - 但同一份設計稿的 O22 規格和 README 都寫「同一列：左邊數量、右邊 Clear＋Add」。staging 是照規格做的。
  - 手機版一致。

## 已知決定／後端

- **O6**：照 PM 的做法，只顯示目前玩法的卡片、不收合。
  - 只有 Run Top（8 張）看得出差異，其他玩法都 ≤6 張。
  - O6 項目已經在設計稿留言請設計師確認。
- **O28**：Round No. 搜尋沒有效果，因為後端忽略 `nth`。前端的條件標籤和 Reset 都正常。

## 小差異（不一定要改）

- **2-Sided（U36–U39）**：選項下方多一行「Several options on one position become separate bets.」，設計圖沒有。
- **Straight Set**：按鈕文字是「Lucky Number」，設計稿是「Lucky number」，只差大小寫。
- **TF-O01 手機彩種抽屜**：順序是 30s／1.5min／1min，設計是 1min／30s／1.5min。PC 一致。
- **O18 注單卡的價錢**：
  - staging：未設價時顯示「×8,800 · 1 ฿」。
  - 設計：「×8800 · 10.00 ฿ each」。
  - 因為不能輸入價錢，設價後的樣子沒有驗證。

## 沒能驗證

- **O26 歷史彈窗查無結果的說明**：沒觸發到。期號搜尋不會過濾，日期又沒輸入成功。
- **O8 焦點框**：只在 U01 實際按 Tab 測過；其他畫面只確認 CSS 規則存在。
- **TF-R01–R06**：要真的下注才看得到。staging 原始碼和部署的 bundle 都已經確認：
  - 標題、圖示、按鈕跟設計稿相同：成功／多期、Some Bets Failed（warning-red）、This Period is Closed。
  - 號碼已封、超過上限這兩種訊息，文字也一致。
- **L12 Run Bottom「進頁預設選取」**：重新進頁時是 0 entries，沒有重現，應該是測試過程留下的狀態。

## 原始紀錄

完整數值在 session scratchpad 的 `tfcheck/results/`，共四個檔：
- b1-upper-4d3d2d.md
- b2-upper-options.md
- b3-lower.md
- b4-menus-slip-history.md

scratchpad 重開機會被清掉，要留存請另外複製。

## 修正進度（12/03，feature/thai-fast-lottery，尚未 push）

| 項目 | commit | 狀態 |
|---|---|---|
| 1. O12 頁首封盤沒切 Awaiting Draw | bd4b94b | 已修，localhost 實測 |
| 2. O12 封盤卡文案 | bd4b94b | 已修，localhost 實測（泰文 `tf-board-reopens` 待確認翻譯） |
| 3. O20 手機收合卡 70px → 46px | 085e3b7 | 已修，localhost 實測 |
| 4. O10／O14 Rule 範例開獎色、字距 | 0de9a4f | 已修，localhost 實測 |
| 5. O10 History 非頭獎號碼色 | 0de9a4f | 已修，localhost 實測 |
| 6. 手機 Enter Price 注數徽章（Jack 決定全站做） | 385714f | 已修，localhost 實測 |

staging 部署後要重新比對，通過才在設計稿按確認：S01、S04、O06、O07、U08、U13、U18、U21、L02、L05、L08。

## staging 部署後重新比對（12/03）

- 部署確認：bundle 已包含 `tf-board-reopens`、`game-mobile-footer__enter-count`、`.tf-bulk__body{padding-bottom:12px}`。
- O06／O07（PC）：Rule 範例開獎頭獎 rgb(0,153,255)，其他 rgb(61,61,61)，字距 normal；範例步驟號碼 rgb(61,61,61)；History 頭獎主色，Front／Last／2D 都是 rgb(61,61,61)。
- O20（手機 393）：U08、U13、L02、L05 的 Quick pick，U18、U21、L08 的 Contains digit，收合都是 371x46，padding 0 12px，mb 12px。
- S01（手機）：加 3 注後按鈕顯示「Enter Price」＋徽章 3，20x20、白底、主色字、12px。只加進 iframe 裡的注單，沒有送出。
- S04 PC 1440（30S 第 1837 期）：頁首「Awaiting Draw 00:00:01」，文字、倒數、鎖頭都是 rgb(255,4,79)；封盤卡「Round 1837 · Awaiting Draw 00:00:01／Betting reopens for Round 1838」，白底、圓角 16px；投注區 grayscale。
- S04 手機 393（第 1838 期）：「Awaiting Draw 00:00:01」14px 紅字，跟 Rule 同一行（y 58／54），頁首高度 40→40。
- 11 個畫面都通過，已在設計稿寫入確認。設計稿共 59 筆確認：U01＋47＋11。
