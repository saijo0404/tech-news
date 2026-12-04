# Combine Tile Code and SIMT Library Calls in One Kernel with NVIDIA CUDA Tile

- **來源**: developer.nvidia.com
- **發布日期**: 2026-12-03
- **原文連結**: https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/

## 核心主題
CUDA 13.5 引入 Tile/SIMT 互操作性，允許 tile kernels 直接呼叫 NVIDIA SIMT 庫（如 cuFFTDx、cuBLASDx、NVSHMEM）的設備函數，避免透過 global memory 的中介資料交換，大幅提升 GPU 計算效能。

## 關鍵重點
- **混合庫整合**：結合 Warp、CUDA tile 與 nvmath.tile 等庫，避免中間 covariance 陣列寫入記憶體
- **編譯機制**：編譯器使用 tilelib 檔案（如 MathDx Tile 0.5.0、NVSHMEM 3.9.0、NVIDIA Warp 1.20.0）根據 tile 形狀、資料類型和目標 GPU 選擇最佳實現
- **程式語言支援**：Python 透過 nvmath.tile 模組或 foreign_call 呼叫；C++ 包含 Tile 頭檔，從 __tile_global__ kernels 呼叫
- **性能提升**：表面重建融合 cuTile Python、Warp 和 MathDx 於單一 kernel，執行時間減少 1.5x-2.8x；Cholesky factorization 加速 2.8 倍、Surface queries 加速 1.5 倍
- **開發者建議**：使用 `--tile-preview simt` 參數啟用 CUDA 13.5 預覽功能；注意 API 可能在 CUDA 更新中變動，建議使用對應版本的庫

## 結論
透過 CUDA 13.5 的 Tile/SIMT 互操作性預覽功能，開發者可以將 tile 程式碼與 SIMT 庫函數整合在單一 kernel 中執行，大幅減少記憶體交換次數並提升計算效能。這項技術特別適合大型科學計算、分子動力學和湍流模擬等需要大量並行運算的場景。建議開發者使用 `--tile-preview simt` 參數啟用此功能，並注意 API 可能隨 CUDA 更新變動。

---