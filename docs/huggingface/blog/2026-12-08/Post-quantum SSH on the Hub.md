# Post-quantum SSH on the Hub

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-09
- **原文連結**: https://huggingface.co/blog/ssh-post-quantum

## 核心主題
Hugging Face Hub 更新 SSH 服務以支援後量子加密，需要使用者更新 SSH 金鑰以應對量子電腦威脅。

## 關鍵重點
- 新增 ML-KEM-768 和 X25519 後量子金鑰支援，移除 RSA SHA-1 和 DSA 金鑰
- 需要更新 ~/.ssh/known_hosts 並使用 OpenSSH 10.6 或更高版本
- 生成新金鑰：ssh-keygen -t mldsa44-ed25519
- 後量子鍵為可選，已協商即受保護，無需生成新鍵（僅伺服器端鍵更新）

## 結論
Hugging Face 正在進行加密遷移以應對量子電腦威脅，使用者需要更新 SSH 設定以確保安全性。
---