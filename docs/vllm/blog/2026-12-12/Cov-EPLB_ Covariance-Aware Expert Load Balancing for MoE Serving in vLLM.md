# Cov-EPLB: Covariance-Aware Expert Load Balancing for MoE Serving in vLLM

- **來源**: vLLM Blog
- **發布日期**: 2026-12-12
- **原文連結**: https://vllm.ai/blog/2026-12-12-cov-eplb-expert-load-balancing

## 核心主題
在專家並行（Expert Parallelism）架構下，跨 Rank 的 MoE 負載變異主要來自二階的步驟間波動，而非一階的平均偏斜。vLLM 團隊提出 Cov-EPLB 技術，透過兩種無需額外專家副本的方法來解決這些波動問題。

## 關鍵重點
- **問題根源**：傳統 EPLB 只平衡平均負載，無法消除每步的尖峰波動。共激活的專家若被放置在同一 Rank，會導致該 Rank 在特定 chunk 時負載過高，而其他 Rank 則相對輕載。
- **技術一：載入時分散（Load-time EP dispersion）**：在服務前，基於檢查點權重估算專家共激活關係，將共激活的專家分散到不同 Rank。此方法無需暖機數據且零服務開銷。
- **技術二：線上協方差感知動態專家交換（Online covariance-aware dynamic expert swapping）**：在服務期間，根據實際工作負載動態重平衡專家分配，使用異步遷移且不增加 HBM 佔用。
- **實驗結果**：在 8 張 NVIDIA B200 GPU 上的測試中，結合兩種技術相比靜態 EP，Inkling-FP8 的預填充吞吐量提升 5.04%，DeepSeek-V4.1-Flash 提升 3.29%；高併發批次解碼吞吐量分別提升 1.07% 和 2.29%。

## 結論
Cov-EPLB 透過理解專家共激活模式，從根本上解決了傳統 EPLB 無法處理的步驟間波動問題。這兩項技術可獨立或結合使用，為 MoE 服務提供了更高效的專家並行負載平衡方案。

---