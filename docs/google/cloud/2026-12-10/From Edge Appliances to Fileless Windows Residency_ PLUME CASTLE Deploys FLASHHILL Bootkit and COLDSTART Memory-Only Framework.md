# From Edge Appliances to Fileless Windows Residency_ PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-10
- **原文連結**: https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework/

## 核心主題
Google Threat Intelligence Group 揭露 PLUME CASTLE 攻擊集群使用 FLASHHILL 後門與 COLDSTART 記憶體駐留框架，針對北美及歐洲電信、航空航天組織的 NetScaler 與 SharePoint 環境發動間諜活動。

## 關鍵重點
- **PLUME CASTLE 攻擊手法**：利用零日漏洞 CVE-2026-56164 繞過補丁，透過 NetScaler 與 SharePoint 入侵，並使用 COLDSTART 記憶體-only 框架進行橫向移動
- **主要惡意軟體家族**：FLASHHILL（NetScaler 啟動套件）、SMOKEHILL（tar 偽裝）、WINDHILL（Apache 後門）、PEATWIRE/FLOATWIRE（金鑰竊取器）、COLDSTART（9 核心 30 插件記憶體後攻框架）
- **防禦建議**：標準補丁或重啟無法清除威脅，需部署記憶體監控工具與反反偵測技術，並針對記憶體內執行進行監控

## 結論
此報告強調記憶體駐留型攻擊的威脅，建議組織部署記憶體監控工具、啟用 AMSI、保留記憶體快照，並針對 NetScaler、SharePoint 與 IIS 等關鍵系統進行強化防護。

---

檔案已成功儲存至指定路徑。