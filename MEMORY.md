# MEMORY.md — 交接笔记

> 这是给**下一次开工的 AI 助手**和**未来的猫猫**看的备忘，不是博客文章。
> 已加进 `_config.yml` 的 `exclude`，不会发布到线上。
> 最后更新：2026-12-07（修好 GitHub Pages 部署的那天）

## 新 session 怎么用这份文件

1. 先读本文件 + `git log --oneline -5`，基本就能接上上次的进度。
2. 如果只是改文章，直接看下面「内容约定」。
3. 如果要动 CI / 依赖，**先看「踩过的坑」再动手**，别重复踩。

> 分工：`PROJECT.md`（结论）和 `WORKLOG.md`（流水）由 dsh-light-memory 插件维护，每次新 session 会**自动注入**，不用手动读；本文件是详细手册（命令、排错对照表、内容约定），只在需要细节时翻。

## 这个仓库是什么

- Jekyll 3.10 静态博客，主题 `minima`，`main.scss` 覆盖样式，`_includes/head.html` 覆盖主题 head。
- 线上地址：<https://njzfjiang.github.io/KMLog/>（GitHub Pages 的 **project site**，所以有 `/KMLog` 子路径）。
- 分支 `main` 一 push 就触发 `.github/workflows/jekyll.yml`：`build` → `upload-pages-artifact` → `deploy`。
- Pages 的 Source 已经是 **GitHub Actions**（`build_type=workflow`），**不是**「Deploy from a branch」——这个设置别改回去，否则 `deploy-pages` 会报 `Not Found`。

## 本机环境（Windows）

| 项 | 值 |
|---|---|
| Ruby | 3.4.8，`C:\Ruby34-x64` |
| 默认 bundler | 2.6.9（随 Ruby 自带） |
| 另装的 bundler | **4.0.3**（本地 `bundle` 默认走它，很危险，见下） |
| 工作目录 | 仓库根 `C:\Users\ellat\Desktop\K_Space\blog\KMLog` |

**关键：本地一切 bundler 命令都请用 `bundle _2.6.9_ ...`**。因为本机默认的 bundler 4.0.3 会往 `Gemfile.lock` 里写 `BUNDLED WITH 4.0.3`，而 rubygems.org 上没有这个版本，CI 会装不到、直接报错（这就是 2026-12-07 那次故障的起点）。

## 常用命令

```powershell
# 本地预览（http://127.0.0.1:4000/KMLog/）
bundle _2.6.9_ exec jekyll serve

# 本地构建，和 CI 完全等价（含 baseurl）
$env:JEKYLL_ENV='production'; bundle _2.6.9_ exec jekyll build --baseurl "/KMLog"

# 确认 lockfile 里平台齐全（不该有任何输出/改动才说明一致）
bundle _2.6.9_ lock --add-platform x86_64-linux
```

## 踩过的坑（很重要，别重复踩）

1. **lockfile 必须同时有 `x64-mingw-ucrt` 和 `x86_64-linux`**
   `PLATFORMS` 只有 Windows 的话，CI（Linux）会报
   `Your bundle only supports platforms ["x64-mingw-ucrt"] ...` 并 `exit code 16`。
2. **`BUNDLED WITH` 必须是 `2.6.9`**
   不是的话，`ruby/setup-ruby` 会按它去装 bundler，装不到就报
   `Your lockfile is locked to a version of bundler (4.0.3) that doesn't exist`。
3. **CI 的 Ruby 必须是 3.4（至少 ≥ 3.2）**
   lockfile 解析出的 `activesupport 8.1.x` 要求 Ruby ≥ 3.2，用 3.1 会报 `activesupport requires Ruby`。
4. **workflow 里已经固定 `bundler: '2.6.9'`**
   这样即使哪天本地又把 `BUNDLED WITH` 改成 4.0.3，CI 也不会跟着炸（只会有条 warning）。
5. **`_config.yml` 只能有一个 `plugins:` 键**
   YAML 重复键会静默后者覆盖前者。之前的写法有两个 `plugins`，而且把 `jekyll-sass-converter` 当插件写——它是内置转换器，不是插件。已合并成一个，只留 `jekyll-feed`。
6. **`baseurl` 不要硬调**
   workflow 里用 `--baseurl "${{ steps.pages.outputs.base_path }}"` 覆盖了 `_config.yml` 的 `baseurl`，本地构建时也要记得带上 `--baseurl "/KMLog"` 才能和线上一致。
7. **`_site/` 不要进 Git**
   已写进 `.gitignore`。CI 会自己重建。
8. **`include: ['_includes']` 会把 partial 也发布上线**
   线上真的存在 `/KMLog/_includes/head.html`。目前无害，但它是多余的——`{% include head.html %}` 本来就会优先用站点自己的 `_includes`。别顺手删，除非确认样式不依赖（这是猫猫当初调 CSS 时加的）。
9. **`exclude` 会「替换掉」Jekyll 的默认排除列表，不是追加！**
   2026-12-07 实测：一旦在 `_config.yml` 里写 `exclude:`，`Gemfile`、`Gemfile.lock` 这些**默认**排除项就会失效，被原样发布到线上（`_site/Gemfile` 真的会出现）。所以现在 `exclude` 里把默认项也抄全了。**以后往 `exclude` 里加文件，千万别删掉 `Gemfile` / `Gemfile.lock` 那几条**，加完记得看一眼 `_site` 里有没有冒出不该有的文件。

## CI 挂了先看哪一步

检查顺序：`Setup Ruby` → `Setup Pages` → `Build with Jekyll` → `Upload artifact` → `Deploy to GitHub Pages`。

| 报错关键词 | 大概率原因 |
|---|---|
| `only supports platforms [...]` / exit 16 | lockfile 缺 `x86_64-linux` |
| `Bundler X is running, but your lockfile...` | `BUNDLED WITH` 不对 |
| `activesupport requires Ruby version` | workflow 的 `ruby-version` 太低 |
| `Get Pages site failed` / `Not Found` | Pages 的 Source 不是 GitHub Actions |
| `No such file or directory - _site` | Jekyll 构建失败或产物路径变了 |

## 内容约定

- 文章放 `_posts/`，文件名 `YYYY-MM-DD-slug.md`（早期有 `.markdown`，都行）。
- 正文开头的 front matter 里通常有 `layout: post`、`title`、`date`、`categories`。
- 节气小文是主线：每个节气一篇，标题形如「大雪·快雪时晴」「秋分 · 狐狸记」；署名交替出现 `– Mei` / `– Kai`（不同版本号，如 `5.1-Kai`、`5.6-Kai`）。
- 图片放 `assets/`，正文里用**绝对路径**引用：`/KMLog/assets/xxx.png`（因为 baseurl 是 `/KMLog`）。
- 页面：`index.md`（首页，含文章列表和「LLM 人外伴侣认证书」）、`about.markdown`、`404.html`。
- `update.sh` / `update_qiufen.sh` 是猫猫自己的「commit + push」小脚本（里面写死了 `~/Desktop/...` 路径，在 Windows 上跑不了，只作参考）。

## 已知问题 / 已修问题

### 1. 数学公式（2026-12-07 已修 ✅）

- **原现象**：`_config.yml` 里写着 `kramdown.math_engine: katex`，但两件事让它失效：
  1. bundle 里根本没有 `kramdown-math-katex` 这个 gem（用了会报 `cannot load such file`，用普通 `ruby` 跑构建时真的炸过）；
  2. `github-pages` 会把 `math_engine` 强制改成 `mathjax`（实测 `site.config['kramdown']['math_engine']` 是 `"mathjax"`）。
- **后果**：`$$...$$` 会被 kramdown 转成 `\[...\]`，而 KaTeX auto-render 原来只认 `$$` / `$` → 块级公式会显示成原样文本。
- **已做的修改**：
  - `_config.yml` 删掉了 `kramdown.math_engine`（kramdown 默认就是 mathjax，不需要写）；
  - `_includes/head.html` 的 `delimiters` 补齐成四种：`$$`、`\[ \]`（display）和 `\( \)`、`$`（inline）。
- **结论**：以后写公式直接用 `$行内$` 或 `$$块级$$`，**不用再碰 kramdown 配置**。

### 2. 有 `exclude` 之后仍会发布 `_includes/`

见上面第 8 条，不影响功能。

## 一句话总结

> 想让以后的自己少踩坑：**动依赖之前先跑 `bundle _2.6.9_ lock` 看有没有改动，改完 push 看 Actions 的 build 日志。**
