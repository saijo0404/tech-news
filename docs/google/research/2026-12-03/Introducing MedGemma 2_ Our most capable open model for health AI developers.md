# Introducing MedGemma 2: Our most capable open model for health AI developers

- **來源**: Google Research Blog
- **發布日期**: 2026-12-03
- **原文連結**: https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/

## 核心主題
Google 推出 MedGemma 2，是基於 Gemma 4 的醫療 AI 開源模型，具備原生醫療工具調用與接地能力，提供兩種規格（26B MoE 和 E4B）分別適用於伺服器與邊緣裝置。

## 關鍵重點
- **雙規格設計**：提供 26B MoE（用於伺服器）和 E4B（用於邊緣裝置）兩種模型大小，滿足不同硬體需求
- **原生醫療工具調用**：可整合電子健康記錄（EHR）和影像系統（PACS），自動查詢藥物資料庫、醫療文獻等資源
- **臨床任務表現優異**：在 EHR 查詢、臨床計算代碼生成、醫療文獻接地等任務上，相比 Gemma 4 有顯著性能提升（最高達 56%）
- **廣泛部署支援**：支援醫院伺服器、雲端環境、行動裝置等多種部署場景，可透過 Ollama、Unsloth、llama.cpp 等多個平台部署
- **開發者生態活躍**：MedGemma 系列已下載超過 1000 萬次，貢獻超過 1000 個衍生模型，被引用超過 2000 篇論文

## 結論
MedGemma 2 標誌著 Google 在醫療 AI 領域的重要進展，透過開源模型降低醫療 AI 開發門檻，並透過工具調用能力提升醫療應用的實用性，為全球醫療開發者提供強大的基礎設施來構建更先進的醫療應用。

---

*註：模型輸出應視為初步結果，需經過獨立驗證、臨床相關性分析及進一步研究開發方法論驗證。*
