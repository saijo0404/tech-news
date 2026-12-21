# Looker brings governed business metrics to the Data agent in ChatGPT Work

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-19
- **原文連結**: https://cloud.google.com/blog/products/business-intelligence/looker-governed-metrics-for-the-data-agent-in-chatgpt-work/

## 核心主題
Google 推出 Looker 插件，讓 ChatGPT Work 能直接連接 Looker 語義層，使團隊能以自然語言提問並從受管制的企業數據建立互動圖表和儀表板。

## 關鍵重點
- **基於 LookML 的受管制 BI**：所有查詢使用 LookML（Looker 的語義建模語言）編譯，確保指標定義一致並強制執行行級存取控制。
- **透過 MCP 路由自然語言請求**：ChatGPT Work 中的問題透過 Looker 管理的 Model Context Protocol (MCP) 伺服器路由，自動發現相關 Looker 探索並執行受管制的查詢。
- **互動圖表與繼承的存取控制**：Looker 返回受管制的查詢結果後，Data agent 直接在聊天視窗中渲染為互動圖表，並繼承現有的 Looker 使用者權限和行級存取政策。

## 結論
此插件讓業務團隊能以平實語言調查多因素指標，同時中央 BI 團隊只需在 LookML 中定義核心指標一次，即可在 ChatGPT Work 中重複使用受管制的定義，減少跨部門的不一致計算。

---