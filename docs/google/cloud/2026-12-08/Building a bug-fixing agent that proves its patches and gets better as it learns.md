# Building a bug-fixing agent that proves its patches and gets better as it learns

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-09
- **原文連結**: https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale/

## 核心主題
Google AI & Infrastructure 團隊開發了 BugFixAgent，利用 Gemini 模型將安全漏洞、Sanitizer 崩潰和生產環境崩潰報告轉化為經過測試、可審查的程式碼變更，並透過持續迭代大幅提升修復成功率。

## 關鍵重點
- **雙向單元測試驗證**：BugFixAgent 透過雙向單元測試（正向檢查修復後程式碼，反向檢查移除修復後測試是否仍失敗）確保每個修復都真正解決問題，避免虛假通過。
- **結構化知識庫學習**：系統維護按錯誤類別和缺陷模式索引的結構化知識庫，自動從過往運行中學習，將類似問題的解決時間從 17 分鐘 9 次提交減少到 5 分鐘內 1 次提交。
- **倉庫綁定機制**：團隊可透過簡短的 Markdown 規則檔案（通常低於 1,500 字）提供本地化規則，確保修復符合團隊特定標準，如功能旗標部署、邊界檢查和兄弟實作同步。

## 結論
BugFixAgent 的成功證明，將模型推理與可驗證的軟體工程防護措施結合，是將自動化修復從實驗原型轉化為日常工程工作流的关键。透過雙向測試驗證、結構化學習和本地規則綁定，自動化修復不僅提升速度，更確保修復品質。

---

此摘要已儲存至指定檔案路徑。
