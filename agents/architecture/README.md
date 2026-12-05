# MR Financial 專案架構

新增一期台灣或國際市場文章時，先看[首頁如何辨識期別](../../src/pages/index.astro)。首頁依文章 ID 配對日期與市場，分類則由 [content schema](../../src/content.config.ts) 和 [taxonomy](../../src/config/taxonomy.ts) 驗證。

1. [文章目錄](../../src/content/blog/) 裡的非草稿會進入首頁清單。首頁以 `finance-YYYY-MM-DD-taiwan` 或 `finance-YYYY-MM-DD-global` 辨認市場期別，並使用 Asia/Taipei 整理日曆。測試時可找同日兩篇與只有單一市場的日期比對。
2. [文章頁](../../src/pages/posts/[id].astro) 依文章 ID 產生靜態路由，交由共用 layout 呈現，再載入 [ArticleComments](../../src/components/ArticleComments.astro)。遷入文章需保留既有識別，留言設定見 [comments.ts](../../src/config/comments.ts)，跨站前後的網址對應見[遷移紀錄](../../docs/MIGRATION.md)。
3. 本機使用 `npm ci` 安裝相依套件。執行 `npm run check:taxonomy`、`npm run build` 和 `npm run check:seo`。build 包含 Pagefind 與站內連結檢查。[Pages workflow](../../.github/workflows/deploy.yml) 從設定的來源更新公開瀏覽量並部署靜態頁。
