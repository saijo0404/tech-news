# Muse Glimmer 1.5 on vLLM: From DGX Spark to the Datacenter

- **來源**: vLLM Blog
- **發布日期**: 2026-12-21
- **原文連結**: https://vllm.ai/blog/2026-12-21-muse-glimmer-1-5

## 核心主題
vLLM 正式支援 Meta 推出的 Muse Glimmer 1.5 多模態大模型，提供從桌面端 DGX Spark 到數據中心 GPU 的全平台支援，支援 1M token 上下文與高效推理。

## 關鍵重點
- **模型架構**: 29.6B 參數，包含 1.8B 視覺編碼器，52 層架構（13 組全局層），支援 1M token 上下文，採用 NVFP4 與 INT4 量化。
- **推理效能**: 單用戶在 RTX 5090 上達 413.5 tokens/s，DGX Spark 為 64.7 tokens/s；數據中心 GPU（GB300/GB200/MI355X）在 128 並發請求下分別達 9,919/8,805/5,072 tokens/s。
- **DFlash2 猜測推理**: 支援動態調整驗證步數（單用戶 15 tokens，高併發時降至 3 tokens），提升批量處理效率。
- **AMD 專用優化**: MI355X 支援 MXFP4 量化，透過 AITER 加速前饋層運算。
- **多平台 Docker 支援**: 提供 NVIDIA 與 AMD 專用 Docker 映像，支援 OpenAI 相容 API、工具調用與多模態推理。

## 結論
vLLM 透過 DFlash2 猜測推理與架構優化，成功將 Muse Glimmer 1.5 部署於從桌面到數據中心的各種硬體平台，為開發者提供靈活的推理解決方案。
---

檔案已成功儲存。
