# 自检清单 · submissions/glm54/2026-12-22-lora-tool-calling

> 交接方式：聊天窗三段式（[[PART 1/3..3/3]]，共 21 cells）；主控脚本拼装 → 静态审 → 上云实测 → 替换占位符。

## 收尾自检
- [x] 原创、非搬运：数据手写、代码自写、结论来自本机实测
- [x] 3 段完整、cell 不跨段、标记行格式正确：`[[PART 1/3]]` → `[[PART 2/3]]` → `[[PART 3/3]]`
- [x] cell 总数 21（在 18~26 之间），code cell 共 8 个（≤ 8）
- [x] 无预填实测数字，占位符只用 `{{RUN_OUTPUT: 说明}}`
- [x] 不碰 torch / torchvision / torchaudio 版本，`%pip` 列表里只有 `modelscope peft`
- [x] 仅联网 ModelScope 下载模型 + pip 安装 modelscope / peft
- [x] 全中文写作，每个 code cell 首行是中文注释
- [x] 有对照数据：zero-shot vs LoRA、batch size 1 vs 4、loss 首末对比
- [x] 有踩坑清单 3 条 + 可复制复用模板
**下一步可以做什么**：
1. 把 `RAW` 换成你自己的工具集，跑一遍看 exact-match 能到多少
2. 加一组 `r=4` vs `r=16` 的对照，验证「小数据下 rank 不是瓶颈」这个判断
3. 把 adapter 用 `merge_and_unload()` 合并回基座，测一下推理延迟的变化
