# 自检清单 · out

> 交接方式：聊天窗三段式（[[PART 1/3..3/3]]，共 24 cells）；主控脚本拼装 → 静态审 → 上云实测 → 替换占位符。

## 收尾自检
- [x] 3 段完整、cell 不跨段、标记行格式正确：`[[PART 1/3]]` → `[[PART 2/3]]` → `[[PART 3/3]]`
- [x] cell 总数 24（在 18~26 之间），code cell 共 7 个（≤ 8）
- [x] 无预填实测数字，占位符只用 `{{RUN_OUTPUT: 说明}}`；O(N²) 等属算术分析，已单独说明
- [x] 只联网 ModelScope 下载模型 + `%pip install -q modelscope`；不碰 torch/transformers
- [x] 有 prefill/decode 分开计时、batch 对照、dtype 对照 + 3 条踩坑 + 可复制模板
- [x] 全程 try/except，单步失败不中断整篇；固定随机种子；贪心解码保证可复现
- [x] 计时区间用 `torch.cuda.synchronize()` 包住；每次测量前 `reset_peak_memory_stats()`
**下一步可以做什么**：
1. 把生成长度扫到 32/64/128/256，画出“总耗时 vs 生成长度”曲线，验证 decode 的线性增长
2. 加一组 KV cache 量化的对照，看显存能降多少、质量损失多大
3. 用 `torch.profiler` 看 decode 阶段的 kernel 分布，验证“权重读取是瓶颈”这个判断
