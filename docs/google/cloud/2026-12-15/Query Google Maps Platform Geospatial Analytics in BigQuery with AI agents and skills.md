# Build geospatial AI agents with ADK skills on Google Cloud

- **來源**: Google Cloud Blog Data Analytics
- **發布日期**: 2026-12-16
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/build-geospatial-ai-agents-with-adk-skills-on-google-cloud/

## 核心主題
這篇文章介紹了如何利用 Google Maps Platform 的地理空間分析數據集與 ADK（Agent Development Kit）技能，在 Gemini 平台上構建專用的地理空間 AI 代理，實現從自然語言問題到複雜空間查詢的自動化處理。

## 關鍵重點
- **三大地理空間數據集整合**：Places Insights、Roads Management Insights 和 Street View Insights 三大數據集被整合至 BigQuery，每個都需要超越單一 SQL 查詢的複雜工作流處理。
- **ADK 技能架構**：採用獨立 SKILL.md 檔案結構，每個數據集擁有專屬代理，結合開源技能與自訂工作流技能，避免單一系統提示中的規則堆積。
- **領域隔離的 RAG**：為每個數據集建立專屬的檢索增強生成（RAG）管道，使用 Agent Search 索引官方文檔與範例，避免跨產品詞彙衝突。
- **多模態 SQL 鏈接**：針對 Street View Insights，BigQuery 儲存影像元數據而 Cloud Storage 儲存影像本身，需要結合 Gemini 視覺模型完成完整分析。
- **空間數據可視化工具**：為每個代理搭配自訂空間可視化工具，如 H3 六邊形密度層、道路走廊顏色標記、街景影像圖釘等，提升結果可讀性。

## 結論
Google Maps Platform 透過 ADK 技能架構與領域隔離的 RAG 系統，為開發者提供了構建專業地理空間 AI 代理的完整模式。這些開源技能包與範例可幫助開發者快速部署專用的地理空間應用，將自然語言問題轉化為複雜的空間分析工作流。

---