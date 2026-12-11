# Optimizing Kimi K3.1 Pro on NVIDIA Vera Rubin: Up to 8× the Throughput of GB300

- **來源**: vLLM Blog
- **發布日期**: 2026-12-10
- **原文連結**: https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin

## 核心主題
vLLM 團隊在 NVIDIA Vera Rubin NVL72 系統上優化 Kimi K3.1 Pro 模型，實現比 NVIDIA GB300 NVL72 高達 8.08 倍的吞吐量，同時保持相同的互動性。

## 關鍵重點
- **精確的平行化策略**：根據不同階段（Prefill/Decode）和負載情況，採用 TP8+DCP8（低延遲）和 DEP+DWDP（高吞吐量）等專屬佈局，最大化效率。
- **負載平衡與 KV 容量優化**：透過數據並行負載平衡器（DPLB）和 HBM KV 池機制，增加 2,752 GiB 儲存空間（達總容量 15%），前綴緩存命中率維持 95.5%。
- **針對 Rubin 架構的核函式優化**：低延遲解碼步驟快 1.57 倍，高批次 MoE 層快 2.8 倍、KDA 解碼快 3.8 倍，整體提升 103.5K tokens/s 每 GPU。

## 結論
透過針對 Vera Rubin 架構的專屬優化，vLLM 成功將 Kimi K3.1 Pro 的推理效能大幅提升，為未來大模型在新一代 GPU 上的高效推理提供重要參考與最佳實踐。
---
