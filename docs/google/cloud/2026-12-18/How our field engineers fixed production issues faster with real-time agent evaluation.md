# How our field engineers fixed production issues faster with real-time agent evaluation

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-19
- **原文連結**: https://cloud.google.com/blog/topics/consulting/fix-production-issues-faster-with-real-time-agent-evaluation/

## 核心主題
Google Cloud Consulting 團隊建立了一套即時評估管道，用於監控 AI 代理在生產環境中的表現，透過實時評分快速發現並修復問題。

## 關鍵重點
- **非阻塞式評估**: 每次對話回合結束後，系統將對話內容送交評估服務進行背景評分，避免影響用戶體驗。
- **即時問題偵測**: 透過 LLM-as-a-judge 服務對每個回合進行安全、準確性和工具使用品質評分，並將結果儲存於 BigQuery。
- **初期問題**: 在負載測試中遇到伺服器超載、連線超時、重複數據和預覽功能錯誤等問題。
- **解決方案**: 透過調整 Cloud Run 資源配置、並行處理指標、優化 Pub/Sub 流量控制以及實施雙重鎖定機制來解決問題。

## 結論
實時代理評估管道需要與所監控應用相同的容錯能力。透過負載測試和優化，團隊成功建立了可處理生產級流量的評估系統，並有效利用了 Google Cloud 的服務。

---

## 推薦做法
若您在 Google Cloud 上構建實時 AgentOps，建議從 Gen AI 評估服務開始，使用 LLM-as-a-judge 進行評分，並在正式上線前以真實並發量進行負載測試。可結合 Cloud Run、Pub/Sub、BigQuery 和 Looker，並根據團隊需求搭配 Gemini 平台內建的監控功能。
