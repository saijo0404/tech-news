# GLM-5.4 on vLLM: Day-0 Support for Large Looped Model

- **來源**: vLLM Blog
- **發布日期**: 2026-12-23
- **原文連結**: https://vllm.ai/blog/2026-12-23-glm54-day0

## 核心主題
vLLM 正式支援 GLM-5.4 大語言模型，該模型擁有 754B 總參數、~32B 活躍參數和 1M token 上下文，採用獨特的循環編碼器架構。

## 關鍵重點
- **模型架構創新**：GLM-5.4 採用循環編碼器設計，中間 28 層跑兩次，每 token 需經過 106 層計算，但檢查點僅儲存 78 層，大幅降低參數需求。
- **硬體廣泛支援**：完整支援 NVIDIA Blackwell (GB300/B300)、AMD MI350、Huawei Ascend 和 Alibaba Zhenwu PPU 等多種硬體平台。
- **長上下文優化**：透過 PCP×DCP 預填充技術和 NIXL 分散式服務，可處理高達 1M token 的長上下文需求。
- **推測解碼加速**：支援原生 MTP 頭和 DFlash2 撰寫器，可提升推論速度，在低併發時解碼延遲降低 30%。
- **零不匹配 RL 訓練**：vLLM 滾動與 Megatron-LM (mLite) 訓練產生完全一致的 log-probs，18.6M 生成 token 中 0 個在 RL 步驟中不同。

## 結論
vLLM 成功實現 GLM-5.4 的 Day-0 支援，提供跨硬體平台的完整部署方案，包括低延遲 TP 解碼、DeepGEMM MegaMoE 和長上下文預填充等關鍵優化，為大規模循環模型推理提供強大基礎設施。
---
