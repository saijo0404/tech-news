# From 24 hours to 6 seconds: Support agents with ADK and Cloud SQL

- **來源**: Google Cloud Blog Developers & Practitioners
- **發布日期**: 2026-12-18
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/from-24-hours-to-6-seconds-support-agents-with-adk-and-cloud-sql/

## 核心主題
這篇文章介紹了如何利用事件驅動架構、Agent Development Kit (ADK) 和 Cloud SQL 將知識更新延遲從 24 小時降低到 6 秒以下，以解決傳統 RAG 架構中的知識延遲問題。

## 關鍵重點
- **5 個模組化子任務管道**：將單一的批處理聊天機器人轉變為 5 個模組化子任務，包括事件驅動採集、結構化 Markdown AST 分塊、雲端 SQL AI 整合與向量持久化、ADK 代理調度與確定性工具執行，以及異步遥測與評估。
- **事件驅動架構取代批處理**：取代傳統的批處理爬蟲，採用事件驅動架構，使新運行手冊可在 1 秒內可查詢，大幅降低知識延遲。
- **雲端 SQL 內置向量嵌入**：將向量嵌入生成直接移至 Cloud SQL for PostgreSQL，使用 pgvector 和 google_ml_integration 擴展，消除外部 API 調用延遲。
- **ADK 代理調度與確定性執行**：使用 ADK for Python 實現多輪推理和工具調用，通過 Model Armor 進行提示防護，確保操作命令的確定性執行。
- **企業治理框架 ABCD**：建立生產級代理平台的治理架構，包括觀眾訪問控制、邊界和身份安全、內容治理和結構、以及安全架構。

## 結論
通過採用事件驅動架構、Cloud SQL 內置向量嵌入和 ADK 代理調度，企業可以大幅降低知識延遲，提升支持代理的響應速度和準確性，同時保持企業級安全治理。
---
