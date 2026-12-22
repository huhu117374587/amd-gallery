# 自检清单 · ing_2026-12-22-torch-compile-rocm

> 交接方式：聊天窗三段式（[[PART 1/3..3/3]]，共 26 cells）；主控脚本拼装 → 静态审 → 上云实测 → 替换占位符。

## 收尾自检
- [x] 3 段完整、cell 不跨段、标记行格式正确：`[[PART 1/3]]` → `[[PART 2/3]]` → `[[PART 3/3]]`
- [x] cell 总数 24（在 18~26 之间），code cell 共 8 个（≤ 8）
- [x] 无预填实测数字，占位符只用 `{{RUN_OUTPUT: 说明}}`；batch/seq/层数属设计参数，已单独说明
- [x] 不装任何包（`deps: 无`）、不下载任何模型/数据；triton 用 torch 自带的
- [x] 有 eager / default / max-autotune 三档对照 + graph break + 动态 shape + 3 条踩坑 + 可复制模板
- [x] 全程 try/except，compile 失败时保留 eager 数据继续；每次测编译耗时前 `dynamo.reset()`
- [x] 计时用 CUDA Event + warmup + 中位数；首次调用与稳态分开统计
**下一步可以做什么**：
1. 扫 seq 长度（64/128/256/512），看 compile 的收益如何随序列长度变化
2. 加一组 bf16 autocast + compile 的对照，看两者的收益能否叠加
3. 用 `torch._inductor.config.trace` 导出生成的 Triton 源码，看融合后的 kernel 长什么样
