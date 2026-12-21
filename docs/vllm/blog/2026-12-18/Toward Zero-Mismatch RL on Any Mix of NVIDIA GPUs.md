# Toward Zero-Mismatch RL on Any Mix of NVIDIA GPUs

- **來源**: vllm.ai
- **發布日期**: 2026-12-18
- **原文連結**: https://vllm.ai/blog/2026-12-18-zero-mismatch-gb200-h200-deepseek-v41

## 核心主題
vLLM 驗證在混合 NVIDIA GPU 架構（H200 與 GB200）上實現強化學習的零誤差比對一致性，使用 552B DeepSeek-V4.1-Flash 檢查點。

## 關鍵重點
- **Tensor Core 相容性**：8 款 GPU 架構 (SM75-120) 遵循 (G,F) 固定點模型，相同 (G,F) 參數可實現 bit-for-bit 一致
- **Route A（統一協議）**：0 bit diff 達成，但服務成本增加 50.7%-147.9%
- **Route B（軟體模擬）**：速度較慢，不適合訓練
- **同世代不同 SKU**：H20-3e 與 H200 相容性良好，需鎖定 build/mode/backend
- **跨集群權重同步**：sparse_disk/2 實現 6.33 倍壓縮率，8/8 EP 零 SHA 不匹配
- **性能差異**：H200 比 GB200 快 10-15%（如 pr=64 時 30.55ms vs 49.23ms），8K→1K 吞吐量：H200 3,849.2 tok/s vs GB200 1,391.6 tok/s
- **跨架構比對通過**：確認 H200 與 GB200 在選定算數路徑上完全一致，1-ULP 差距來自量化後產生，非硬體差異

## 結論
vLLM 成功實現跨世代 GPU 架構的零誤差 RL 訓練，但需接受服務成本增加。建議採用 Route A 統一協議並鎖定編譯器旗標（--fmad=false），使用 Zstd 壓縮 delta 權重，排除未變更張量。跨架構比對驗證通過，確認 H200 與 GB200 在選定算數路徑上完全一致。

---