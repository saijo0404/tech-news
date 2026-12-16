# Running LangGraph, Claude Agent SDK, and custom hooks with Agents CLI

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/run-langgraph-claude-agent-sdk-agents-with-agents-cli/

## 核心主題
Agents CLI 提供跨框架的統一開發體驗，支援 LangGraph、Claude Agent SDK 等多個 AI 框架，並透過擴展生態系統讓團隊能輕鬆維護不同框架的專案。

## 關鍵重點
- **多框架整合**：Agents CLI 支援 LangGraph、Claude Agent SDK、ADK 等多個 AI 框架，解決平台團隊維護不同框架的困難。
- **擴展生態系統**：提供 LangChain/LangGraph 與 Claude Agent SDK 第一方模板，支援 Cloud Run、GKE、Agent Runtime 部署，並可透過 PyPI 安裝擴展。
- **治理與評估**：原生 eval grade 命令評估追蹤，支援預部署治理檢查，並基於 A2A 協議確保跨框架一致性。
- **擴展管理**：可覆寫內建命令、新增子命令，並可設定版本控制與 SHA-256 定序以確保安全性。
- **預部署檢查**：可透過擴展在部署前執行檢查（如檢查 uv.lock 檔案存在），並可新增獨立命令（如 policy-check）。
- **安全機制**：部署命令可被擴展覆寫，但需設定 AGENTS_CLI_DISABLE_OVERRIDES=1 以避免循環呼叫；六個關鍵命令不可被覆寫以確保系統完整性。

## 結論
Agents CLI 透過統一的 CLI 介面與擴展機制，大幅降低跨框架開發門檻，並提供完善的治理與安全機制，適合大型團隊的 AI 應用開發與部署。
---
