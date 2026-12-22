# 自检清单 · ing_2026-12-22-embedding-lora-retrieval

> 交接方式：聊天窗三段式（[[PART 1/3..3/3]]，共 24 cells）；主控脚本拼装 → 静态审 → 上云实测 → 替换占位符。

## 收尾自检
- [x] 3 段完整、cell 不跨段、标记行格式正确：`[[PART 1/3]]` → `[[PART 2/3]]` → `[[PART 3/3]]`
- [x] cell 总数 24（在 18~26 之间），code cell 共 7 个（≤ 8）
- [x] 无预填实测数字，占位符只用 `{{RUN_OUTPUT: 说明}}`；步数/batch/温度属设计参数，已单独说明
- [x] 只装 modelscope、transformers、peft（不带版本号，不升级已有包），不碰 torch/numpy
- [x] 只下载 Qwen/Qwen3-Embedding-0.6B，其余全部离线
- [x] 有 baseline 与微调后 Recall@1/@3/MRR 对照 + 一组消融 + 3 条踩坑 + 可复制模板
- [x] 全程 try/except，单步失败不中断整篇；固定随机种子；训练用 train 模式、评估用 eval 模式
- [x] encode 内置自检：打印向量模长，确认 normalize 生效
**下一步可以做什么**：
1. 加一组 **hard negative** 对照：用当前模型检索出 top-5 中非正确的文档作为负样本
2. 扫温度（0.02 / 0.05 / 0.1 / 0.2），画出“温度 vs Recall”曲线
3. 把语料扩到 200 条，观察 baseline 是否下降、微调收益是否变大
