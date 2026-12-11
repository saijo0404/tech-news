# Decision models in ADK

- **來源**: Google Cloud Blog Developers & Practitioners
- **發布日期**: 2026-12-11
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/decision-models-in-adk/

## 核心主題
Google 在 Agent Development Kit (ADK) 中新增分類器 API，提供專用的決策模型，讓代理能在不呼叫完整 LLM 的情況下快速、低成本地做出決策。

## 關鍵重點
- **決策模型 vs LLM**：決策模型針對特定決策任務（如分類、二值判斷、評分）進行優化，能在單次前向傳播中返回每個選項的校準概率，速度比 LLM 快 14-35 倍，成本更低。
- **三種問題類型**：決策模型可回答三種類型問題：(1) 分類問題（選擇哪個標籤）、(2) 二值問題（是否為真）、(3) 評分問題（在評分標準上位置）。
- **模型無關 API**：同一套程式碼可在 Gemini Decision 1、GPT-6 Luna、Jev 或 Gemini 4 Hydrogen 等不同決策模型上運行，方便原型開發。
- **工作流程路由**：ClassifierNode 類別可根據輸入使用決策模型進行路由，比使用 LLM 代理更安全，因為路由總是預定義的標籤，且 ADK 會在建立圖時檢查有效性。
- **工具呼叫門控**：可使用決策模型作為函數來決定哪些工具呼叫需要使用者確認，例如區分 SELECT 和 DELETE 語句，提高安全性。
- **四種分類器選擇**：ADK 提供四種分類器：GeminiDecisionsClassifier（Gemini Decision 1）、OpenAIDecisionsClassifier（GPT-6 Luna）、TypesafeClassifier（Jev）和 LlmClassifier（任何支援的 LLM）。

## 結論
決策模型是 ADK 中提升效能與成本效益的關鍵功能，特別適合需要快速決策的工作流程（如路由、工具呼叫門控）。雖然準確度與 LLM 相當，但速度更快、成本更低。建議在需要快速決策的場景中使用決策模型，而在需要長篇幅推理的場景中則使用 LlmClassifier。

---