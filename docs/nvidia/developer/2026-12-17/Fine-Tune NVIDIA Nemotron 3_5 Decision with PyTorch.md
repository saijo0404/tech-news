# Fine-Tune NVIDIA Nemotron 3.5 Decision with PyTorch

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://developer.nvidia.com/blog/fine-tune-nvidia-nemotron-3-5-decision-with-pytorch/

## 核心主題
這篇文章介紹了如何使用 PyTorch 對 NVIDIA Nemotron 3.5 Decision 模型進行微調，以適應特定領域任務（如金融事件標註），並提供了 LoRA 和完整微調的實作指南。

## 關鍵重點
- NVIDIA Nemotron 3.5 Decision 是一個 80 億參數的開源、可微調模型，能在單一前向傳播中根據上下文、問題和結果描述來評分候選結果。
- 使用 PyTorch 食譜，通過低秩適應（LoRA）或完整微調，將測試準確率從 54.9% 提升至超過 91%。
- 訓練在單一 NVIDIA GB200 NVL72 計算托盤上完成，僅需不到兩小時，使用四張 Blackwell GPU。
- 微調顯著降低了預期校準錯誤（從 39.91% 降至 0.55% 以下）和負對數似然值（從 2.92 降至約 0.21）。

## 結論
這是一個實用的教程，幫助使用者將 Nemotron 3.5 Decision 模型應用於特定領域任務，特別適合需要快速、準確決策的場景。使用者可以根據自己的分類體系和標籤，使用開源食譜進行微調。

---