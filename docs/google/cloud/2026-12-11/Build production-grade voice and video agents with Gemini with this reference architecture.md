# Build production-grade voice and video agents with Gemini with this reference architecture

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-12
- **原文連結**: https://cloud.google.com/blog/topics/consulting/a-reference-architecture-for-live-multimodal-agents/

## 核心主題
這篇文章介紹了如何為生產級即時多模態代理（live multimodal agents）建立參考架構，以解決傳統文本代理無法處理即時對話的問題。

## 關鍵重點
- 現代統一多模態模型（如 Gemini 3.8 Live）可以原生處理音頻、視頻和文本，無需多跳轉換，能直接感知語氣情緒並處理中斷。
- 生產級代理需要解耦系統架構，將即時媒體傳輸、狀態控制/防護和異步可觀測/評估分開，以處理低延遲的媒體包傳輸（每 20-40ms）與較慢的工具調用。
- 最佳實踐包括非阻塞執行、主動記憶管理、防護措施（ephemeral tokens、並行篩檢、水印）以及成本優化（僅在需要時傳輸視頻、讓閒置會話休眠等）。

## 結論
通過採用此參考架構和最佳實踐，企業可以成功將原型多模態代理部署到生產環境，提供生產級別的語音和視頻代理服務。
---