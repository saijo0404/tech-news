# MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model

- **來源**: vLLM
- **發布日期**: 2026-12-29
- **原文連結**: https://vllm.ai/blog/2026-12-29-magi2-day0

## 核心主題
vLLM-Omni 正式支援 Sand.ai 的 MAGI-2 模型，這是開源最大的 MoE 擴散模型，可同時生成視頻與立體音頻。

## 關鍵重點
- **記憶體優化突破**：FlashInfer NVFP4 專家量化相比 BF16 降低峰值記憶體 48.4% (173.42 GiB → 89.41 GiB)，生成時間幾乎不變 (113.36s → 111.58s)
- **多模態生成能力**：支援 482.26B 參數模型，可同時處理 26.72B 視頻 token 和 431 音頻 token，使用 Qwen3.5-27B 提示 + Wan2.2 視覺 + εar-VAE 音頻
- **硬體加速差異**：RTX PRO 6000 上 Sol-Attn 加速顯著 (3.55×)，但 H100/H200/B200 上混合參考請求反而變慢；B300 上 DLO 離線優化可達 94-99% 的計算與數據傳輸並行效率
- **推理架構優化**：支援 HSDP-DP、Merged LoRA、Cache-DiT 等多種模式，提供 BF16/FP8/MXFP8/NVFP4 等多種權重精確度選擇
- **API 功能完整**：支援同步/異步端點、視頻遮罩、音頻遮罩、區域放大等實驗性功能，硬體支援涵蓋 H100/H200、B200/B300、Intel XPU、Huawei Ascend、Moore Threads MUSA

## 結論
vLLM-Omni 為 MAGI-2 提供了 Day-0 支援，透過 FlashInfer 量化、Sol-Attn 注意力機制和分佈式優化技術，在降低記憶體佔用的同時保持生成效率，為大型 MoE 擴散模型的推理提供了完整的解決方案。

---
