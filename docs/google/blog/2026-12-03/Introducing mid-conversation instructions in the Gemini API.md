# Introducing mid-conversation instructions in the Gemini API

- **來源**: Google Blog
- **發布日期**: 2026-12-03
- **原文連結**: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/

## 核心主題
Gemini API 現在支援在對話中途更新系統指令或工具，同時保持提示緩存完整，讓代理能靈活適應變化。

## 關鍵重點
- 透過 Interactions API 的 system_input 步驟，可在對話中任何階段更新系統指令或工具，且與頂層系統指令具有同等權威
- 使用 previous_interaction_id 參數維持對話上下文，避免重新處理整個對話歷史，降低成本和延遲
- 支援 added_tools 和 removed_tools 來動態調整可用工具，無需重新宣告所有工具，保持提示緩存有效

## 結論
這項功能讓長期運作的代理更能靈活適應變化，例如動態調整權限、更新規則或響應營運狀況改變，同時保持成本效益和響應速度。

---