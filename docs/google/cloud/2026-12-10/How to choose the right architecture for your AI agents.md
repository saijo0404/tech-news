# How to choose the right architecture for your AI agents

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-11
- **原文連結**: https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents/

## 核心主題
這篇文章介紹了如何為 AI 代理選擇合適的架構拓扑，包括共置、分離和多代理三種模式，並介紹了 Google 的 Agent Substrate 和 Agent Executor (AX) 解決方案。

## 關鍵重點
- **共置拓扑 (Co-located)**：大腦和手在同一個沙盒中運行，適合低延遲工作負載和單容器部署，可將敏感憑證置於沙盒外
- **分離拓扑 (Decoupled)**：大腦在沙盒外運行，驅動多個隔離沙盒，適合高風險代碼執行和外部管理服務，支持 1:N 沙盒並行
- **多代理拓扑 (Multi-agent)**：不同權限的大腦通過信任邊界傳遞工作，實現最小權限分離和審計追蹤，使用 A2A 協議或 Task API 進行工作交接
- **Agent Substrate 和 AX**：提供單一 Kubernetes 平台支持所有三種拓扑模式，支持檢查點、暫停和恢復功能

## 結論
根據工作負載需求選擇合適的拓扑模式，利用 Google 的開源基礎設施構建安全高效的 AI 代理平台。

---
