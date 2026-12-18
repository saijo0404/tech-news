# Which ADK runtime control to choose and when

- **來源**: Google Cloud Blog Developers & Practitioners
- **發布日期**: 2026-12-17
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/which-adk-runtime-control-to-choose-and-when/

## 核心主題
這篇文章提供了一個實用指南，幫助開發者根據不同的生產環境失敗模式，選擇合適的 ADK（Agent Development Kit）運行時控制措施，以提升 AI 代理的穩定性和可預測性。

## 關鍵重點
- **重複工具循環**：使用循環電路斷開器（loop circuit breaker），在第三次呼叫相同工具時停止，適用於狀態 polling 工具。
- **會話花費失控**：實施會話預算上限（session budget cap），追蹤累積 token 並在達到上限時停止模型呼叫。
- **多輪成本增長**：使用前綴快取和壓縮（prefix caching and compaction），快取穩定前綴並壓縮歷史記錄。
- **工具參數格式錯誤**：實施有界自修復重試（bounded self-healing retries），捕捉異常並限制重試次數。

## 結論
可預測的代理成本和可靠性來自於將 Gemini 的推理能力與確定性邊界結合。開發者應該根據具體的生產失敗模式，從上述四種控制措施中選擇合適的組合，並參考官方 ADK 文檔和示例代碼來實施這些模式。

---