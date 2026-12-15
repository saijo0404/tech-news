# Build production-grade voice and video agents with Gemini with this reference architecture

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-12
- **原文連結**: https://cloud.google.com/blog/topics/consulting/a-reference-architecture-for-live-multimodal-agents/

## 核心主題
這篇文章介紹了如何為生產級的語音和視頻代理（live multimodal agents）建立參考架構，以應對傳統文本代理無法處理的即時對話挑戰。

## 關鍵重點
- 現代統一多模態模型（如 Gemini 3.8 Live）可以原生處理音頻、視頻和文本，無需轉換，能直接感知語氣情緒並適應用戶狀態
- 生產級代理需要解耦系統架構，將即時媒體傳輸、狀態控制/防護和異步可觀測/評估分開，以處理媒體包傳輸與工具調用的時間差異
- 最佳實踐包括非阻塞執行、主動記憶管理、防護措施（如臨時令牌和並行篩檢）和成本優化（如閒置會話休眠）

## 結論
通過採用此參考架構和最佳實踐，企業可以成功將語音和視頻代理原型轉化為生產級應用，提升客戶服務、金融諮詢等場景的 AI 體驗。

---