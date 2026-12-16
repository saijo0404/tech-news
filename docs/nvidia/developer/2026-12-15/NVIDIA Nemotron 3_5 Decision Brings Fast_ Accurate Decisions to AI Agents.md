# NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/

## 核心主題
NVIDIA 推出 Nemotron 3.5 Decision，這是首款專為 AI 代理決策任務設計的開源模型，能以極快速度和高度準確性從選項中做出判斷，解決傳統語言模型逐字生成決策導致效率低下的問題。

## 關鍵重點
- **運作方式不同於傳統模型**：不生成文字內容，而是直接接收「狀態（證據）」、「問題」和「選項」，一次性返回每個選項的概率分數，無需解析輸出。
- **提供兩種模式**：快速模式（一次讀取狀態回答所有問題，節省計算）與準確模式（結合每個問題重新讀取狀態，適合長輸入）。
- **性能優異**：在 Hugging Face Decision Index 上，每項決策延遲僅約 18 毫秒（RTX PRO 6000），在 EXO Labs 的 local.ai 評估中位於速度-準確性前沿。
- **多場景應用**：可應用於安全檢查（如 CrowdStrike、Harvey）、請求路由（如 Factory、ServiceNow）和分類分發（如 SAP）等 AI 代理關鍵決策任務。
- **可客製化與可微調**：開源模型支持基於自身數據的微調，多家企業（Docusign、Plurai、WRITER）已驗證其可通過微調提升準確性。

## 結論
Nemotron 3.5 Decision 為 AI 代理系統提供了高效、準確且可客製化的決策能力，特別適合需要快速判斷、安全檢查和任務分發的場景，是當前 AI 代理生態系統的重要突破。

---