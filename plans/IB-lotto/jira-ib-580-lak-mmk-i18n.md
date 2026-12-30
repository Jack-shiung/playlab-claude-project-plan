# IB-580：新增寮文 (lo) / 緬甸文 (my) 語系，盤點 rules 圖片

## 背景

IB-580 要為新增的幣別補上對應語系。這次先做 LAK → 寮文 `lo`、MMK → 緬甸文 `my`（lang header 的值照 Jira 表）。後端錯誤訊息多語系 IB-589 已經 Done。

目前只有 `en` / `th` 兩個語系。已確認的決定：
- 翻譯還沒來 → **先搭架構，內容 fallback 英文**，PM 給翻譯後再補
- 主介面共用；**PH 站只多 rules 檔**（rules/ph/lo.js、my.js），全部一起加
- rules 圖片盤點結果 → **另外出一份 Claude Doc 給設計**

順手會修到的既有問題：embedded 登入時如果網址帶了不支援的 `?lang=`，`setLang` 會找不到 `selectedLang`，Header 讀 `selectedLang.locale` 就會報錯，而且 `loadLocale` 會 import 不存在的檔案。

## 步驟

### 0. 計畫另存
開始實作時先把這份計畫複製到 `plans/IB-lotto/jira-ib-580-lak-mmk-i18n.md`。

### 1. 語系檔（內容先空，靠 fallback）
- 新增 `src/i18n/locales/lo.js`、`my.js`：結構跟 `en.js` 一樣（import `./rules/<lang>` + `./rules/ph/<lang>`，依 `isPHMode` 合併），翻譯 key 先不放
- 新增 `src/i18n/locales/rules/lo.js`、`my.js`、`rules/ph/lo.js`、`ph/my.js`：先 `export default {}`
- `src/i18n/lang.ts`：`Lang` enum 加上 `lo`、`my`

### 2. 讓 fallback 真的有用 — `src/i18n/loadLocale.js`
`i18n/index.js` 的 `fallbackLocale` 已經設成 `en`，但 `loadLocale` 只會載入目前選的語系，使用者一開始就選 lo 的話 en 根本沒載。改成：lang ≠ `DEFAULT_LANG` 時先 `await` 載入 `DEFAULT_LANG`，再載入目標語系。另外對缺 key 的情況把 `missingWarn` / `fallbackWarn` 關掉（或只在 dev 開），不然 console 會被洗版。

### 3. 語系選單與驗證 — `src/stores/modules/app.js`
- `langList` 加 `{ name: 'ລາວ', locale: 'lo' }`、`{ name: 'မြန်မာ', locale: 'my' }`（Header 和 sideMenu 都是 render `langList`，不用改）
- `setLang`：locale 不在 `langList` 裡就改用 `DEFAULT_LANG`（修掉上面說的 `?lang=` 報錯；`App.vue` 讀 localStorage 那條路徑也會一併受保護）
- HTTP `lang` header 本來就送 `appStore.lang`（`src/utils/https.js:35`），值會是 `lo` / `my`，跟 Jira 一致，不用改

### 4. 國旗 icon
新增 `src/assets/icons/lang-lo.svg`、`lang-my.svg`（30×30，形狀跟 `lang-th.svg` 一樣；Header 用 `lang-${locale}` 自動抓）。先自己畫 SVG 國旗頂著，設計有正式圖再換。

### 5. 數字 / 日期格式（緬甸文的坑）
實測 `toLocaleString('my')` 會輸出緬甸數字 `၁,၂၃၄.၅`；`'lo'` 則是 `1.234,5`（千分位和小數點跟英文相反）。號碼和金額不能這樣顯示。
- 新增一個小 helper（例如 `src/utils/numberLocale.js`）：`en→en-US`、`th→th-TH`，`lo`/`my` 一律用 `en-US`（阿拉伯數字、英文千分位）
- 改用 helper 的地方：`src/views/game/thai-fast/slip-card.vue:73`、`thai-fast-ku/compact-history.vue:49`、`compact-ticket-list.vue:45-46`、`thai-fast-ku/index.vue:96`
- `src/utils/lotteryTips.js` 的 `localeMap` 加 `lo: 'lo-LA'`、`my: 'my-MM-u-nu-latn'`（星期用當地文字，數字保持拉丁數字）。`formatMonthDay`、`joinList` 遇到 lo/my 照英文規則走（序數後綴、" and "），等翻譯進來再補
- naive-ui 沒有 lo/my 的語系包，`history/index.vue`、`result/index.vue` 現有的 `th ? thTH : enUS` 會自然退回 enUS，不用改。`thai-fast-ku` 的 `word(thai, english)` 也一樣退回英文

### 6. 字型
`src/assets/base.css` 的 body 寫死 `font-family: 'Inter'`，沒有 fallback。`index.html` 的 Google Fonts 加上 `Noto Sans Lao`、`Noto Sans Myanmar`（Google Fonts 會用 unicode-range 拆檔，非寮/緬文頁面不會下載），body 改成 `'Inter', 'Noto Sans Lao', 'Noto Sans Myanmar', sans-serif`。緬甸文字形比較高，固定高度的按鈕/tab 要目視確認有沒有被切掉。

### 7. rules 圖片盤點 → Claude Doc 給設計
已確認的現況：
- rules 裡有 30 個彩種有圖，共 29 組不重複（`LAOS_LOTTO` 和 `LAOS_LOTTO_SET` 共用一組），各有 pc + mobile，總共 58 個檔
  - 本地 webp（`public/static/images/rules/{desktop,mobile}/`）：BAAC(pc)、Hanoi ×6、Laos、DAMACAI、MAGNUM、SG_POOLS、TOTO
  - S3 png（`a-pilot-stg.s3.../rule/`）：BAAC(mobile)、GSB、THAI、15 個股票彩
  - Thai Fast、FASTLOTTO、PH rules 都沒有圖
- 每張圖都是「左/上：官方開獎截圖（原文，**不用改**）→ 右/下：我們的結果卡」。結果卡上的文字都是英文：彩種名、`Wednesday 07/02/24`、`4D TOP / 3D TOP / 2D TOP / 2D BOTTOM`
- `th` 目前也直接用英文圖，可是泰文 UI 的結果卡顯示的是 `2 ตัวล่าง` 這類泰文，所以**泰文也要出一版**

Doc 內容：彩種 × rule key × pc/mobile 檔名對照表、每張要換的文字（附 en/th 的 UI 字串對照；lo/my 等翻譯）、需要的語系（th / lo / my）、建議命名 `/static/images/rules/{desktop,mobile}/<name>_<lang>.webp`（S3 的 png 也順便改成本地 webp）。圖片到位後，各語系的 rules 檔把 `<img src>` 換掉就好；在那之前 lo/my 靠 fallback 用英文圖。
- S3 的圖這次用 curl 抓被擋，還沒逐張看過。出 doc 前會用瀏覽器開來確認是不是同一種結構

## 驗證
- `pnpm dev` 跟 `pnpm dev:ph:tc` 都跑：語系選單出現 ລາວ / မြန်မာ 和國旗；切過去頁面全部顯示英文、沒有 key 名外露、console 沒有 missing 洗版；重新整理後語系有保留
- 一開始就是 lo（localStorage `lang=lo` 再重新整理）：頁面還是顯示英文 fallback，不會出現 key 名
- 網址帶 `?tc=...&lang=xx` 這種不支援的值：退回 en，Header 不會報錯
- Network：API request header `lang: lo` / `lang: my`
- 切到 my 進 Thai Fast：投注單、歷史的金額和號碼都是阿拉伯數字；lotteryTips 的開獎時間提示沒有緬甸數字
- rules 頁 lo/my：一般彩和 PH 站都顯示英文規則和英文圖
- 目視檢查緬甸文的選單名稱、按鈕有沒有被切掉
- `pnpm build:dev`、`pnpm build:dev:ph` 能過

---

## 實作結果（2026-12-04，commit `1dc5e2d`，未 push）

### 跟原計畫不一樣的地方
- **翻譯不再 fallback 英文**：Jack 改要直接翻。UI、一般彩 rules、PH rules 全部出 lo / my，6 個翻譯 agent 平行翻，後兩個 UI 檔中途改用 sonnet + low effort。共用詞彙表：`plans/IB-lotto/ib580-glossary-lo-my.md`（含「第二輪定案」）。
- **lotteryTips 不能直接用 `lo-LA` / `my-MM`**：Chrome 桌機沒有 lo / my 的 ICU 資料，Intl 會默默退回瀏覽器語言（zh-TW 變「星期一」）。改成自建星期 / 月份表 `src/utils/localeNames.js`，format.js（date-fns）與 lotteryTips 共用；Intl 不支援時退回 en-US，支援結果有快取。
- **loadLocale 改為並行**：en 與目標語系同時載（`Promise.allSettled`），en 失敗不擋目標語系。
- **i18n 的 missingWarn / fallbackWarn 最後沒關**：翻譯齊了，關掉只會蓋掉真的缺 key。
- **另外修的**：`partialPlaced.js` 金額改用網站語系；`ticket/card.vue` 緬甸文時間格式不加點。

### Review 與實測結論
- 翻譯語意 review 44 項 → 已修意思錯誤（緬甸文螃蟹、reward、price、Board Closed、Any One 等）與跨檔不一致約 90 處；手機實測再修 Tod 按鈕截斷、max-win 標籤、緬甸文 Thai Fast tab 斷字、緬甸文分類 tab（MY/TW/PH/SG → 地名＋ထီ）。
- Code review：無 breaking。
- 實測環境：本機 sandbox 讀不到 `.env.*`，自己開的 dev server 沒有彩種資料；要看實際畫面需要 Jack 開（泰國站 5174、PH 站 5555）。
- 泰文字型沒有被新的 font-family 影響（截圖比對相同）。
- **Thai Fast KU 版的真相**：
  - KU 下注頁：`?thaiFastDesign=ku` 才出現，參數現在仍有效（實測過），首頁連結不帶，一般玩家看不到。
  - KU 精簡注單（下注確認彈窗、注單詳情歷史）：**預設開啟**，`?thaiFastDesign=staging` 才退回舊版（`price/confirm.vue:84`、`ticket/detail/index.vue:140`）。

## 沒做／待確認

| 嚴重度 | 項目 | 下一步 |
|---|---|---|
| 中 | KU 精簡注單 28 處 `word(thai, english)`（`compact-ticket-list.vue` / `compact-history.vue` / `compact-selection.vue`），lo / my 會顯示英文；所有 Thai Fast 玩家都會看到 | 先在泰國站用 my 開一張注單詳情確認，再搬進 i18n |
| 低 | KU 下注頁 45 處 `word()`（`thai-fast-ku/index.vue`、`entry-panel.vue`） | 問 Eric / PM 這個版型要不要保留；不要的話連同開關一起拿掉 |
| 低 | 規則頁標題 `$t(code) $t('lotto')` 各語系都重複「彩」（`views/rule/index.vue:16,31`） | 改 code；`lotto` 也被 `game/index.vue:136` 當 aria-label，不能直接清空 |
| 低 | `?lang=` 大小寫未正規化，login body 送原值（`App.vue:56-59`） | 問平台實際送的 lang 值 |
| 低 | 401 重新登入用 urlParams 的 lang 重設語系（原本就有） | 決定要不要保留使用者自己切的語系 |
| 低 | 歷史頁、結果頁 naive-ui 日期選擇器 lo / my 仍英文 | 可比照 th 用 localeNames 自訂 |
| 低 | `persist: true` 會存整個 app state 含 `langList`（目前 persist 沒作用） | 之後開 persistedstate 時注意 |
| 待確認 | `FASTLOTTO_RULE` 的 `{betSchedule}` / `{drawSchedule}` 是否對調（en 原本就這樣） | 看一筆 FASTLOTTO 彩種的後端資料或問後端 |
| 待母語者 | 緬甸 2D 慣用語（19 號 `အပါ`、fix front/back `ထိပ်` / `ပိတ်`、Reverse `R`）、合數 `ပေါင်းကိန်း`、Round `ပွဲစဉ်`、Result 三種寫法 | 找緬甸文母語者 |
| 待決定 | th.js `reward` 譯成「開獎結果」（原本就錯） | Jack 決定要不要順便修 |
| 待決定 | 英文分類 tab MY / TW / PH / SG 要不要改全名 | Jack / PM |
| 完成（12/10，commit `f5aa203`、`09bd771`，未 push） | rules 圖片：29 組 × pc / mobile × en / th / lo / my 共 232 張 webp，放在 `/static/images/rules/{desktop,mobile}/<彩種代碼>/<語系>.webp`（LAOS_LOTTO_SET 共用 `LAOS_LOTTO/`）；四個 rules 檔各 58 個本地路徑，不再讀 a-pilot-stg S3；S3 英文圖轉 webp 已逐像素比對；暫存的 en.png 已由 Jack 刪除 | — |
| 完成（12/10，commit `f5aa203`） | 國旗 icon 換成設計交付的 `lang-lo.svg` / `lang-my.svg`（圖形跟暫用版相同；檔內的 C2PA metadata 和共用的 `id="c"` 在打包時會被 svgo 拿掉、改成每個 icon 各自的 id，已用 build 產物確認） | — |
| 待實測 | 「每注最高派彩」標籤縮短後未重看；PH 站 Thai Fast 以外的遊戲頁、注單頁未看 | 下次開 5174 / 5555 時補看 |
| 低（既有） | 主語系檔 `src/i18n/locales/th.js` 有兩段以泰文名「หุ้นอียิปต์」為 key 的舊規則內容，仍引用 S3 egypt 圖；規則頁實際讀的是 `rules/th.js` 的 `EGYPT_STOCK_RULE` | 確認沒人用後刪掉 |
| 低 | 給設計的盤點 Claude Doc「交付規格」還是舊命名 `<name>_<lang>.webp`，內容也停在交圖前 | 圖已全部交齊；文件要嘛標成已完成，要嘛改成新資料夾結構 |
| 備註 | `.gitignore`、`src/components/base/router/index.vue` 是 IB-580 之前就有的改動，沒有 commit | — |
