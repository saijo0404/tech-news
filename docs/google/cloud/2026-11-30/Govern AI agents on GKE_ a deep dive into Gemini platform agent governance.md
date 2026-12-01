# Govern AI agents for GKE with Agent Gateway

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://cloud.google.com/blog/products/networking/govern-ai-agents-for-gke-with-agent-gateway/

## 核心主題
Google 推出 Agent Gateway 以在 GKE 上實現 AI 代理治理，解決自主代理在生產環境中的網路與安全挑戰，提供統一的治理模型。

## 關鍵重點
- **代理身份與註冊**: 每個標記的代理獲得唯一身份，自動註冊到代理註冊表中，可透過名稱而非 IP 地址制定策略。
- **三種存取類型**: 包含客戶端存取（ingress）、代理外發存取（egress）以及集群內部的東西向存取，各自擁有專屬的 Agent Gateway。
- **Model Armor 防護**: 自動篩檢提示、回應與工具載體，防止提示注入與資料洩漏等威脅。
- **基於身份的 mTLS**: 利用 GKE ambient networking 架構，透過 Pod 身份實現加密通訊，無需 Sidecar 且無需修改代理程式碼。
- **可觀測性**: 治理請求會記錄代理上下文，代理可獲得指標與追蹤資訊。

## 結論
Agent Gateway 為 GKE 上的 AI 代理提供完整的治理框架，從身份識別到策略執行，讓平台與安全團隊能使用單一治理模型管理所有代理，無論其運行位置。此功能目前處於預覽階段，並持續擴展支援範圍。
---
