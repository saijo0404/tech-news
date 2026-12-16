# Semantic caching with Memorystore for Valkey on Google Cloud

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-16
- **原文連結**: https://cloud.google.com/blog/products/databases/semantic-caching-with-memorystore-for-valkey-on-google-cloud/

## 核心主題
這篇文章介紹了如何利用 Google Cloud 的 Memorystore for Valkey 實現語意快取（semantic caching），以優化 AI 應用中的 token 使用量並提升回應速度。

## 關鍵重點
- **傳統快取的局限**：自然語言查詢無法透過傳統快取的精確文字匹配來處理，例如「如何重置密碼」與「我忘記了密碼，該怎麼辦」看似不同但意圖相同。
- **語意快取的運作方式**：透過嵌入模型將查詢轉換為向量嵌入，計算向量間的餘弦距離來判斷意圖是否相似，若距離低於閾值則使用快取結果。
- **性能與成本效益**：測試顯示語意快取可將回應速度提升高達 34 倍，快取命中率達 86%，並避免超過 450,000 個 LLM token 的消耗。
- **架構實現**：使用 Gemini 嵌入模型生成向量，Memorystore for Valkey 儲存向量並進行快速相似度搜尋，透過 LangChain 組建快取工作流。

## 結論
透過語意快取技術，企業可以在不增加昂貴後端資源的情況下，大幅提升 AI 應用的回應速度並降低 token 成本，特別適合處理高頻次、多變化的自然語言查詢場景。
---
