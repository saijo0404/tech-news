# Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-18
- **原文連結**: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts

## 核心主題
NVIDIA Nemotron 3.5 Transcribe 模型實驗顯示，使用阿拉伯語指令而非英文指令能顯著提升阿拉伯語語音識別準確度。

## 關鍵重點
- **阿拉伯語提示效果最佳**：相比英語提示，阿拉伯語提示可降低 WER（字詞錯誤率）11.28%，在 SADA 測試集上使錯誤片段從 2,317 降至 422
- **提示語言與內容皆有影響**：將英語提示翻譯成阿拉伯語可降低 WER 10.47 分，而僅在英語提示中提及阿拉伯語僅降低 5.90 分
- **僅指定語言字段無效**：將「Language: as spoken」改為「Language: Arabic」未改善 WER
- **無需權重調整**：透過使用阿拉伯語指令即可提升準確性，無需修改模型權重
- **跨測試集一致**：在六個阿拉伯語測試集（SADA、Common Voice 18、MASC、MGB-2、Casablanca）上，阿拉伯語提示均降低 WER 和 CER

## 結論
處理阿拉伯語音時，應在用戶訊息中包含阿拉伯語指令而非僅在英文指令中提及。此發現證實提示語言本身對模型輸出有顯著影響，且效果取決於提示內容的具體翻譯。

---
檔案已成功儲存至指定路徑。