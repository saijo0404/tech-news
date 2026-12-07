# Commitment tuning: Training reasoning models without annotated rationales

- **來源**: Google Research Blog
- **發布日期**: 2026-12-04
- **原文連結**: https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/

## 核心主題
Google 研究團隊提出了一種新的訓練推理模型方法（Commitment tuning），透過單一承諾參數在強化學習與最大似然估計之間進行插值，使模型能從輸入輸出對中學習複雜推理，無需標註的推理過程。

## 關鍵重點
- **承諾參數 q**：控制損失函數在 RLVR（q=0）與 SFT（q=1）之間的連續變化，決定訓練信號的放大程度。
- **冷啟動問題**：高承諾值（如 q=0.75）能快速跳出冷啟動，但容易記住噪聲；低承諾值抗噪聲但難以跳出冷啟動。
- **GARL 算法**：Gradient-Amplified RL 可在單階段從輸入輸出對訓練推理模型，無需標註推理過程，實驗顯示在多個模型上均優於傳統方法。
- **實驗驗證**：在 Qwen 3 和 Gemma 模型上測試，適當的承諾值（如 q=0.75）能在跳出冷啟動與抗噪聲之間取得最佳平衡。

## 結論
Commitment tuning 提供了一種更靈活的推理模型訓練框架，透過調整承諾參數可在跳出冷啟動與抗噪聲之間取得平衡，特別適用於難以收集標註推理過程的領域（如機器人控制、跨模態控制等）。
---