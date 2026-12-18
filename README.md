# 科學開外掛｜學生探究成果展

## 使用前先確認

本包保留班級座號（例如 70326，即 703 班 26 號）；未使用學生姓名作為檔名或首頁識別資訊。班級座號仍可能讓校內外人士辨識學生，若未取得適當的公開同意或校方允許，不要上傳至公開儲存庫或啟用 Pages。公開儲存庫的原始碼本身也可供他人查閱。建議以匿名編號或僅限校內授權的方式分享，若不確定公開權限，先使用本機預覽。

## 本機預覽
1. 解壓縮 ZIP。
2. 打開解壓縮資料夾中的 index.html（建議使用 Chrome、Edge 或 Safari）。
3. 點選任何作品，作品會在新分頁開啟。搜尋欄支援班級座號與作品關鍵字。

## GitHub 網頁版上傳（已確認可公開時）

1. 登入 https://github.com/new ，建立名稱例如 science-projects 的新儲存庫。
2. 若使用 GitHub Free 的 Pages，通常建立 Public 儲存庫；遵守上述個資及公開授權提醒。可勾選 Add README 以初始化 main 分支。
3. 回到儲存庫首頁，選 Add file → Upload files，將解壓縮資料夾內的所有 HTML 檔案一次拖入（不要上傳 ZIP，也不要只上傳外層資料夾）。建議一起上傳 .nojekyll；Mac Finder 可按 Command + Shift + . 顯示隱藏檔。這個純 HTML 網站即使沒有 .nojekyll 也通常可正常發布。
4. 確認 index.html 與其他 13 份 HTML 在儲存庫根目錄；點選 Commit changes。若 GitHub 要求填寫訊息，可填 Publish science projects。
5. 開啟儲存庫 Settings → Pages → Build and deployment，Source 選 Deploy from a branch，Branch 選 main，資料夾選 /(root)，點 Save。
6. 等候網站部署完成，在 Settings → Pages 查看正式網址（可能要數分鐘，GitHub 文件指出可達 10 分鐘）。
7. 網址範例為 https://你的帳號.github.io/science-projects/ 。逐一測試作品能否開啟。
8. 日後新增或更換作品，把 HTML 上傳到同一儲存庫並更新 index.html 連結即可；原本網址不須重新設定。

官方文件：
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/quickstart

## 檔案整理說明
- 原始檔案 14 份；71321 的兩份檔案內容完全相同，僅保留一份。
- 70608 保留 A、B、C 三個不同版本；71524 保留 A 與 3.0 兩個版本。A、B、C 用於區分檔案，並不代表作品時間順序。
- 網站包含 10 位學生的 13 份不同 HTML 與 1 份入口首頁。
- 所有學生作品的 HTML 位元組保持不變，僅重新命名檔案，原有 CSS、JavaScript 與互動功能保留；未重新設計學生作品。
- 靜態檢查未找到需隨包上傳的本機相依檔案；70326、71004 參照 Tailwind CDN 與 Google Fonts；70506 參照 Google Fonts。學校網路若限制外部 CDN，部分作品外觀可能受影響。
- 檢查未發現檔名所列姓名出現在 HTML 原始碼，也未在一般掃描中發現指定的聯絡資訊、API 金鑰或表單資料傳送；不構成全面個資安全審核。公開前仍應逐頁檢視內容。
- 新首頁採低飽和、高對比、文字標示、明確焦點、可用鍵盤與響應式版面等設計；不表示學生原始作品均已通過完整 UDL 或無障礙測試。

目前未公開發布。README.md 是操作說明，不必上傳；若要一併上傳亦可。

## 驗證範圍
已驗證原始 HTML 位元組、完整重複檔辨識、入口連結、靜態相依資源、原始碼中的已知姓名與 JavaScript 語法；入口搜尋邏輯已使用模擬元件測試。因執行環境缺少可用 Chromium 瀏覽器，未完成實際畫面與逐一互動功能的瀏覽器驗證。發布前建議先在本機開啟 index.html，以手機、平板及電腦抽查原始作品。
