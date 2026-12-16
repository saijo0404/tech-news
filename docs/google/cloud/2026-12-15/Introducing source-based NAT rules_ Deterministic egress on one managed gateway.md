# Introducing source-based NAT rules

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-16
- **原文連結**: https://cloud.google.com/blog/products/networking/introducing-source-based-nat-rules/

## 核心主題
Google Cloud 正式推出基於來源的 NAT 規則（Source-based NAT rules），允許企業將內部來源 IP 範圍映射到獨立的公共 IP 或 NAT 子網，實現更精確的出站流量控制。

## 關鍵重點
- **多租戶 SaaS 場景**：可為多租戶 VPC 中的特定租戶分配獨立的靜態出站 IP，避免共用 IP 池導致的衝突問題。
- **合併與收購中的地址空間衝突**：解決合併後相同私有子網段在雲端互連或 VPN 中的衝突問題，透過來源基礎規則將不同應用映射到不同的 NAT 子網。
- **單一管理閘道**：透過單一管理閘道即可管理所有來源基礎 NAT 規則，無需額外代理 VM 實例或拆分 VPC 架構。
- **公共與私人 NAT 支援**：此功能已對公共 NAT 一般可用，私人 NAT 則處於預覽階段。
- **無代理架構**：規則直接在 Google Cloud 的 Andromeda 軟體定義網路資料平面評估，無需額外代理設備。

## 結論
透過引入來源基礎的 NAT 規則，Google Cloud 解決了企業在出站邊界識別問題上的長期痛點，使網路團隊能夠透過單一政策平面管理互聯網和混合出站流量，同時滿足安全合規邊界要求。這不僅簡化了網路架構，也提升了對多租戶環境和合併後地址空間管理的靈活性。
---
