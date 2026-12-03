# How Confidential Agents can help you achieve continuous compliance

- **來源**: Google Cloud Blog Security & Identity
- **發布日期**: 2026-12-03
- **原文連結**: https://cloud.google.com/blog/products/identity-security/how-confidential-agents-can-help-you-achieve-continuous-compliance/

## 核心主題
這篇文章介紹了 Google Cloud 如何利用 Confidential Agents（保密代理）和硬件信任執行環境（TEEs）來實現持續合規，並開源了參考實現 "agentic compliance bridge"。

## 關鍵重點
- 使用硬件強制信任執行環境 (TEEs) 和可驗證模型上下文協議 (MCP) 架構來保護敏感數據，防止數據洩漏
- 開源的 agentic compliance bridge 框架支持 GDPR 和 EU AI Act 等法規合規，提供持續的合規審計
- 三個核心組件：Local agent（本地代理）、Compliance bridge（合規橋）、Trusted anonymization tool（可信匿名化工具）
- 提供硬件驗證的審計軌跡，支持 GDPR 數據保護和 EU AI Act 數據治理要求
- 人類監督和控制的必要性，可隨時終止會話並部署更新版本

## 結論
通過將合規治理建立在硬件強制 TEEs 上並開源 orchestration primitives，公司可以民主化合規要求，使合規成為業務加速器，實現快速、成本效益的部署。

---