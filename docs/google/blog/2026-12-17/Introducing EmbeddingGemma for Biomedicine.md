# Introducing EmbeddingGemma for Biomedicine

- **來源**: Google Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/

## 核心主題
Google 推出了一個專為醫療 AI 開發的開源嵌入模型，可整合醫療影像、臨床文本和單細胞數據，支援私人、離線搜尋和分類應用。

## 關鍵重點
- 整合多種醫療數據模態（影像、文本、基因表達），支援搜尋、檢索、分類和 RAG 等下游任務
- 輕量級設計，僅需 550MB（文本）或 880MB（文本+影像），可部署於醫院伺服器、工作站或手機
- 支援本地化、私有化部署，符合醫療隱私要求，敏感數據不離開組織環境
- 在 32/33 個主要生物醫學基準測試中表現優於基線模型，包括超越 MedSigLIP 和 scFoundation 等專化模型
- 可與 MedGemma 2 搭配使用，實現可驗證的檢索增強生成（RAG）工作流

## 結論
EmbeddingGemma for Biomedicine 為醫療 AI 開發者提供了強大的本地化工具，可在符合隱私要求的環境中處理敏感醫療數據，同時支援多種臨床應用場景。

---