# Ground Agents in Business Context with NVIDIA Auto-Ontology

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/

## 核心主題
NVIDIA Auto-Ontology 透過本體（ontology）為分析型 AI 代理提供可重用的業務上下文，將業務概念與底層數據進行映射，並提供四套開源工具集來構建、回答、評估和交換業務定義。

## 關鍵重點
- **Build 工具集**：從資料庫元數據自動生成本體草稿，供專家審查和認證，建立業務概念與數據表欄位的映射關係。
- **Answer 工具集**：透過 MCP 或 REST API 將本體上下文提供給代理，使其能生成並執行 SQL，同時返回答案及執行步驟。
- **Evaluate 工具集**：比較使用本體上下文與僅使用資料庫架構的代理答案準確性，在 BIRD-Interact 和 BEAVER benchmarks 上分別排名第 2 和第 1。
- **Exchange 工具集**：透過 Apache Ossie 交換本體定義，使團隊能在不同平台間重用水義模型。

## 結論
NVIDIA Auto-Ontology 解決了 AI 代理在理解業務定義上的歧義問題，透過本體提供可重用的業務上下文，並提供完整的工具鏈來構建、驗證和共享業務定義，使代理能更準確地回答業務問題。
---