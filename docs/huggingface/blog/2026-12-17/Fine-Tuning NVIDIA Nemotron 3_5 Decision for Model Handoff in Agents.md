# Fine-Tuning NVIDIA Nemotron 3.5 Decision for Model Handoff in Agents

- **來源**: Hugging Face
- **發布日期**: 2026-12-17
- **原文連結**: https://huggingface.co/blog/nvidia/nemotron-decide-handoff

## 核心主題
這篇文章介紹了如何微調 NVIDIA Nemotron 3.5 Decision 模型，用於預測編程代理何時可以將執行權限移交給另一個模型，從而降低 API 成本。

## 關鍵重點
- 使用 Nemotron 3.5 Decision 指導的 Switchyard 手動移交，在 Terminal-Bench 2.1 上將 API 支出降低了 44.2%，在 DeepSWE 1.1 上降低了 39.0%
- 一個大型語言模型作為教師，審查每個完成的軌跡並標記第一個適合移交的點
- 當準備度分數超過可配置閾值時，Switchyard 將下一個請求和完整的對話歷史發送到高效模型

## 結論
通過微調 Nemotron 3.5 Decision 模型，可以在保持類似解決率的情況下顯著降低 API 成本，特別是在需要大量計算的編程任務中效果明顯。
---