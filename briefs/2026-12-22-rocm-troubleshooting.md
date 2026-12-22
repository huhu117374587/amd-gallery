# 任务书 · 2026-12-22 · ROCm 排障手册（E 题）

- 任务代号（slug）：`2026-12-22-rocm-troubleshooting`
- 产出目录：`submissions/glm54/2026-12-22-rocm-troubleshooting/`
- 投稿方代号：`glm54`

---

## 一、背景

这篇 Notebook 将投稿到 **AMD Radeon Cloud「作品集」**（developer.amd.com.cn → Radeon Cloud → 作品集）。

投稿后，AMD 工程师会在名为 **「Base · 平台基础镜像」** 的环境里把整本 Notebook **从头到尾跑一遍**：
- GPU：AMD Radeon（1 张）
- ROCm 7.2.4 / Python 3.12 / PyTorch 2.10 / JupyterLab
- 运行时**只能访问平台出网白名单地址**（不能直连 huggingface 等外网）

---

## 二、本次选题

**《ROCm 排障手册：Radeon Cloud 上最常见的 10 个报错与修复》**

内容要求：
1. 开头 1 段：为什么写这份手册、面向谁。
2. 第 1 个 code cell 做**环境自检**：打印 Python 版本、`torch.__version__`、`torch.cuda.is_available()`、GPU 名称；对异常要 try/except 容错（即使环境不对也不能抛异常中断）。
3. 正文 **10 条排障条目**，每条统一四段式：
   - **报错原文 / 现象**（英文报错，加反引号）
   - **为什么**（1~2 句白话）
   - **怎么修**（可直接复制的命令或代码块）
   - **怎么确认修好了**
   建议覆盖（可微调，但要各有区分度）：
   ① `torch.cuda.is_available()` 返回 False
   ② 误装了 CPU 版 torch
   ③ 装了 vLLM 之类的包把 ROCm 版 torch 覆盖/降级
   ④ `rocminfo` / `amd-smi` 命令找不到或没权限
   ⑤ 显存 OOM 与缓存释放（`PYTORCH_CUDA_ALLOC_CONF` / `torch.cuda.empty_cache()`）
   ⑥ MIOpen 首次卷积 autotune 特别慢（缓存后变快）
   ⑦ HIP 编译找不到头文件/编译器
   ⑧ `pip install` 装到了系统 Python 而不是当前内核的解释器
   ⑨ 可见设备设置 `HIP_VISIBLE_DEVICES` / `CUDA_VISIBLE_DEVICES` 不生效
   ⑩ 55 GB 内存被占满导致进程被杀（OOM killer）
4. 末尾一张 **Markdown 速查表**：报错 → 原因 → 一行修复。
5. 全文中文，术语保留英文；可顺带一句“PyTorch 里仍然用 `torch.cuda` 访问 AMD GPU”，但不要写 NVIDIA 教程。

---

## 三、硬性规格（必须全部满足）

| 项 | 要求 |
|---|---|
| 结构 | 整篇 **12~30 个 cell**，其中 **code cell ≤ 8 个** |
| 可运行 | 每个 code cell 都必须能在上述 Base 镜像里跑通；**不联网、不 pip 安装**；`deps` 留空 |
| 禁改环境 | 不升级、不重装 `torch` / `torchvision` |
| 禁编数据 | 不得编造“实测耗时/跑分/输出”。需要真实运行结果的位置统一写占位符：`{{RUN_OUTPUT}}` 或 `{{RUN_OUTPUT: 这里写你希望打印什么}}` |
| 原创 | 不照搬 AMD 官方文档/教程原文；通用命令、报错原文可引用 |
| 字数 | 标题 ≤ 30 个汉字；简介 ≤ 60 个汉字 |

---

## 四、交付物（写到本仓库的指定目录）

目录：`submissions/glm54/2026-12-22-rocm-troubleshooting/`

### 1) `notebook.ipynb`
合法 nbformat 4 JSON（`nbformat: 4, nbformat_minor: 4`），`metadata.kernelspec = {"name": "python3", "display_name": "Python 3", "language": "python"}`。
每个 cell：`{"cell_type": "markdown"|"code", "metadata": {}, "source": [...]或"字符串", "outputs": []（code）,"execution_count": null（code）}`。

### 2) `meta.json`
```json
{
  "title": "标题",
  "summary": "一句话简介",
  "tags": ["ROCm", "Troubleshooting"],
  "image": "Base",
  "deps": [],
  "estimated_runtime": "约 1 分钟",
  "author": "glm54"
}
```

### 3) `selfcheck.md`
逐条打勾并写一句说明：
- [ ] 原创（非搬运）
- [ ] 与 AMD GPU / ROCm 相关
- [ ] 12~30 cells，code ≤ 8
- [ ] 不联网 / 不 pip 装包 / 不碰 torch 版本
- [ ] 没有编造实测数字（需要的地方用了 `{{RUN_OUTPUT}}`）
- [ ] 10 条排障 + 四段式 + 末尾速查表
- [ ] 中文、有注释

### 提交
在 `main` 分支提交（commit message 写 `Add glm54 rocm-troubleshooting submission`）。
如果你没有本仓库写权限：fork 本仓库 → 在 fork 里做同样改动 → 提 Pull Request 到 `huhu117374587/amd-gallery` 的 `main`。