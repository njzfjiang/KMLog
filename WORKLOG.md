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

## 2026-12-07 15:08

修 dsh-light-memory 的客户端加载报错（2026-12-07）。

- 现象：Plugins 页红字 `dsh-light-memory: Error: client-modules: require("@deepseek-ai/dsh-client-runtime/client") missed the module table`，提示 "Host enablement is unchanged"。
- 原因：插件 `lib/client.js` 第 21 行硬 require `@deepseek-ai/dsh-client-runtime/client`；本机 DSH 0.2.2-rc.5 的 app.asar 里没有这个包（`dsh-client-modules`/`dsh-client-ui-*` 是另一套命名），所以整个 client bundle 在模块表里加载失败。该 require 未赋值、纯副作用，插件自述"失败只降级为本插件 UI 提示"。
- 处理：给该行套 `try/catch` 降级（改 `~/.dsh/profiles/desktop/node_modules/dsh-light-memory/lib/client.js`，先备份 `.bak`），`node --check` 通过。
- 未验证：需要刷新/重启 dsh web 后看红字是否消失、输入区「🧠 记忆」按钮与设置页「记忆」区块是否出现；槽位名 `conversation.input.left` / `conversation.input.overlay` / `settings.section` 是否存在于本版同样待确认。
- 兜底：若仍失败，可删插件 package.json 里的 `dsh.client` 声明 → 退回「宿主只有工具与注入、无 UI」，红字消失、记忆仍可用。
- 注意：补丁在 node_modules 内，插件升级/重装会丢失，需要重打。

## 2026-12-07 15:11

确认 dsh-light-memory 面板可用 + 修掉计数显示 bug（2026-12-07）。

- 猫猫重启后截图确认：设置页出现「记忆 (dsh-light-memory v0.4.2)」，USER / CONVENTION / PROJECT / WORKLOG / 注入与上限 五个页签正常，USER.md 内容可读可编辑。→ 上一步的 `try/catch` 补丁生效，客户端半边恢复。
- 残余显示 bug：`当前 496 字节 · [object Object]` / `上限 2048 字节 · [object Object]`。原因：client.js:500-501 用 `' · ' + e('b', ...)` 把 React 元素和字符串拼在一起，变成 "[object Object]"。已改成并列子节点（`' · '` 与 `e('b', ...)` 分开），`node --check` 通过；下次重启后生效。
- 结论记进 USER.md「本机环境」：DSH 0.2.2-rc.5 缺 `dsh-client-runtime`，第三方插件客户端需降级补丁，补丁在 node_modules 内、升级会丢。
