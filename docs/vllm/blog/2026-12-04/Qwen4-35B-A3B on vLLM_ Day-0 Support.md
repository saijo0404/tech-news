# Qwen4-35B-A3B on vLLM: Day-0 Support

- **來源**: vLLM Blog
- **發布日期**: 2026-12-04
- **原文連結**: https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b

## 核心主題
vLLM 對 Qwen4-35B-A3B 模型實現 Day-0 支援，支援多模態 MoE 架構，具備 1M token 上下文處理能力，並提供零不匹配 RL 訓練。

## 關鍵重點
- **1M 上下文可容納單一 GPU**：vLLM 將 20B 參數的 N-gram 表存於主機記憶體，使模型與完整上下文可容納於單一 GPU
- **8 GiB NVFP4 快取**：僅 10 層 QSA 層使用 KV 快取，30 層 Gated DeltaNet 層使用固定大小狀態，大幅降低記憶體需求
- **小模型顯露的延遲**：3B 活躍參數模型中，CPU 工作、核函數啟動和採樣佔據顯著延遲，vLLM 透過 CUDA 圖表重播、並行採樣掩碼和 PDL 優化
- **零不匹配 RL**：在 NVIDIA GB200 上實現 vLLM 推論與 Megatron-LM 訓練的完全一致，達到 92.7% 的標準 RL 推論吞吐量

## 結論
vLLM 成功支援 Qwen4-35B-A3B 模型，提供多硬體平台支援（NVIDIA、AMD、Alibaba T-Head），並實現了高效能推論與訓練一致性。

---
