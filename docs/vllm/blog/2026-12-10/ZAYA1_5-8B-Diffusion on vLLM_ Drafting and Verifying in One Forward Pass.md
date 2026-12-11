# ZAYA1.5-8B-Diffusion on vLLM: Drafting and Verifying in One Forward Pass

- **來源**: vLLM Blog
- **發布日期**: 2026-12-10
- **原文連結**: https://vllm.ai/blog/2026-12-10-zaya1.5-8b-diffusion

## 核心主題
vLLM 即時支援 Zyphra 推出的 ZAYA1.5-8B-Diffusion 模型，採用「單次前向傳播同時完成草稿與驗證」的創新架構，在企業任務測試中比傳統自迴歸解碼快 3.1 倍。

## 關鍵重點
- **單次前向傳播解碼**：每個推理步驟同時進行草稿（draft）與驗證（verify），無需額外模型或額外前向傳播，每步可產生 3.2 個 token。
- **自推測架構**：使用同一套權重進行草稿與驗證，透過 Markov 草稿頭（Markov drafting head）確保 token 間的依賴關係，輸出品質與傳統自迴歸解碼完全一致。
- **顯著性能提升**：在 NVIDIA GB300 上比自迴歸解碼快 2.2 倍（1 請求時），GB200 快 2.1 倍，MI355X 快 1.8 倍；在 128 請求時仍保持 1.6-1.7 倍性能提升。
- **硬體支援全面**：Day 0 即支援 NVIDIA Blackwell (GB200, GB300, B200, B300)、H200、DGX Spark 以及 AMD Instinct (MI355X, MI350X)。
- **FP8 優化與融合核**：專家模組以 FP8 運行，路由器與草稿頭融合為單一核，Blackwell 支援 TensorRT-LLM MoE 核，AMD 支援 HIP 核。

## 結論
vLLM 透過單次前向傳播的自推測解碼技術，大幅提升了 ZAYA1.5-8B-Diffusion 模型的推理效率，同時保持輸出品質不降低，為企業級代理任務帶來顯著性能突破。

---

## 使用方式
- **NVIDIA 環境**：使用 `vllm/vllm-openai:zaya` 映像，設定 `--speculative-config '{"method": "single_forward"}'`
- **AMD 環境**：使用 `vllm/vllm-openai-rocm:zaya` 映像，限制請求數至 256
- **DGX Spark**：限制 GPU 記憶體使用率至 50%，請求數至 24

## 性能比較
| 模式 | 每步 token 數 | 1 請求時吞吐量 | 128 請求時吞吐量 |
|------|-------------|---------------|----------------|
| 自迴歸解碼 | 1 | 1.0x | 1.0x |
| 單次前向解碼 | 3.2 | 2.2x (GB300) | 1.7x (GB300) |
| 雙次前向解碼 | 5.4 | 1.06x | 1.0x |
