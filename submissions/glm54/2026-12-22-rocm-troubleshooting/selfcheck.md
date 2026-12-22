# 自检清单 · submissions/glm54/2026-12-22-rocm-troubleshooting

> 任务书：`briefs/2026-12-22-rocm-troubleshooting.md`（E 题 · ROCm 排障手册）
> 自检方式：本地用 `nbformat.validate` 校验 JSON 结构；8 个 code cell 全部通过 `ast.parse` 语法检查，其中 5 个（自检、工具探测、pip 一致性、MIOpen 缓存、主机内存）在无 GPU 的机器上实跑无异常；3 个依赖 `torch.cuda` 的 code cell 用桩对象模拟运行，逻辑路径走通。

- [x] **原创（非搬运）** —— 全文由投稿方自行组织与撰写；只引用了通用命令和常见报错原文（如 `hipErrorNoDevice`、`MIOpen(HIP): Info2 [find_db]`），未复制 AMD 官方文档/教程段落。
- [x] **与 AMD GPU / ROCm 相关** —— 10 个条目全部围绕 ROCm 版 PyTorch、`rocminfo`/`amd-smi`、MIOpen、HIP 编译、`/dev/kfd` 权限等 AMD 生态问题；全文不涉及 NVIDIA 教程。
- [x] **12~30 cells，code ≤ 8** —— 共 **22 个 cell**（14 markdown + 8 code）。
- [x] **不联网 / 不 pip 装包 / 不碰 torch 版本** —— code cell 只用标准库 + `torch`/`psutil`（psutil 非必需，缺了也走 `try/except`）；`subprocess` 只调用本机 `rocminfo`/`amd-smi`/`ps`，任何失败都被接住。`meta.json` 的 `deps` 为空。Markdown 里出现的 `pip install` 仅为给读者的「修复说明」，且已注明 Base 镜像内禁止执行；没有任何 code cell 执行安装、升级或重装 torch。
- [x] **没有编造实测数字** —— 文中不预填任何耗时/跑分/输出；需要真实结果的位置统一写 `{{RUN_OUTPUT}}` / `{{RUN_OUTPUT: ...}}`（共 4 处），并明确要求以读者自己运行的输出为准。
- [x] **10 条排障 + 四段式 + 末尾速查表** —— ①~⑩ 每条均按「报错原文 / 现象 → 为什么 → 怎么修 → 怎么确认修好了」四段展开，覆盖任务书建议的全部 10 个主题且各有区分度；末尾有「报错 → 原因 → 一行修复」速查表。
- [x] **中文、有注释** —— 正文全中文、术语保留英文；每个 code cell 开头有一行中文注释说明用途，关键步骤带中文行内注释。

---

**验收打磨记录（2026-12-22，主控）**
- 已在 Radeon Cloud Base 实例（wuliu 账号；ROCm 7.2.4 / torch 2.10.0+rocm7.2.4.git3d3aa833 / AMD Radeon Graphics 48 GiB）上从头 Run All：**8/8 code cell 全部通过**，真实输出已写入 `notebook.ipynb`（execution_count 1~8）。
- 4 处 `{{RUN_OUTPUT}}` 占位已替换为该实例的真实输出；⑩ 主机内存数字改为以 `MemTotal` 为准（实测 503.56 GiB，低配规格可能小得多）；⑨ 环境变量读取时机表述已修正；工具检查 cell 打印设备节点属主时兼容了 `/etc/group` 查不到 gid 的情况（原先会 KeyError）。
