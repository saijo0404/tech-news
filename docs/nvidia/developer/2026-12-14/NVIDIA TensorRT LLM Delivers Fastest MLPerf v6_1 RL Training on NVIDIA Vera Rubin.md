# NVIDIA TensorRT LLM Delivers Fastest MLPerf v6.1 RL Training on NVIDIA Vera Rubin

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-14
- **原文連結**: https://developer.nvidia.com/blog/nvidia-tensorrt-llm-delivers-fastest-mlperf-v6-1-rl-training-on-nvidia-vera-rubin/

## 核心主題
NVIDIA TensorRT LLM 在 MLPerf Training v6.1 的 RL 訓練 benchmarks 中，使用 NVIDIA Vera Rubin 硬體取得最快訓練時間，涵蓋 56、64 和 1,024 GPU 規模。

## 關鍵重點
- **最佳訓練時間**：在 56 GPU 規模下，使用 TensorRT LLM 的訓練時間為 28.47 分鐘，快於使用 GB300 和 GB200 GPU 的提交結果；64 GPU 規模下，Nebius 提交達到 24.82 分鐘。
- **RL 訓練優化重點**：Decode 延遲佔據 rollout 時間的 54%，是主要瓶頸；訓練器步長設定 512 個軌跡，rollout 引擎需匹配訓練器節奏。
- **架構優化策略**：採用三步驟配方設計（latency budget 導向），56/64 GPU 採用分散式佈局（DEP），1,024 GPU 採用聚合式佈局（TEP）。
- **關鍵技術優化**：
  - 減少 attention data parallelism 的主機同步（每迭代快 16%）
  - 使用 piecewise CUDA graphs 減少 TEP 路徑主機負載（快 24%）
  - 加速 Gated DeltaNet (GDN) 層 decode 和 prefill（快 16-19%）
  - NeMo RL 的 shard-to-shard weight refit 優化（refit 時間從 21 秒降至 2.5 秒，快 88%）

## 結論
NVIDIA TensorRT LLM 透過針對 RL 訓練特性的優化（特別是 weight refit 和 decode 效率提升），在 Vera Rubin 上實現了 RL 訓練性能的重大突破，為未來大規模強化學習工作負載提供了最佳實踐參考。

---