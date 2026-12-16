# AmaiBear Studio｜瘋神榜

GitHub Pages 靜態官網。直接開啟 `index.html` 即可預覽，無需建置、JavaScript 或外部字型。正式網址為 [繁中首頁](https://mikematw0316-labbot.github.io/amaibear-studio/) 與 [日文首頁](https://mikematw0316-labbot.github.io/amaibear-studio/ja.html)。保留 `.nojekyll` 與相對路徑，確保網站可以在專案子目錄下使用。

## 改版發想

- **玩家**在第一屏就能看見遊戲名稱、台日標語、直式塔防類型和雙平台上架狀態。用書法字、朱印、山水呼應漢字角色與封神題材。首頁跟隨系統深淺色，右上角可反轉當頁配色。
- **媒體**可連到 `#press`，直接取得對應語言的名稱、介紹、平台、開發者和聯絡資料。發稿前請核對當前上架狀態。
- **商店審核**可直接使用以下支援與政策網址。首頁說明內購與獎勵廣告，原有三語政策檔保留原文。

| 語言 | 客服 | 隱私權政策 |
| --- | --- | --- |
| 繁中 | [客服聯絡](https://mikematw0316-labbot.github.io/amaibear-studio/#support) | [繁中政策](https://mikematw0316-labbot.github.io/amaibear-studio/privacy.html#zh) |
| 日本語 | [お問い合わせ](https://mikematw0316-labbot.github.io/amaibear-studio/ja.html#support) | [日本語版](https://mikematw0316-labbot.github.io/amaibear-studio/privacy.html#ja) |
| English | [Support](https://mikematw0316-labbot.github.io/amaibear-studio/#en) | [Privacy Policy](https://mikematw0316-labbot.github.io/amaibear-studio/privacy.html#en) |

舊的 `/#ja` 連結會顯示日文站入口。日文宣傳請直接使用 `ja.html`。

## 圖片交接

首屏題字及山水僅為網頁裝飾。以下四個 SVG 是尺寸樣板，沒有在公開頁面顯示。準備好正式素材後，將 JPG 放在指定位置。

| 正式檔案 | 建議尺寸（像素） | 用途 | 樣板 |
| --- | --- | --- | --- |
| `assets/hero.jpg` | 1920 × 1080 | 官方橫式主視覺 | [hero](assets/hero.placeholder.svg) |
| `assets/shot1.jpg` | 1080 × 1920 | 實機直式截圖 1 | [shot1](assets/shot1.placeholder.svg) |
| `assets/shot2.jpg` | 1080 × 1920 | 實機直式截圖 2 | [shot2](assets/shot2.placeholder.svg) |
| `assets/shot3.jpg` | 1080 × 1920 | 實機直式截圖 3 | [shot3](assets/shot3.placeholder.svg) |

保留實機比例，若不同請同步調整圖檔的 width 與 height。兩個首頁各有一個 `<template id="game-images">`，瀏覽器不會載入其中的圖。填妥兩種語言的圖片替代文字，移除未備妥的圖片標籤，再移除 template 外層並保留內部的 gallery。若畫面含語言文字，可分別使用不同檔名並更新各頁的 src。

- `assets/share.jpg` 已有 1200 × 630 的題字分享卡。更換時同步更新兩頁的 `og:image:alt`，若改檔名或尺寸也要更新完整網址和寬高。
- `assets/favicon.svg` 為 64 × 64 的熊頭圖示，可替換為正式方形 SVG。標頭與分頁共用此圖。
- `assets/title.webp` 是透明題字，`assets/landscape.webp`、`assets/paper.webp`、`assets/leaves.svg`、`assets/flourish.svg` 是首屏裝飾。`script.svg`、`scroll.svg`、`phone.svg` 為三個特色圖示。

## 上架前後

1. 取得 App Store、Google Play 正式網址後，在兩個首頁的 `.stores` 逐一將對應的 disabled button 換成有 href 的連結。保留平台名，更新 small 中的狀態。若只有一個平台上架，另一個保留預告。
2. 同步核對網頁內文、meta 描述、Open Graph、媒體資料表和 `assets/press-kit-zh-Hant.txt`、`assets/press-kit-ja.txt` 的狀態。確認客服信箱仍為 `amaibearstudio@gmail.com`。
3. 確認官方社群帳號後，在兩頁的 `template#social-links` 內填入連結網址和可讀的名稱，再移除該 template 外層。沒有帳號時保持隱藏。
4. 發布後以實際網址檢查雙語切換、商店連結、文字檔下載、分享卡、客服與政策錨點，並用手機查看兩種配色。直接用 file:// 開啟時，部分瀏覽器會在分頁顯示文字檔。
