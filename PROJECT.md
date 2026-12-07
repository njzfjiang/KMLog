# 项目级持久结论

## 项目说明
- 个人 Jekyll 博客（minima 主题），托管在 GitHub Pages 的 project site（`/KMLog` 子路径）；push `main` 后由 Actions 构建并部署。

## 项目结构
- `_posts/`：文章，`YYYY-MM-DD-slug.md`，含节气系列
- `assets/`：图片；正文用 `/KMLog/assets/...` 绝对路径引用
- `_includes/head.html`：覆盖主题 head（KaTeX 客户端渲染、样式引用）
- `main.scss`：覆盖主题样式；另有 `index.md` / `about.markdown` / `404.html`
- `.github/workflows/jekyll.yml`：唯一 CI，build → upload-pages-artifact → deploy-pages
- `MEMORY.md`：命令手册、CI 排错对照表、内容约定；`PROJECT.md`/`WORKLOG.md` 由 dsh-light-memory 维护

## 约定与决策
- 用 `github-pages` gem 构建（Jekyll 3.10 + minima），不迁 Jekyll 4。
- 本地 bundler 一律写成 `bundle _2.6.9_ ...`：本机另装了 bundler 4.x，直接用会把 `BUNDLED WITH` 写坏，CI 会装不到并报错。
- CI 显式 pin Ruby 3.4 + bundler 2.6.9：lockfile 解析出的 activesupport 8.1 要求 Ruby ≥ 3.2，且 lockfile 的平台变体与生成时的 Ruby 版本绑定。
- 数学公式只走客户端 KaTeX（`_includes/head.html`，delimiters 为 `$$` / `\[` / `\(` / `$`）；`_config.yml` 不设 `kramdown.math_engine`。
- `_site/` 不进 git；`_config.yml` 的 `exclude` 要同时列站点私密文件和 Jekyll 默认项。
- 改 Pages 部署方式前先确认：Source 必须是 "GitHub Actions"，不能回退成分支部署。

## 踩坑结论
- lockfile 缺 Linux 平台 → CI 报 `only supports platforms ["x64-mingw-ucrt"]` 并 exit 16；解法 `bundle _2.6.9_ lock --add-platform x86_64-linux`。
- `BUNDLED WITH` 被写成 rubygems 上不存在的版本 → CI 尝试安装该 bundler 失败；解法：用默认 bundler 重新 lock，并在 workflow 里 pin bundler。
- Ruby 3.1 装不上 activesupport 8.1 → `activesupport requires Ruby version`；解法：CI 用 Ruby 3.4。
- `_config.yml` 里写 `exclude` 会**替换**而非追加 Jekyll 默认排除列表，`Gemfile`/`Gemfile.lock` 会被发布到线上；解法：把默认项一并抄进 `exclude`。
- `plugins:` 重复写两次只有后者生效；`jekyll-sass-converter` 是内置转换器不是插件，写进 `plugins` 无意义。
- `kramdown.math_engine: katex` 是死配置（gem 不在 bundle、github-pages 强制 mathjax），块级公式会变成 `\[...\]` 原样文本；解法：删掉该键，并让 auto-render 认 `\[ \]`。
- `include: ['_includes']` 会把 partial 一起发布到线上（无害但多余），`{% include %}` 本来就会优先取站点的 `_includes`。
