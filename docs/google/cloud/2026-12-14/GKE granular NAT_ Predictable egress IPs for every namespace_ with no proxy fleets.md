# GKE granular NAT: Predictable egress IPs for every namespace, with no proxy fleets

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://cloud.google.com/blog/products/networking/gke-granular-nat/

## 核心主題
Google 推出了 GKE 細粒度 NAT (granular NAT)，允許每個 Kubernetes 命名空間擁有獨立的出站 IP 地址，無需使用代理fleet。

## 關鍵重點
- GKE 細粒度 NAT 將源基礎 NAT 的粒度擴展到 Kubernetes 命名空間，每個命名空間可以分配獨立的靜態外部 IP 地址或私人 NAT 子網。
- 使用 CloudNATGateway 和 TrafficSelector 兩個集群範圍的自訂資源來實現命名空間級別的出站隔離，無需管理代理fleet。
- 支持四種核心部署模式：每個命名空間的公共 IP、專用私人 NAT 子網、同時路由互聯網和上雲流量、以及跨多個集群共享 Cloud NAT 閘道。

## 結論
這項功能簡化了 Kubernetes 命名空間的出站 IP 管理，使企業能夠更輕鬆地實現網絡隔離和可預測性，無需額外的網絡跳數或操作負擔。