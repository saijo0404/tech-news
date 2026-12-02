# From borderless data to borderless context

- **來源**: Google Cloud Blog Data Analytics
- **發布日期**: 2026-12-02
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context/

## 核心主題
這篇文章介紹了如何利用 Google Cloud 的 Knowledge Catalog 功能，為跨雲 AI 代理（如 Gemini Enterprise）提供業務上下文，確保 AI 能正確理解不同團隊定義的關鍵指標。

## 關鍵重點
- **跨雲數據可達性**：Google Cloud 的 borderless Lakehouse 允許從 BigQuery 直接查詢 Snowflake、Databricks 和 AWS Glue 等外部數據庫中的數據。
- **業務定義差異**：不同團隊（如財務和行銷）可能在各自工具中定義相同的指標（如「營收」），但定義可能不同，導致 AI 代理誤解。
- **Knowledge Catalog 整合**：將 Snowflake 的 semantic view 和 Databricks 的 metric view 導入 Knowledge Catalog，建立包含公式、同义词和來源表單的元數據。
- **Context Set 機制**：建立上下文集合（Context Set），將業務規則和指標定義連結到 Lakehouse 表，讓 AI 代理能查詢到正確的業務定義。
- **實際效果對比**：沒有上下文時，AI 代理會自行猜測並可能產生錯誤的營收計算；啟用上下文後，AI 能正確引用財務定義並提供單一正確的營收數字。

## 結論
透過將跨雲數據庫的業務定義導入 Knowledge Catalog 並建立上下文集合，可以確保 AI 代理在跨雲環境中做出符合企業實際業務邏輯的決策，避免因定義不一致導致的錯誤分析。

---