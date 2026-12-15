# Practical steps to harden your cloud against machine-speed account takeover

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-11
- **原文連結**: https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover/

## 核心主題
Google Cloud 提供針對機器速度帳戶接管(Auto-Driven Takeover, ATO)攻擊的安全強化建議與最佳實踐，涵蓋身份驗證、權限管理、秘密保護及事件回應等關鍵領域。

## 關鍵重點
- **強化基礎防護**：使用工作負載身份聯結(WIF)取代靜態金鑰，強制90天金鑰到期，限制IAM權限，並追蹤金鑰交換；審計並退役遺留金鑰，實施預算控制。
- **代理安全架構**：使用SPIFFE-backed代理身份，透過Agent Gateway路由流量並實施Model Armor提示注入篩檢；需在2027年2月1日前完成Workspace agent workflows遷移。
- **攻擊面縮減**：禁止不必要的外部IP地址，將網路可視化應用置於Identity-Aware Proxy後端，啟用VM的OS Login防止SSH金鑰持久化。
- **秘密保護**：將秘密集中管理於Secret Manager，強制使用FIDO2密碼鑰匙，管理影子帳戶；限制Secret Manager權限至特定工作負載，啟用Workload Identity Federation。
- **破壞性攻擊防禦**：使用Project Liens保護關鍵工作負載，啟用IAM Deny Policies防止未經授權刪除，配置CMEK金鑰破壞延遲。
- **審計可視化**：啟用Data Access審計記錄，包括Cloud Audit Logs與Workspace管理員審計記錄。
- **行為檢測**：監控異常活動、服務帳戶使用、金鑰洩漏及異常費用。
- **事件回應**：發現異常時應立即撤銷會話、停用服務帳戶，並保留證據進行調查。

## 結論
透過強化基礎防護、實施多層防護措施、保持環境可視性，並優先處理影響面最大的風險領域，可有效降低帳戶接管風險。建議立即審視現有金鑰管理策略，並規劃2027年2月前的遷移時程。

---