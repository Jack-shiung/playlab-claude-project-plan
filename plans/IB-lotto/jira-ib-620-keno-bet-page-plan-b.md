# IB-620 PH Keno 下注頁優化（方案 B 白卡色點）

## 依據
- Jira：採用方案 B；前後對照頁列出兩案共同的 7 項改動，設計畫布 PAGE-B-pc / PAGE-B-m 是目標畫面
- 範圍只限 Keno Combinations 下注頁；FanTan 和其他 PH 玩法共用的 bet-summary、chips-bet 不能變

## 改動（依序做，每步可單獨看畫面）
1. 分組標題：`bet-place-keno-combinations.vue` 每排左側加玩法名稱＋副標（PC 標題欄固定 170px；手機放在該排上方），新增 i18n key（en/th/lo/my）
2. 方向一致：BES 改 Small → Exact → Big、Parlay 改 SO/SE/BO/BE；在元件內依 id 排序，不動 `gameModel.js` 的 betOptions（送單、注單名稱查表都靠它）
3. 狀態統一（`keno/option-button.vue`）：上期開出改成只加 Latest 小標（不再整顆淺藍底），已選改成藍框＋右下角金額角標，兩者可同時出現
4. 對齊：改用 grid 讓各排邊界一致、名稱靠左賠率靠右；去掉面板頂部約 56px 空白
5. 五行方案 B（`keno/five-element-button.vue`）：平常白卡＋圖示下的元素色圓點；選取整顆填滿元素色、文字轉白、角標白底元素色字；上期同樣用 Latest 小標；這次沿用現有五行圖示（`assets/images/keno/element-*.webp`），新圖之後再換
5a. 五行動畫，用 A 元素特效：每點一次就重播一次圖示動畫（金閃光、木飄葉、水波紋、火光暈、土落塵），新一期開出時對中的那格外框脈衝 3 次，上期開出但沒選時外框持續呼吸；`prefers-reduced-motion` 時全部關掉。keyframes 照 PAGE-B 畫布，只放在 five-element-button 裡
6. 五行刻度軸：五行下方加 210–1410 分段刻度條，Latest 標記落點（總和由上期開獎號碼算，來源同 `kenoWinningOptionIds`）
7. 手機：Parlay 改 2×2、五行卡底部留角標空間，修掉「Small & Even」截字
8. 下注列收成一條（PC 約 112px）：籌碼、Set all bets to（另外做一個 Keno 專用的 −／＋10 步進元件，數值一樣走現有的 stake 同步，不改 bet-summary 原本的 stake 輸入框）、Bets/Total/Will Win、Clear、Confirm；只在 Keno 套新版面，用 prop 或 slot 分流，FanTan 維持原樣
9. 手機開獎結果列：期號＋展開箭頭獨立一行，20 顆號碼排 2×10 不重疊（先確認是 `header/keno/result-banner.vue`）

## 金額角標
- 現在用 `bet-place-fantan-amount.vue`（可點進去改金額的 input）；改成角標後要保留改金額的功能，做法待確認

## 待確認（開工前問 PM／設計）
- 刻度軸是否在範圍內（對照頁的 7 項沒列，但 PAGE-B 畫了）

## 驗證
- Playwright 實測 PC 1440、手機 390：預設、已選、上期開出、上期＋已選、Clear、送單
- 送單攔 `lotteryPeriod/bet` 確認 payload 跟改版前一樣（只改畫面，不改送單內容）
- FanTan 和其他 PH 玩法的下注列畫面不變
- 定稿後另存 plans/IB-lotto/jira-ib-620-keno-bet-page-plan-b.md
