# Co-designing the next Olmo model on Google Cloud TPUs

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-19
- **原文連結**: https://cloud.google.com/blog/products/ai-machine-learning/co-designing-the-next-olmo-model-on-google-cloud-tpus/

## 核心主題
Google Cloud 與 Seattle 的 Ai2 (Allen Institute for AI) 合作，在 Google Cloud TPUs 上從零開始設計並訓練了 Olmo 模型的下一個版本，這是一個完全開源的 frontier AI 模型。

## 關鍵重點
- **架構共設計與效能提升**：通過系統性的消融實驗優化架構，將 Model FLOPs Utilization (MFU) 從 10.6% 提升至 31.8%，提升了 3.0 倍。
- **14 兆 token 預訓練**：使用 Cloud Pathways 在 3,072 片 TPU v4 晶片上完成了 14 兆 token 的預訓練，僅用 17.8 天，產出 72.6B 參數的混合專家模型。
- **效能與成本優勢**：相比 Olmo 3 32B 稠密模型，新模型在預訓練階段只需 70% 的計算量，但在 OlmoBaseEval 上得分高出 7.7 分（69.1 vs 61.4）。
- **完全開源與透明**：所有權重、數據、代碼和訓練配方完全開源，團隊可申請非商業研究預覽，預計 2027 年初全面開源。

## 結論
Google Cloud 與 Ai2 的合作標誌著端到端模型共設計和訓練的新里程碑，通過開源 TPU 堆疊（MaxText 和 Tunix）實現了從架構設計到推理服務的全流程優化，為未來完全開源的 frontier AI 模型奠定了基礎。
---
