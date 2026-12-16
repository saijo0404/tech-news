# NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model

## 核心主題
NVIDIA Kumo-Labs Tabular Language Prediction (TLP) 模型結合了表格基礎模型 (TFM) 與大語言模型 (LLM)，實現了表格數據的上下文學習，能夠有效處理表格數據分類任務。

## 關鍵重點
- Kumo-Labs TLP 使用 NVIDIA Kumo Tabular 作為 TFM 編碼器，將表格數據轉換為少量 token 後輸入 LLM，解決了表格數據上下文窗口限制問題
- 通過提供表格和列的描述文本，模型能夠利用外部知識輔助預測，在少量示例行上就能達到準確預測
- 在31個數據集上測試，Kumo-Labs TLP 在低上下文行數時比 TFM 提升最多22%，比 LLM 提升12%，且在最大上下文行數下推理速度快15倍

## 結論
Kumo-Labs TLP 成功結合了表格基礎模型與大語言模型的優勢，為表格數據科學提供了新的解決方案，可通過 NVIDIA 的 structured-data-models 庫使用。
---