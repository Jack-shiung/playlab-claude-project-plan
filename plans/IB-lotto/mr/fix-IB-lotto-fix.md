# fix/IB-lotto-fix → staging

## aad0a77 IB-575 make the partly-placed popup read as a failure
- 日期：2026-12-02
- 改了什麼：
  - IB-575 部分成立彈窗標題：en「Some bets were placed」→「Some Bets Failed」；th「แทงสำเร็จบางรายการ」→「แทงไม่สำเร็จบางรายการ」（Eric 在單上要求讓玩家第一眼看出有失敗）
  - 彈窗 icon 改紅色：Swal 包裝層（src/plugins/sweetalert.js）新增 `icon: 'warning-red'`，沿用 status-alert.gif 並加 class `swal2-image--red`；main.css 用 `filter: hue-rotate(-41deg) saturate(4)` 轉紅（白色「!」保持白色）。保留「!」不用 error 的「X」，因為不是整張失敗
  - 包裝層對照表改成 `{ url, imageClass }` 物件；呼叫端自己給 imageUrl 時，自訂 key（warning-red）會被拿掉，避免 Swal 報 Unknown icon
  - PH 遊戲頁（views/game/ph/index.vue）與通用確認頁（views/price/confirm.vue）的部分成立彈窗改用 `warning-red`
- 影響範圍：所有經 Swal.fire 的彈窗都走包裝層；原生 icon（success/error/warning/info/question）行為不變，只有部分成立彈窗用到 warning-red
- 測試結果：
  - 環境：未在本 session 起 dev server（sandbox 不能讀 .env）
  - 色值計算：解碼 GIF 像素，status-alert.gif 主色 #ff8a0c、status-reject.gif 主色 #b20624；依 CSS filter 公式，hue-rotate(-41deg) saturate(4) 把 #ff8a0c 轉成 #ff0c23，白色維持 #ffffff（比 error 紅亮，若要同色需加 brightness，白色會變灰）
  - Jack 在 ph/index.vue 加過臨時測試按鈕（icon: warning-red）並自行把 filter 改成現值；畫面結果 Claude 未看到（測試碼 commit 前已移除）
  - 語法：node --check src/plugins/sweetalert.js OK
  - 未實測：實際封盤部分成立的端對端流程（標題／icon 只改呈現，邏輯沿用 654c820）
  - 回歸：未驗證其他彈窗；grep 確認沒有 Swal.mixin / Swal.update 用法會繞過包裝層
  - console：未驗證
  - code review：已 review diff，無發現
- 截圖：無
- 未修／待確認：
  - 低：紅色比 error icon 的 #b20624 亮，是選擇保留白色「!」的取捨；若設計要求同色，需另出紅色 GIF
  - 低：customClass 傳字串（Swal v11 已不支援）走 warning-red 路徑時會被展開錯誤，目前無呼叫端這樣用
