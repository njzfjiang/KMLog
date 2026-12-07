# WORKLOG

> append-only 操作流水（dsh-light-memory 维护）。一段 = 一轮任务，历史段永不修改。

## 2026-12-07 15:03

初始化 dsh-light-memory 并修好公式渲染（2026-12-07）。

- 插件由猫猫在 UI 里装好；确认落地文件：`~/.dsh/memory/{USER,CONVENTION}.md`、仓库根 `PROJECT.md`/`WORKLOG.md`（均为模板）。
- 把 MEMORY.md 的结论沉降进 `PROJECT.md`（项目说明/结构/约定/踩坑），详细手册仍留在 `MEMORY.md`；`USER.md` 写了 3 条偏好。
- 修公式：`_includes/head.html` 的 KaTeX delimiters 补 `\[ \]`（display）与 `\( \)`（inline）；删掉 `_config.yml` 的死配置 `kramdown.math_engine: katex`。
- 坑：全站只有 4 处行内 `$...$`、没有 `$$`，所以线上肉眼无变化；块级公式要等以后写了才知道效果。
- 坑：`_config.yml` 的 `exclude` 是「替换」默认排除列表，新增 `PROJECT.md`/`WORKLOG.md` 时必须把 `Gemfile`/`Gemfile.lock` 等默认项一起列出。
- 验证：本地 `bundle _2.6.9_ exec jekyll build --baseurl /KMLog` exit 0；`_site` 顶层无 MEMORY/PROJECT/WORKLOG/README/Gemfile。
