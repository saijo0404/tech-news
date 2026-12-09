# Run Global Kilometer-Scale Weather Simulations with 50x More Energy Efficiency

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-08
- **原文連結**: https://developer.nvidia.com/blog/run-global-kilometer-scale-weather-simulations-with-50x-more-energy-efficiency/

## 核心主題
STRATA 是 NVIDIA 開發的自回歸 3D AI 模擬器，將記憶體受限的物理模擬轉換為計算密集矩陣乘法，實現比傳統 SCREAM 模型高 50 倍的能量效率，並能維持真實公里級天氣結構。

## 關鍵重點
- **技術架構**：在 4.9 km 網格上運行，10 分鐘時間步長，使用 512 張 NVIDIA H100 GPU，將記憶體受限計算轉換為計算密集矩陣乘法
- **能量效率提升**：比 SCREAM 物理模型能量效率高出 50 倍以上，使用 512 張 H100 GPU 可達 741 個模擬天/天
- **訓練方法創新**：使用 17 天 SCREAM 輸出訓練，透過 tile-based 方法避免記憶體限制，將全球狀態分割成局部區塊
- **模擬能力**：能維持真實公里級結構，包括熱帶氣旋、海洋層積雲、中緯度前鋒等，但大尺度天氣模式在一天模擬中會漂移
- **應用場景**：適合日常科學工作，比傳統物理模擬更易調用，可從 ERA5 或 HRES 分析資料運行模擬
- **開源與可獲取性**：代碼、模型權重和訓練數據全部開源，可從 NVlabs/STRATA GitHub 倉庫獲取

## 結論
STRATA 展示了 AI 在氣象預測中的巨大潛力，將全球公里級天氣模擬的能量效率提升 50 倍以上，但能否成為可靠的預測模型仍是開放研究問題。此技術為日常科學工作提供了更便捷的替代方案，但仍有驗證其可靠性的工作待完成。

---