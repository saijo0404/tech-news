# GKE granular NAT: Predictable egress IPs for every namespace, with no proxy fleets

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://cloud.google.com/blog/products/networking/gke-granular-nat/

## 核心主題
Google Cloud 推出 GKE 細粒度 NAT（Granular NAT）功能，讓每個 Kubernetes 命名空間都能獲得可預測的出站 IP 地址，無需維護額外的代理fleet。

## 關鍵重點
- **問題背景**：傳統節點級 NAT 將同一節點上的所有 Pod 映射到單一共享 IP，導致不同命名空間的流量無法被上游防火牆區分。
- **解決方案**：GKE 細粒度 NAT 將 NAT 粒度擴展到 Kubernetes 命名空間層級，每個命名空間可分配獨立的靜態外部 IP 或私有 NAT 子網。
- **實現方式**：透過原生 Kubernetes 自訂資源（CloudNATGateway 和 TrafficSelector）配置，無需管理代理fleet或手動排除 CIDR。
- **四大應用場景**：
  1. 為不同命名空間分配獨立的靜態公共 IP，滿足外部合作夥伴防火牆要求
  2. 為混合網絡分配專屬私有 NAT 子網，避免 IP 耗盡或 CIDR 重疊
  3. 同一命名空間同時路由互聯網流量和上雲流量
  4. 多個集群共享同一個 Cloud NAT 閘道，確保跨集群的一致性出站 IP

## 結論
GKE 細粒度 NAT 透過原生 Kubernetes 資源實現命名級別出站 IP 隔離，解決了傳統方案需要額外代理fleet的複雜性，簡化了雲端遷移過程，並為混合環境提供了更靈活的網絡管理方案。
---
