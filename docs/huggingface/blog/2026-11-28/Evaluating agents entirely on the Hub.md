# Evaluating agents entirely on the Hub

- **來源**: Hugging Face Blog
- **發布日期**: 2026-11-28
- **原文連結**: https://huggingface.co/blog/agent-evals-on-the-hub

## 核心主題
本文介紹了如何在 Hugging Face Hub 上完全評估 AI 代理，無需本地設備，並測試了多個模型在不同框架下的表現。

## 關鍵重點
- **評估架構**：使用 Harbor 框架和 HF Jobs 沙盒，所有組件（任務、模型、評估框架）均在 Hub 上運行
- **測試模型**：評估了六個開放模型（Hy4、Inkling-2-Small、GLM-5.3-Flash、GLM-5.3、Inkling-2-Mini、Hy4-Flash）
- **評估基準**：使用 Google 的 Physical-Engineering's Last Exam (PLE) 基準，包含 29 個任務，每個任務有 3 次嘗試
- **兩種代理框架**：Terminus-2（最小化框架，無圖像輸入，150 輪限制）和 Codex（更複雜框架，支持圖像，無輪次限制）
- **關鍵發現**：Hy4 在 Terminus-2 上得分最高（0.349），不同框架會導致顯著不同的結果（GLM-5.3-Flash 在 Terminus-2 上得分是 Codex 的 1.8 倍）
- **成本分析**：每次運行成本約 $7-$220，GLM-5.3-Flash 每次約 $47-$60；orchestrator jobs 總共運行 17 小時，費用$0.17
- **模型成本比較**：terminus-2: $85, GLM-5.3: $201, Inkling-2-Small: $41, Hy4-flash: $7, Codex 成本最高
- **技術限制**：terminus-2 無圖片輸入和 MCP 客戶端，Codex 因圖片大小限制提前終止
- **錯誤與重試**：terminus-2: 7 次失敗，Codex: 10 次失敗；重試策略僅重試 grader，非 agent
- **快取優化**：terminus-2 和 Codex 的快取命中率分別為 96% 和 99%，可大幅降低成本

## 結論
Hugging Face Hub 提供了完整的 AI 代理評估解決方案，無需本地設備即可運行所有組件。雖然不同模型和框架的成本差異顯著，但快取機制可有效降低推理成本。未來計劃將進一步整合功能至 Hugging Face 基礎設施，移除 adapter 並支援更多 benchmark。

---