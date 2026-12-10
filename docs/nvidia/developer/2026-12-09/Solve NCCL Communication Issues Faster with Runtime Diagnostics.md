# Solve NCCL Communication Issues Faster with Runtime Diagnostics

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-09
- **原文連結**: https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/

## 核心主題
NCCL 2.32 新增運行時診斷功能，包含主動診斷與 RAS 診斷兩種模式，可幫助快速識別和解決 NCCL 通信問題。

## 關鍵重點
- **主動診斷 (Active Diagnostics)**：設定 NCCL_RUN_DIAGNOSTICS=1 於啟動時啟用，在通信器初始化時同步執行，新增 ib_write_bw 頻寬驗證功能，用於檢測特定節點問題如繁忙網卡競爭。
- **RAS 診斷 (RAS Diagnostics)**：默認已啟用，可透過 ncclras -D 命令查詢，異步執行不影響數據路徑，用於比對所有節點配置一致性，新增 PCIe 配置檢查、GPU Xid/NVSwitch SXid 收集等。
- **NCCL 配置漂移問題**：64個rank中部分節點NCCL設定不一致導致作業慢30%，解決方案包括重新映像節點後複製正確配置文件並重新啟動job。
- **診斷工具建議**：升級至NCCL 2.32以上，設置NCCL_RUN_DIAGNOSTICS=1進行主動診斷，或運行ncclras -D檢查配置。

## 結論
通過升級NCCL版本並啟用運行時診斷功能，可以更早發現並解決通信問題，避免訓練任務因隱含的節點問題而失敗或效率低下。建議在啟動時設定NCCL_RUN_DIAGNOSTICS=1啟用主動診斷，並在運行中透過ncclras -D查詢RAS診斷。

---