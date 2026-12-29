# From Vendor Forks to Native Plugins: Inside vLLM Ascend's Plugin Architecture and Evolution

- **來源**: vLLM
- **發布日期**: 2026-12-28
- **原文連結**: https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin

## 核心主題
vLLM Ascend 透過原生 Plugin 架構實現硬體加速，避免維護落後 fork，提供零學習成本的標準體驗。

## 關鍵重點
- **標準體驗零學習成本**：預裝容器自動發現 Ascend 後端，CLI 參數與 GPU 一致，支援 TP/DP/PP/EP 並行
- **Day-0 原生性能**：支援既有架構（CANN fused kernels）與前沿模型（DeepSeek-V4、GLM-5.3-Flash 等）
- **可預測升級**：自動化 upstream 分析與雙基準 CI 保持與 vLLM 同步，避免落後
- **量化支援**：支援 fp8、int8、mxfp8、mxfp4、hif8 等多種量化格式，直接管理量化載付與比例核
- **異質 KV Cache 管理**：擴展 MLAAttentionSpec 與 FullAttentionSpec，支援 TP 複製稀疏索引鍵與比例緩存
- **靜態圖表重播**：採用無編譯 BreakableACLGraphWrapper，避免模型編譯啟動延遲
- **雙軌開發策略**：針對前沿模型先快速孵化，穩定後再上遊至 vLLM 核心
- **CI 防護機制**：實施靜態介面分析與雙基準 CI，確保相容性

## 結論
vLLM Ascend 透過 Plugin 架構成功實現了硬體加速與標準體驗的平衡，透過雙軌開發策略與自動化 upstream 分析，確保長期穩定性與相容性，為未來硬體支援奠定堅實基礎。

---
