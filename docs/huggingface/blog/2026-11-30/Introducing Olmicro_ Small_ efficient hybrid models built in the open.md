# Introducing Olmicro: Small, efficient hybrid models built in the open

- **來源**: Hugging Face
- **發布日期**: 2026-11-30
- **原文連結**: https://huggingface.co/blog/allenai/olmicro

## 核心主題
Olmicro 是 AllenAI 推出的五款完全開源的語言模型套件，提供從 2.75 億到 27 億參數的模型，採用混合架構以在有限算力下進行研究。

## 關鍵重點
- 五款模型（275M、450M、810M、1.4B、2.7B）採用相同的三階段訓練配方，支援 64K 上下文，並提供 1,707 個中間檢查點供研究使用
- 混合架構結合 80% 循環 Gated DeltaNet 層與 20% 全注意力層，大幅降低長文本處理的記憶體需求（2.7B 模型在 65K 上下文下僅需 1.55 GiB 記憶體）
- 即使是最小模型也能透過強化學習顯著提升數學推理能力，且訓練成本低（2.7B 模型從 37.4% 提升至 77.3%）

## 結論
Olmicro 為學術研究者和開發者提供了在有限算力下研究語言模型學習過程的開源工具，並作為後續研究（如後訓練）的實證基礎，是 Beyond the Model 系列的首發作品。
---
