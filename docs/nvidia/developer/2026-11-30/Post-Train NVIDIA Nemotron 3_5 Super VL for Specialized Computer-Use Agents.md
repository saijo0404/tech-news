# Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-11-30
- **原文連結**: https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/

## 核心主題
這篇文章介紹如何使用 NVIDIA Nemotron 3.5 Super VL、NeMo Gym 和 NeMo RL 來訓練電腦使用代理，使其能夠完成瀏覽器支援工作流程。

## 關鍵重點
- NVIDIA Nemotron 3.5 Super VL 作為多模態模型，閱讀任務指令和視覺觀察以生成動作
- NeMo Gym 連接代理組件、應用狀態、工具和驗證器，NeMo RL 使用群組相對策略優化協調滾動收集
- 在支援工作流程 v1 數據集上訓練，將任務成功率從 50% 提高到 85%
- 原始模型會將優先級設為普通，而自訂模型會將優先級設為緊急並通過驗證器

## 結論
通過後訓練，NVIDIA Nemotron 3.5 Super VL 能夠更準確地完成電腦使用任務，特別是在需要正確設定優先級等細節的支援工作流程中表現出顯著改進。
---
