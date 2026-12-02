# Document intelligence in BigQuery with parse, chunk, and search

- **來源**: Google Cloud Blog Data Analytics
- **發布日期**: 2026-12-02
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/document-intelligence-in-bigquery-with-parse-chunk-and-search/

## 核心主題
BigQuery 現在支援原生文件智能功能，可讓企業直接在 SQL 中處理複雜 PDF 和未結構化文件，建立端到端的檢索增強生成 (RAG) 和文件分析管道。

## 關鍵重點
- **AI.CHUNK_DOCUMENT**: 支援基於視覺佈局的智能分塊，可將文件分割為語義連貫的段落，保留上下文並記錄頁碼範圍，預設每塊 1000 token。
- **AI.PARSE_DOCUMENT**: 提供精細佈局提取功能，可將每個標題、段落、列表項目、圖片、頁首頁尾和表格轉換為原生 BigQuery JSON 結構，並包含頁碼和歸一化邊框座標。
- **AI.EMBED 與 AI.SEARCH**: 自動生成向量嵌入並支援自然語言檢索，可將未結構化文件直接與結構化業務數據關聯。
- **自動管理與無閒置費用**: 無需手動管理 Document AI 處理器，BigQuery 自動分配並重用單一佈局解析器，僅收取標準處理費率和 BigQuery 槽位使用費。
- **直接 Cloud Storage 整合**: 可透過查詢直接傳遞 Cloud Storage URI 或通配式模式，使用終端用戶憑證進行身份驗證，無需額外設定外部連接。

## 結論
透過結合佈局感知的文件分塊、自動嵌入生成和語義檢索，企業可將 Google Cloud Storage 中的原始文件轉化為可搜尋、可分析的大數據表，並直接與結構化業務數據關聯，大幅降低企業 RAG 工作流的複雜度與成本。
---
