# Run Low-Latency Quantum Workloads on NVIDIA Groq 3 LPX

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-02
- **原文連結**: https://developer.nvidia.com/blog/run-low-latency-quantum-workloads-on-nvidia-groq-3-lpx/

## 核心主題
NVIDIA Groq 3 LPX 是一種專為低延遲量子錯誤校正（QEC）解碼設計的架級系統，利用其確定性架構實現微秒級延遲，為容錯量子計算提供新的解決方案。

## 關鍵重點
- **系統架構**：LPX 包含 256 個 Groq 3 LPU，每個計算托盤有 16 個 LPU，提供 8GB 片上 SRAM，支援多窗口解碼
- **執行模型**：LPU 採用編譯時固定日程、扁平記憶體階層、無亂序執行，實現可預測的微秒級延遲
- **解碼性能**：TCBP+UF 和相關 X+Z Relay-BP 解碼器在表面代碼和雙變量自行車代碼上，邏輯錯誤率與或優於 CPU/GPU/FPGA 方案
- **速度優勢**：比 CPU 解碼快 21 倍、比 GPU 快 343 倍、比 FPGA 快 114 倍（每迭代快 14 倍）

## 結論
NVIDIA Groq 3 LPX 展示了語言處理單元（LPU）在量子錯誤校正解碼上的巨大潛力，其確定性架構和微秒級延遲特性為容錯量子計算提供了新的技術路徑，特別適合那些可在編譯時確定圖形結構和運算序列的工作負載。

---