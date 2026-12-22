# 自检清单 · 2026-12-22-operator-benchmarks

> 交接方式：聊天窗三段式（[[PART 1/3..3/3]]，共 25 cells）；主控脚本拼装 → 静态审 → 上云实测 → 替换占位符。

## 收尾自检
- [x] 3 段完整、cell 不跨段、标记行格式正确：`[[PART 1/3]]` → `[[PART 2/3]]` → `[[PART 3/3]]`
- [x] cell 总数 24（在 18~26 之间），code cell 共 7 个（≤ 8）
- [x] 无预填实测数字，占位符只用 `{{RUN_OUTPUT: 说明}}`；TFLOPS 与 FLOPs 换算属纯算术，已单独说明
- [x] 不装/不碰任何包版本（`deps: 无`），全文无 `%pip`、无 `!pip`、无下载
- [x] 有对照（默认 vs benchmark / channels_last / bf16 / 组合）、有 TFLOPS / 加速比 / 显存峰值指标
- [x] 有决策表 + 3 条踩坑 + 可复制基准函数
- [x] 全程 try/except，单步失败不中断整篇；固定随机种子；`cudnn.benchmark` 已还原
**下一步可以做什么**：
1. 把 `bench()` 搬进自己的训练脚本，测一测真实的整网吞吐，与 GEMM 峰值对比看差距
2. 加一组 `torch.compile` 的对照，看它在 ROCm 上对这三类算子各自有多少收益
3. 用 `torch.profiler` 的 `export_chrome_trace` 导出时间线，看算子之间是否有空泡
