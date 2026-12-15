# Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend

- **來源**: vLLM Blog
- **發布日期**: 2026-12-14
- **原文連結**: https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash

## 核心主題
vLLM Ascend 在 Atlas 950 SuperPoD 上對 DeepSeek-V4.1-Flash 模型進行解碼性能評估，展示了從 DEP8 到 DEP64 的擴展效果。

## 關鍵重點
- 在 DEP64 配置下，每 NPU 輸出通量達到 6,604.65 tok/s，相比 DEP8 提升 93.7%，平均解碼步從 30.13ms 降至 15.80ms
- 通過更寬的專家並行（EP8 到 EP64），每 NPU 的專家數量從 49 減少到 7，目標 MegaMoE 時間從 18.16ms 降至 5.06ms，提升 39.4%
- 框架優化包括減少注意力元數據開銷（降低 20% 延遲）、CPU 線程綁定、細粒度 TP 等，顯著提升解碼效率

## 結論
vLLM Ascend 通過框架優化和 Atlas 950 SuperPoD 硬體協同，實現了 DeepSeek-V4.1-Flash 模型的高效解碼，為大規模 MoE 模型服務提供了高性能解決方案。
---
