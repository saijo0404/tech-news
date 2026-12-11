# Develop NVIDIA OptiX Applications Faster with MockOptix

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-10
- **原文連結**: https://developer.nvidia.com/blog/develop-nvidia-optix-applications-faster-with-mockoptix/

## 核心主題
本文介紹如何使用 NVIDIA OptiX Toolkit 提供的 MockOptix 工具，透過單元測試加速 OptiX 應用開發，無需實際執行 GPU 工作即可驗證 API 調用。

## 關鍵重點
- **MockOptix 框架**：基於 Google Mock 的測試框架，可截獲 OptiX API 調用進行單元測試，避免 GPU 執行。
- **特徵化測試**：在重構前記錄 OptiX API 互動模式，確保重構後行為不變。
- **測試驅動開發（TDD）**：使用紅/綠/重構循環開發新功能，嚴格驗證 OptiX API 使用。
- **錯誤注入測試**：模擬 OptiX API 錯誤，系統性測試錯誤處理路徑。
- **命名匹配器**：提供易讀的命名匹配器（如 isGAS、isIAS），隱藏複雜的指針遍歷和記憶體複製細節。

## 結論
透過 MockOptix 的嚴格單元測試，開發者可以更安全、快速地開發和重構 NVIDIA OptiX 應用，特別適合 AI 輔助編碼場景。建議從 OptiX Toolkit 的 DemandPbrtScene 測試範例開始學習。

---