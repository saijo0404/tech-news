# Hugging Face 推出 hf-s3ream 工具

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-11
- **原文連結**: https://huggingface.co/blog/hf-s3ream

## 核心主題
Hugging Face 推出 hf-s3ream 開源工具，用於高效從 AWS S3 複製數據到 Hugging Face Storage Bucket，解決大規模數據集遷移問題。

## 關鍵重點
- **工具功能**：支援終端機（hf CLI 擴展）和網頁（Hugging Face Space）兩種啟動方式，可分析與複製 S3 資料，支援公共與私有桶
- **性能優勢**：一次複製超過 1,000 TiB、1170 萬個文件不到 6 小時，每複製器約 1.1 GiB/s，最多支持 64 個複製器，每秒約 1,000 個文件
- **技術特點**：基於 HF Jobs 按分鐘計費，使用 Xet 存儲系統只上傳尚未存儲的數據塊，支持跳過已存在的文件（--skip-existing）
- **使用限制**：小檔案建議用 hf sync 或 rclone，作業最多 48 小時，需要 Hugging Face 帳戶有正信譽，公共來源無需 AWS 密鑰，私有來源需要
- **成本結構**：HF Jobs 按分鐘計費，AWS 費用（資料傳輸和請求費用可能最高），Hugging Face Bucket 儲存計費

## 結論
hf-s3ream 是解決大數據集（數 TB、數十萬個文件）從 S3 到 Hugging Face Bucket 遷移的理想工具，透過並行複製和 Xet 存儲系統大幅提升效率，但需注意 IAM 權限、VPC 限制和成本控制等要點。
---