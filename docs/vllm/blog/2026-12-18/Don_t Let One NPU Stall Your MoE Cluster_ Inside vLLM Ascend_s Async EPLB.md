# Don't Let One NPU Stall Your MoE Cluster: Inside vLLM Ascend's Async EPLB

- **來源**: vLLM Blog
- **發布日期**: 2026-12-18
- **原文連結**: https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb

## 核心主題
vLLM Ascend 實現了異步專家平行負載平衡器 (EPLB)，解決 MoE 模型在多個 NPU 上服務時因單一 NPU 延遲而影響整體性能的問題。

## 關鍵重點
- **純異步三平面架構**：將規劃、移動和推理解耦，實現層級間異步提交，前台推理不會因傳輸而暫停
- **STAIR 策略**：基於統計和時間感知的增量重排策略，考慮時間變異性和協同係數，避免共振熱點
- **HIXL 一側傳輸**：使用原生 FRACTAL_NZ 格式，避免格式轉換和 CPU 緩存，實現零 CPU 複製的一側讀取
- **ACL 圖安全與融合**：將閘控和 EPLB 映射算子融合，減少延遲，Atlas A3 上延遲降低 37%-80.7%
- **支援多種量化格式和硬體世代**：支援 A2/A3/A5 硬體，支援 BF16/FP16/W8A8/W4A8 等主流量化格式

## 結論
EPLB 在 vLLM Ascend 中帶來了基於協方差的排程、一側 NPU 傳輸、圖安全融合算子、格式保留的 FRACTAL_NZ 移動，以及針對 Ascend 硬體量身定做的動態到靜態生產工作流。在 8x A5 節點上測試，總吞吐量提升 7.5%，TTFT P90 降低 7.8%，驗證了 EPLB 不僅改善性能且不會影響前台推理響應。

---

最後，將完整的摘要結果直接儲存為檔案：/yijun/Project/tool_calling/skills/news-weekly-summarizer/tech-news/docs/vllm/blog/2026-12-18/Don_t Let One NPU Stall Your MoE Cluster_ Inside vLLM Ascend_s Async EPLB.md