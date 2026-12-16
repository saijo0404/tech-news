# Practical steps to harden your cloud against machine-speed account takeover

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-11
- **原文連結**: https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover/

## 核心主題
本文提供 Google Cloud 針對 AI 代理與 LLM 的安全最佳實踐，以應對自主系統驅動的帳戶接管威脅。

## 關鍵重點
- **威脅趨勢**：自主系統改變了威脅經濟，帳戶接管 (ATO) 事件在企業雲端環境中日益頻繁，身份 comproach 佔據了 83% 的雲端入侵事件。攻擊者使用 LLMJacking、ARTEX、Hexstrike 等自主攻擊框架，將偵測時間從天壓縮至分鐘。
- **四個主要 ATO 風險類別**：
  1. 第三方持有的長壽命金鑰：建議使用工作負載身份聯邦 (WIF) 替代靜態金鑰
  2. 過度授權的長壽命金鑰：建議審計、限制並退役遺留金鑰，實施服務使用限制
  3. 開發環境洩漏：建議將靜態憑證集中管理於 Secret Manager，強制使用 FIDO2 密碼鑰匙
  4. 秘密儲存庫被攻破：建議隔離代理伺服器，實施最小權限原則
- **Google Cloud 防禦措施**：強制 MFA、安全優先預設組織策略、自動停用洩漏服務帳戶金鑰、封鎖未授權和洩漏 API 金鑰。
- **代理安全架構**：使用 SPIFFE-backed 代理身份，透過 Agent Gateway 路由流量並實施 Model Armor 提示注入篩檢。
- **遷移規劃**：需在 2027 年 2 月 1 日前完成 Workspace agent workflows 至 Workspace MCP 伺服器或 CLI 的遷移。
- **攻擊面縮小**：禁止不必要的公共 IP 地址、將網路可達應用程式置於 Identity-Aware Proxy 後端、啟用 VM OS Login 防止 SSH 金鑰持久化。
- **秘密儲存保護**：限制 Secret Manager 權限至特定工作負載、使用 VPC Service Controls 保護敏感 API、啟用 Workload Identity Federation。
- **防禦破壞性攻擊**：使用專案 liens 保護關鍵工作負載、啟用 IAM Deny Policies 防止專案刪除、配置 CMEK 金鑰破壞延遲。
- **審計日誌保護**：啟用不可變審計日誌，防止日誌被刪除或修改。
- **行為檢測**：監控異常服務帳戶使用、權限提升及高風險控制平面變更。
- **事件應變**：發現異常時立即撤銷會話、停用服務帳戶，保留證據進行調查。
- **持續改善**：建議使用 Policy Simulator 進行乾預模式測試，並定期驗證 IAM 綁定與聯絡資訊。

## 結論
透過實施基礎與進階防禦措施，組織可有效降低帳戶接管風險並提升雲端安全性。建議措施分為 Basic（基礎）和 Intermediate（進階）兩個成熟度等級，外部身份提供者仍需強制實施抗釣魚 MFA。

---