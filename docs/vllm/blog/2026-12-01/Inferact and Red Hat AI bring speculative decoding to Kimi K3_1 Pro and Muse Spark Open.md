# Inferact and Red Hat AI bring speculative decoding to Kimi K3.1 Pro and Muse Spark Open

- **來源**: vLLM Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding

## 核心主題
Inferact 和 Red Hat AI 合作推出了兩個 draft model（Kimi K3.1 Pro DSpark 和 Muse Spark Open DFlash2），利用 speculative decoding 技術加速大模型推理過程。

## 關鍵重點
- DSpark 結合了並行 drafting backbone 和 Markov head，Kimi K3.1 Pro DSpark 使用 5 個 dense decoder 層，每次前向傳播預測 7 個 token
- DFlash2 加入了 local dynamic convolutions 和 candidate selector，Muse Spark Open DFlash2 使用 5 個 transformer 層
- Kimi K3.1 Pro DSpark 在 GSM8K 上接受長度達 5.566，在 AgentX benchmarks 上達 3,064 tokens/秒
- Muse Spark Open DFlash2 在 MATH-500 上接受長度達 4.613，在 SPEED-Bench RAG 上達 3.53 倍吞吐量提升
- vLLM 重設計了 KV cache 管理，使 draft model 的 attention 架構不再依賴 target model

## 結論
這項合作通過 open-source Speculators 專案，將模型開發、vLLM 服務和評估整合在一起，為開發者提供了更靈活的 draft model 開發框架。
---