# colanclinic.com — 鈷嵐診所官網

鈷嵐診所（Colan Clinic／ゴラン診療所）官方網站，位於新北市蘆洲區。主治醫師：林瑋德醫師（神經科・疼痛治療・再生醫學）。

## 技術架構

- Astro 6 + Tailwind 4，靜態輸出（`output: "static"`）
- 部署：Cloudflare Pages，連接 GitHub `linwate/colanclinic` 的 `main` 分支。push 到 main 就會自動部署
- Node 版本寫在 `.node-version`，不要刪掉
- 指令：`npm run dev`（本機預覽 http://localhost:4321）、`npm run build`、`npm run preview`、`npm run check:titles`（檢查重複標題）

## 目錄結構

- `src/pages/{zh,en,ja}/`：三語言頁面，同一頁的三個語言版本結構要保持一致
- `src/i18n/{zh,en,ja}.ts`：共用文字（導覽、首頁、頁尾、門診時間、FAQ 等）
- `src/data/treatments.ts`、`src/data/symptoms.ts`：治療與症狀頁的資料
- `src/layouts/Layout.astro`：全站版型，含頁尾。頁尾的 Noto Serif TC 是用 `footerSerifStrings` 在 build 時算出要載入的字，新增頁尾文字時要一併加進這個清單
- `src/styles/global.css`：全站樣式

## 修改規則

- 檔案一律用 **CRLF** 換行、UTF-8。不要讓整個檔案的換行被改掉，否則 diff 會變成整份檔案都被改過
- 改一個語言的內容時，另外兩個語言要同步修改
- 用 Python 取代字串時，先 `assert text.count(old) == 1` 再取代，避免改錯位置或沒改到
- 改完先 `npm run build` 確認沒有錯誤，再 commit／push
- push 前先跟林醫師確認

## 門診時間（單一資料來源）

門診時間寫在 `src/i18n/*.ts` 的 `hours`（首頁區塊、pricing 頁）、`footer`（頁尾）、`book.hours`（預約區塊）。pricing 頁直接讀 `t.hours.slots`，不要把時間寫死在頁面裡。

- 健保門診：週一、三、五 上午 9:00–12:00
- 複雜評估特約門診：週二、四 晚上 18:00–21:00，採預約制
- 週六、週日、國定假日休診
- 電話：(02) 2282-0300
- 地址：新北市蘆洲區永安北路二段 58 巷 6 號

## 費用（pricing 頁）

三語言的 `pricing.astro` 各有一份 `tiers` 陣列，分成 7 層：健保門診、複雜評估特約門診、基礎注射、血液再生與血管治療、細胞再生、複合術式、神經調控。改費用時三個語言要一起改。

- 特約門診：掛號診察費 500・超音波評估 600（每區），超音波評估費用計入當日治療費用
- 費用寫法：區間寫「1,500–6,500」，起價寫「70,000 起」，不要寫成「區間＋起」

## 固定用詞

| 中文 | English | 日本語 |
|---|---|---|
| 鈷嵐診所 | Colan Clinic | ゴラン診療所 |
| 健保門診 | NHI Clinic | 健康保険外来 |
| 複雜評估特約門診 | Specialist Clinic | 複合評価専門外来 |
| 掛號診察費 | Registration & consultation | 診察料 |
| 林瑋德醫師 | Dr. Lin Wei-De | 林瑋德医師 |

## 中文寫作規則

- 繁體中文、台灣用語，不用中國用語（例如：影片不是視頻、品質不是質量、資料不是數據、回診不是復診、復健不是康復）
- 語氣像醫師在門診解釋：溫暖、專業、不說教、不推銷
- 避免 AI 痕跡用語（總而言之、值得注意的是、一站式、全方位、深度解析、革命性、保證有效等）
- 頁面上避免 emoji 和 ⚠️ 這類符號
- 醫療廣告需符合醫療法第 85、86 條：不保證療效、不誇大、不用病患見證招攬

## 帳號與安全

- Cloudflare 帳號目前沒有任何 API token（2026-11-29 已刪除舊的全權限 token）。Pages 自動部署走 GitHub 連結，不需要 token
- 需要 token 時，只給必要權限（例如只勾 Pages Edit）並設定到期日，用完就刪
- 不要把 token、API key 寫進程式碼、commit 或這份檔案

## 待辦

- 英文 pricing 頁的 WhatsApp 按鈕號碼 `886900000000` 是佔位號碼，需要換成正確號碼或拿掉按鈕
