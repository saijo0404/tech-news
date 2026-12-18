# Connect Gemini agents to any Oracle database with ADK, MCP, and A2UI

- **來源**: Google Cloud Blog Developers & Practitioners
- **發布日期**: 2026-12-17
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/connect-agents-to-any-oracle-database-with-adk-mcp-and-a2ui/

## 核心主題
這篇文章介紹了如何使用 Gemini 代理、Agent Development Kit (ADK)、Agent2Agent (A2A) 協議、Model Context Protocol (MCP) 選項以及 A2UI 來連接各種 Oracle 資料庫，讓企業分析師可以直接在聊天介面中查詢和更新資料庫，無需複製資料或等待資料庫升級。

## 關鍵重點
- **多資料庫代理架構**：單一 Gemini 協調器整合四個子代理（A2A 代理、資料子代理、自訂視覺化子代理、即時網路定位子代理），透過 A2A 協議和五種 MCP 選項查詢 Oracle 資料庫。
- **支援混合 Oracle 環境**：可查詢 Oracle AI Database@Google Cloud、Oracle Database 19c 在 Compute Engine VM 上的工作負載，以及 Base Database Service，無需暫停營運或遷移資料庫。
- **五種 MCP 後端選項**：針對不同生產需求提供可插拔的 MCP 伺服器選項，包括 Custom FastMCP、Google Cloud Remote MCP、MCP Toolbox for Databases、Oracle DB MCP Java Toolkit 和 Oracle ORDS HTTPS MCP，每個選項支援不同的傳輸和認證方式。
- **互動式聊天 UI**：透過 A2UI 和 MCP Apps 在 Gemini Enterprise 聊天中直接顯示互動式儀表板、KPI 卡片、圖表和表格，並提供動態表單和動作按鈕。
- **資料治理與審計**：資料庫查詢執行於最小權限應用角色下，寫入操作需要人工確認，所有變更記錄在審計表中並提供一鍵回滾功能。

## 結論
透過結合 ADK、A2A、A2UI、MCP Apps 和可插拔的 MCP 伺服器，企業可以立即將 Gemini 代理整合到現有的 Oracle 資料庫環境中，無需等待資料庫升級或建立自訂 ETL 管道。這讓企業分析師可以在單一聊天介面中完成資料查詢和受控更新，同時保持資料治理和審計追蹤。

---