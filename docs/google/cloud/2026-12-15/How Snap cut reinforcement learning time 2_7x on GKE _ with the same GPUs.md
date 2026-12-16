# Same GPUs, 2.7x faster: How Snap accelerated recommendation RL with GKE

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-16
- **原文連結**: https://cloud.google.com/blog/products/media-entertainment/same-gpus-27x-faster-how-snap-accelerated-recommendation-rl-with-gke/

## 核心主題
Snap 利用 Google Kubernetes Engine (GKE) 優化了推薦系統的強化學習 (RL) 訓練流程，在完全相同的 GPU 資源下實現了 2.7 倍的速度提升。

## 關鍵重點
- **訓練階段加速 5.1 倍**：通過重用共享輸入計算（使用 veRL 的 PrefixGrouper），將 32 次重複的相同輸入計算優化為一次，使訓練步驟從 29.5 秒減少到 5.8 秒。
- **生成階段時間減少一半**：通過將 Ray 頭節點的 CPU 配置設為 num-cpus: 0，釋放被阻塞的 CPU 資源，使生成階段時間從 20.4 秒減少到 11.1 秒。
- **端對端效率提升 2.68 倍**：整體 RL 訓練步驟時間從 53.4 秒減少到 19.9 秒，500 個步驟從 7.4 小時減少到 2.8 小時，GPU 小時數減少 63%。

## 結論
Snap 與 Google Cloud 團隊通過針對性的架構優化（而非增加 GPU 資源），成功大幅提升了 RL 訓練效率。這一案例為其他團隊提供了可複製的最佳實踐：優化輸入計算重用、釋放 CPU 瓶頸、檢查推理引擎一致性，並將升級與資源分佈視為權衡問題。

---