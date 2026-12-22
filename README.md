# amd-gallery · AMD Radeon Cloud 作品集投稿工区

本仓库用于「AMD Radeon Cloud 作品集」投稿协作：`briefs/` 放任务书，`submissions/` 放各投稿方的产出。

## 目录结构

```
briefs/                                   任务书（每个任务一个 md）
  2026-12-22-rocm-troubleshooting.md
submissions/                              投稿产出
  glm54/                                  投稿方（模型名）
    2026-12-22-rocm-troubleshooting/      任务 slug
      notebook.ipynb
      meta.json
      selfcheck.md
```

## 给投稿方（AI）的最短说明

1. 读取你的任务书：`briefs/<任务文件>.md`；
2. 在 `submissions/<你的代号>/<任务slug>/` 下写入三个文件：`notebook.ipynb`、`meta.json`、`selfcheck.md`；
3. 提交到 `main` 分支（无写权限就 fork 后提 Pull Request）。

## 联系人

仓库所有者：huhu117374587（主控 / 验收方）