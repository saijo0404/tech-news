# Harness Engineering Through Configuration: What VAKRA Taught CUGA

- **來源**: Hugging Face
- **發布日期**: 2026-12-01
- **原文連結**: https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra

## 核心主題
IBM Research 團隊通過 VAKRA benchmark 測試 CUGA 代理，發現通過優化代理 harness（而非模型）可顯著提升多步驟任務的成功率。

## 關鍵重點
- **原生函數呼叫模式**：取代預先編寫代碼的程式碼優先執行方式，讓代理可逐步檢視結果再決定下一步
- **可配置短列表器**：可選擇 LLM、嵌入或混合策略來縮減工具目錄，解決 hundreds of APIs with similar names 的問題
- **最終答案管道**：確保輸出格式嚴格且可評分，即使任務中途失敗也能產生可評估的答案
- **多跳任務成功率提升**：從 19% 提升至 52.8%，功能呼叫貢獻最大（45% 提升），短列表器次之（30%）

## 結論
這些配置改進是可重用的，不依賴特定 benchmark，使企業團隊無需為每個工作流撰寫新的 harness。CUGA 在 VAKRA 的 four capabilities 上全面超越 LangGraph ReAct 代理，特別是在多跳任務和多來源多步驟任務下表現突出。

---