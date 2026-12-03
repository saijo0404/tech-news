# Voice Code Bench joins the Open ASR Leaderboard

- **來源**: Hugging Face
- **發布日期**: 2026-12-02
- **原文連結**: https://huggingface.co/blog/voice-code-bench

## 核心主題
介紹了 Voice Code Bench 這個新的評估基準，用於衡量語音識別系統在關鍵實體（如電子郵件、命令代碼等）上的準確性，並已加入 Hugging Face 的 Open ASR Leaderboard。

## 關鍵重點
- Voice Code Bench 包含 300 個真人記錄的英語職場片段，包含 1,482 個標註值，包括命令行旗標、文件路徑和電話號碼等關鍵實體。
- 評估標準不僅考慮字詞錯誤率 (WER)，還引入「關鍵實體匹配」指標，以衡量語音識別系統在關鍵實體上的準確性。
- 在 Voice Code Bench 上，Whisper large-v3 和 NVIDIA Parakeet TDT 0.6B v3 的 WER 都接近 10%，但實體匹配得分分別為 87.31% 和 78.81%，顯示即使 WER 相近，模型在關鍵實體上的表現仍有顯著差異。
- 評估使用 Qwen3.8-27B 作為評判模型，所有模型權重、數據集版本和評分代碼都是公開的。

## 結論
對於依賴語音應用處理關鍵實體的系統，應使用 Voice Code Bench 等基準進行測試，以確保關鍵實體的準確識別。
---