# The finest Qwen4 harness adapters - a single LoRA adapter for efficient agentic coding at every reasoning level

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-18
- **原文連結**: https://huggingface.co/blog/qwen4-harness-adapters

## 核心主題
本文介紹了 Qwen4-35B-A3B harness adapter，單一 LoRA adapter 可高效支援三個推理層次（low、high、xhigh）的代理程式編碼。

## 關鍵重點
- 單一 adapter 可跨不同推理層次獲得更好的訓練轉移效果
- 採用 GRPO 訓練方法，每個推理層次設定不同 token 預算上限（low: 8k, high: 16k, xhigh: 32k）
- 高推理層次使用 21% 較少輸出 token，solve rate 達 69.3%
- 過濾數據並移除模型總能解決的任務，保留 10% 從未解決的任務
- 最佳檢查點在 step 140，相比基線模型 Terminal-Bench 準確度提升 0.7 分，SWE-bench Pro 提升 1.4 分
- 過度優化長度會損害準確性，簡單配方在 150 步左右達到最佳平衡

## 結論
透過端對端評估選擇最佳檢查點，保持簡單訓練曲線，單一 adapter 可高效支援多推理層次並平衡準確性與成本。
---
