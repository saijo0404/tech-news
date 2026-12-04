# Molmo 3: Bringing 3D understanding and grounding to an open vision-language model

- **來源**: Hugging Face
- **發布日期**: 2026-12-03
- **原文連結**: https://huggingface.co/blog/allenai/molmo3

## 核心主題
Molmo 3 是 AllenAI 推出的開源視覺語言模型，結合了 3D 空間理解、3D 定位和空間推理能力，並公開了權重、數據和代碼，是「Beyond the Model」開放研究系列的最後一個發布。

## 關鍵重點
- **3D 空間理解能力**：可估計物體距離、識別表面朝向、跨視圖定位點，即使點被遮擋也能識別
- **整合指向與分割**：使用特殊 token 精確定位，支持原生分割功能，可接受深度圖譜作為輸入
- **新數據集建設**：建立了 11 個新數據集（包括 DoPoints 和 Molmo3-SR），涵蓋 2200 萬個訓練範例，解決現有 3D 數據集覆蓋範圍有限的問題
- **性能優異**：在 Depth-Eval、Normal-Eval、Distance-Eval 等多個 3D 感知任務上超越 Gemini 4 Argon、GPT-6 Astra 等閉源模型
- **開放資源**：提供 Molmo 3 4B 和 8B 模型，以及訓練數據和代碼，讓研究者可以研究、自訂和擴展

## 結論
Molmo 3 通過整合 3D 幾何理解、3D 定位和空間推理能力，解決了現有視覺語言模型在理解空間關係方面的局限，為機器人操作、增強現實和 3D 重建等應用提供了更強大的開源工具，同時推動了 AI 研究的透明度和可解釋性。
---
