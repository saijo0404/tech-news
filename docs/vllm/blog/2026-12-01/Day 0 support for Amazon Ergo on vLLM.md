# Day 0 support for Amazon Ergo on vLLM

- **來源**: vLLM Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://vllm.ai/blog/2026-12-01-amazon-ergo

## 核心主題
vLLM 與 Amazon Frontier Model Research (FMR) 合作，在 Day 0 就支援了 Amazon Ergo 大模型，這是一個 1.1T 參數的稀疏混合專家模型，具備 55B 活躍參數和 1M token 上下文窗口，專為長期推理和代理程式碼設計。

## 關鍵重點
- **模型架構**：1.1T 總參數（55B 活躍），64 層（1 個稠密 + 63 個 MoE，包含 256 個非閹割 ReLU²專家），採用 3:1 滑動窗口和全局 NoPE 注意力機制，支援 262K 詞彙表和 1M token 上下文窗口。
- **量化與硬體**：提供預量化 MXFP4 和 MXFP8 版本，支援 NVIDIA GB300、GB200、B300 和 H200 硬體，使用自訂 DeepGEMM MegaMoE 和 Marlin 核。
- **長上下文 KV 快取**：透過選擇性 FP8 KV 快取和 --draft-kv-pool 參數，幾乎將 GPU KV 容量翻倍，同時保持 BF16 精度。
- **推測性解碼與強化學習**：內建 5 層 DSpark 推測模型，在 8× B300 上可將單用戶解碼速度提升近 3 倍，並支援 Day-0 LoRA 強化學習（與 SkyRL 搭配）。

## 結論
vLLM 提供了 Amazon Ergo 的完整 Day 0 支援，包括預製容器、硬體驗證、優化實作和強化學習整合，為長期推理和代理工作負載提供了強大的推理解決方案。
