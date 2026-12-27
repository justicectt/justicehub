# JusticeHub

跨專案公開檔案庫。只有可公開下載與保留歷史版本的檔案適合放在這裡。

[檔案資料夾](https://github.com/justicectt/justicehub/tree/main/docs) · [直接讀取測試 JSON](https://raw.githubusercontent.com/justicectt/justicehub/main/docs/status.json)

## 固定網址

GitHub Pages 使用 main 分支的 /docs。啟用後可開啟 [首頁](https://justicectt.github.io/justicehub/) 搜尋與複製網址，或讀取 [JSON 目錄](https://justicectt.github.io/justicehub/catalog.json)。目錄會隨 Pages 建置自動列出靜態檔案。

| 用途 | 路徑範例 |
|---|---|
| 存放公開檔案 | `docs/status.json` |
| Pages 網址 | `https://justicectt.github.io/justicehub/status.json` |
| 原始檔網址 | `https://raw.githubusercontent.com/justicectt/justicehub/main/docs/status.json` |

不同專案各用一個子目錄。更新同一路徑即可沿用網址，請在資料中附上來源時間，方便讀取端判斷時效。目錄更新時間只表示網站建置時間。

## 發布原則

- 以一般靜態檔為主，例如 JSON、CSV、圖片及 PDF。避免使用以點或底線開頭的路徑，亦不要在資料檔加入 Jekyll 前置設定。
- 不放密碼、金鑰、環境設定或私人來源的存取連結。公開庫沒有讀取其他專案的必要。
- 僅接受可信任的檔案。HTML 和 JavaScript 會在網站來源執行，請勿發布未審查的內容。
