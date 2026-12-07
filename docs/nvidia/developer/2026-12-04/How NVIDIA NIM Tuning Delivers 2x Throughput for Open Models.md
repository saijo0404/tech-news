# How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-04
- **原文連結**: https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/

## 核心主題
NVIDIA NIM 微服務透過自動化代理工作流優化推理配置，在 NVIDIA Blackwell 和 Hopper GPU 上為開源模型帶來最高 2 倍的輸出 token 吞吐量。

## 關鍵重點
- 自動化代理工作流優化 KV Cache 精度、批處理、CUDA 圖大小和猜測解碼，在保持模型權重、檢查點、精度、GPU 拓撲和上下文長度不變的情況下進行運行時優化
- 在 37 個開源模型上測試，幾何平均提升 1.39 倍，Gemma 4 26B 在 H200 上達 2.01 倍，Llama 3.1 8B Instruct 在 GB300 上達 1.96 倍
- 不同模型架構和硬體表現不同：密集模型受益於 B200 的記憶體頻寬，MoE 模型在 H200 上從猜測解碼中獲益更多，部分小模型已接近高效前沿
- 已發行的配置文件結合 FP8 KV Cache、MXFP8 MoE 激活、調整後的 token 預算、更大的 CUDA 圖捕獲、核選址和猜測解碼（MTP、EAGLE3 或內建草稿頭）

## 結論
NVIDIA NIM 提供經過優化的服務配置，幫助推理團隊快速高效地將新開源模型部署到生產環境，並與 vLLM 和 SGLang 社區合作開發服務配方。

---