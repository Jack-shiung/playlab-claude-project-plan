# IB-543 Statement：充值／提款卡片的帳變時間列跑版

> 預計存檔：`/Users/jack/Desktop/project/plans/IB-lotto/jira-ib-543-statement-card-footer.md`
> IB-528 暫停（pending），plan 內容在上一版，要恢復時再重寫。

## Context
Jira IB-543（Bug，Medium，To Do，指派 Jack，回報人是 QA）。
內容只有一句：「充值跟提款的帳變時間訊息跑版」，附一張截圖用紅框標位置，並說 THAI 站理論上也會有一樣的問題。
沒有 comment。截圖我打不開，但已向 Jack 確認：紅框指的是「充值／提款卡片的灰底時間列沒貼底，和同一列其他卡片對不齊」。

### 原因
`src/views/statement/index.vue`：
- `.statement-wrapper` 是 grid（桌機 3 欄、≤1024px 2 欄），grid item 預設 `align-items: stretch`，同一列的卡片會被拉成一樣高。
- `.statement-card` 是一般 block，裡面只有 header 和 footer（帳變時間那條灰底）依序往下排，footer 沒有貼底。
- 下注、派彩這類卡片有 `lotteryCode`，header 會多出彩種／期數那一塊。IB-533（6d64906）又加了第二行「Draw Time」，header 變得更高。
- 充值、提款沒有 `lotteryCode`，header 只有類型標籤和金額，卡片比較矮。
- 結果是和下注卡片排在同一列時，充值／提款卡片被拉高，灰底時間列停在卡片中間，下方留一塊白，和同一列其他卡片的時間列對不齊。
- 這是共用版面，THAI 站同一個檔案，所以 QA 說「理論上 THAI 也會有」也對得上。手機版（≤768px）是 1 欄，不會被拉高，所以應該只有平板和桌機看得到。

## 改動（只動 `src/views/statement/index.vue` 的 CSS）
1. `.statement-card` 加 `display: flex; flex-direction: column;`
2. `.statement-card__header` 加 `flex: 1;`
   - header 吃掉多出來的高度，footer 自然貼到卡片底部，同一列的時間列會對齊。
   - header 原本就是 `align-items: center`，充值／提款的類型標籤和金額會在多出來的空間裡垂直置中。

不動 template 和 script，也不動 IB-533 加的 Draw Time。

## 驗證
- `./node_modules/.bin/vite build --mode dev.ph.tc --outDir <scratchpad>/ib543` 確認可編譯。
- `pnpm dev:ph:tc` 開 Statement，找一頁同一列同時有下注和充值／提款的卡片：
  - 桌機 3 欄、1024px 以下 2 欄：每張卡片的灰底時間列都貼底，同一列對齊。
  - 768px 以下 1 欄：和修改前一樣。
- 用 THAI 的 mode（例如 `dev.tc`）再看一次。
- 如果 staging 帳號裡沒有充值／提款紀錄，用 DevTools 改一筆 response 的 `lotteryCode` 為空來模擬。

## 備註
- 工作區目前有 `src/views/game/ph/components/bet-summary.vue` 的未 commit 改動（+2/−1），不是這張單的範圍，commit 時不會帶進去。
