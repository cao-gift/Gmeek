# AGENTS.md

## 项目概述

Gmeek 是围绕 GitHub Issues、GitHub Pages 和 GitHub Actions 的 Python 静态博客生成器。它从指定仓库读取 Issues，经 GitHub Markdown API 将 Markdown 转为 HTML，再用 Jinja2 渲染，输出到 `docs/`。

本仓库是 `cao-gift/Gmeek`（fork 自 `Meekdai/Gmeek`）。生产博客仓库通过 `config.json` 的 `GMEEK_VERSION` 克隆本仓库并检出对应的 **40 位提交 SHA**；生产侧 `verify-site.mjs --write` 会拒绝 `last` 或标签名。这里不是 Web 服务；核心逻辑集中在 `Gmeek.py`。

跨仓库总览见工作区 `F:\blog\AGENTS.md`；生产站点配置与插件见 `F:\blog\cao-gift.github.io/AGENTS.md`。

> 最近一次按实际文件核对：2026-12-18。本机仓库所有者与当前用户不同，`git` 会报 `dubious ownership`；只读检查用 `git -c safe.directory=* status`，未经同意不改全局配置。

## 仓库结构

- `Gmeek.py`：CLI 与全部核心生成逻辑
- `templates/`
  - `base.html`：公共骨架（`pageClass`、`#bgOverlay`/`#glassShell` 外壳、SVG/Apple 图标、跳转正文链接、PWA 注册与更新提示；已清理 `X-UA-Compatible` 与手动主题切换遗留代码）
  - `navigation.html`：公共站点导航宏 `site_navigation`（支持 `navLabelMap`、搜索 `/` 快捷键提示与按 `singlePageLabel` 匹配的单页链接）
  - `plist.html`：首页与分页列表（含 `WebSite` JSON-LD、静态预渲染 `.homeFilterBar` 与摘要）
  - `post.html`：独立文章页头（可选封面图、标签、标题、元数据）、正文、版权卡片、前后篇、相关文章、Twikoo 按需加载与统一代码块复制/折叠事件委托
  - `tag.html`：交互式标签筛选与搜索（消费 `postList.json`）
  - `tag_detail.html`：静态可收录标签归档页（`docs/tag/<名称>.html`）
  - `archive.html`：按年归档（含 `BreadcrumbList` JSON-LD）
  - `footer.html`：公共页脚（含可配置 `.footer-service-row` 赞助商行与 `.footer-meta-row` 元数据行）
- `plugins/`：可选浏览器端增强（目录、统计、灯箱等）；具体博客可改用站点仓库 `static/plugins`
- `.github/workflows/static.yml`：仅部署本仓库到 GitHub Pages，不执行博客构建
- `img/`：文档图片
- `requirements.txt`：运行时依赖（已锁定版本）：`PyGithub==2.9.1`、`requests==2.34.2`、`xpinyin==0.7.7`、`feedgen==1.0.0`、`Jinja2==3.1.6`、`transliterate==1.10.2`、`fonttools==4.69.1`、`brotli==1.2.1`；生产工作流使用 Python 3.12

## 入口与参数

```powershell
python Gmeek.py <github_token> <owner/repository> [--issue_number <number>] [--preview]
```

- 当前工作目录必须有 `config.json`
- `--issue_number`：指定时走增量 `runOne`（在 `blogBase.json` 存在且 `schemaVersion` 一致时）
- `--preview`：将请求的 open Issue（含草稿/定时）纳入 noindex 预览构建
- `GMEEK_CACHE_DIR`：Markdown HTML 与图片尺寸等磁盘缓存目录
- `GITHUB_WORKSPACE`：Actions 中用于回写前端 `README.md`（非 schedule、非 preview）

## 配置与 schema

`config.json` 与内置默认配置合并。默认中含 `schemaVersion`（当前生成器为 **3**）。若磁盘上 `blogBase.json` 的 `schemaVersion` 不一致，强制 `runAll()`。

重要默认/常用字段：

- 展示：`title`、`displayTitle`、`subTitle`、`avatarUrl`、`homeUrl`、`themeMode`、`dayTheme`、`nightTheme`
- 内容：`singlePage`、`urlMode`（`pinyin` / `issue` / `ru_translit`）、`draftLabel`、`onePageListNum`、`commentLabelColor`
- 功能：`needComment`、`twikooEnvId`、`twikooCDN`（默认 `twikoo@1.7.15`）、`showPostSource`、`archivePage`、`relatedPostsNum`、`readingWordsPerMinute`
- PWA：`pwa`、`pwaRecentPosts`、`pwaAssets`、`pwaIcon`、`pwaIconSizes`、`themeColor`、`backgroundColor`
- 注入：`script`、`style`、`head`、`allHead`、`indexScript`、`indexStyle`、`primerCSS`、`exlink`、`iconList`、`bottomText`
- 其他：`i18n`（CN/EN/RU）、`UTC`、`rssSplit`、`filingNum`、`startSite`、`yearColorList`、`author`

改变 `blogBase` 或 `postList.json` 结构时，应提升 `schemaVersion`。

## 发布条件

`issuePublication` / `shouldIncludeIssue`：

- 公开：`open` + 至少一个 Label + 非 `draftLabel` + `publishAt` 非未来且解析有效
- 预览：`--preview` 且 Issue 编号匹配、open、至少一个 Label → `isPreview`，页面 `noindex,nofollow`
- Issue 正文末尾 `##{json}` 可提供 `timestamp`、`updatedAt`（兼容 `updated`/`updateTimestamp`）、`publishAt`、`description`、`author`、`style`、`script`、`head`、`ogImage` 等

## 数据流

1. 解析参数，初始化仓库与标签，合并配置
2. 判断全量或增量：
   - 全量 `runAll()`：`cleanFile()` 重建目录 → 遍历 open Issues → 过滤发布条件 → 写 backup、转 HTML、渲染
   - 增量 `runOne(n)`：先 `syncStaticFiles()` 与 `removePost(n)`，再按条件决定是否重新加入；删除 Issue（404/410）只移除不重建；重渲染目标页及所有前后篇/相关文章关系发生变化的文章页
3. `preparePostRelationships()`：上一篇/下一篇、相关文章
4. 渲染文章、单页、列表、标签、归档
5. `createFeedXml`、`createRobotsTxt`、`createSitemapXml`；非预览且 `pwa=1` 时 `createPwaFiles`
6. `writeBuildState`：写 `blogBase.json`；写精简 `docs/postList.json`（搜索字段 + `labelColorDict`）；条件更新 README

### 运行时输入与产物（勿当本仓库源码长期手改）

- 输入：`config.json`、可选 `static/`、可选已有 `blogBase.json`
- 产物：`backup/`、`docs/`、`blogBase.json`；Actions 中还可能写前端 `README.md`

全量构建会删除并重建 `backup/` 与 `docs/`。

## 核心能力摘要

- Markdown 渲染结果磁盘缓存（`markdown-v1`）；图片尺寸探测与缓存（`image-dimensions-v1`，仅 HTTPS 并过滤内网/保留 IP），自动补齐 `loading`/`decoding`/`fetchpriority`/`width`/`height`
- 文章正文增强：标题层级规范化（保证标题为唯一 `<h1>`）、MathJax 按需注入、GitHub Markdown Alerts 样式、`Gmeek-html` 原始 HTML 还原、代码块高亮（`@wooorm/starry-night@2.1.1`）与复制按钮
- SEO 元数据：canonical、Open Graph、Twitter Card、`BlogPosting` JSON-LD；搜索页默认 `noindex,follow`
- 字数与阅读时长；相关文章与前后篇
- 归档页、robots、sitemap、RSS
- PWA manifest + service worker（预缓存首页、manifest、近期文章、`avatarUrl`/`faviconUrl`、`primerCSS`/`allHead` 同源资源与 `pwaAssets`；导航/脚本/样式/`postList.json` 走网络优先，运行时缓存上限 60 条，支持 `SKIP_WAITING`/`CLEAR_CACHES`）
- 草稿标签与 `publishAt` 定时发布；关闭/删除/不可发布时的增量下线
- 搜索索引字段：`postTitle`、`postUrl`、`labels`、`description`、`searchText`、`createdDate`、`updatedDate`、`dateLabelColor`、`author`、`readingTime`（另含顶层 `labelColorDict`）

## 开发规范

- 改动聚焦需求，保持轻量、低依赖
- 修改 `Gmeek.py` 时遵循现有风格，避免无关全文件格式化
- 保持 UTF-8 与中/英/俄 i18n 行为
- 模板须兼容 Jinja2 与纯静态输出；无前端打包器
- 新增输出或 HTML 字段时正确转义 Issue/配置来源值；仅在明确允许处输出原始 HTML
- 不要提交密钥、真实 Token、个人生产配置或生成后的博客内容到本仓库
- 改模板时兼顾桌面/移动与主题模式，并考虑生产站自定义插件的注入方式
- 改 `postList.json` 字段时同步生产逻辑与所有消费方（尤其 `templates/tag.html`），并评估 `schemaVersion`
- 生产仓库 `.github/verify-site.mjs` 会断言模板特征：首页含 `class="homeSubtitle"`，标签页含 `addEventListener('hashchange',applyLocationState)`，文章页含 `class="postHeader`、`postNavigationLabel` 与 `postNavigationTitle`；`</head>` 后不得有 `<style>`、`</body>` 后不得有 `<script>`、不得有内联 `onsubmit`。改动这些结构时同步修改该脚本
- `createPwaFiles` 生成 `sw.js` 时按 `docs/` 内容哈希计算缓存名，并跳过 `sw.js` 与 `build.json`（后者由生产仓库 `verify-site.mjs --write` 生成）
- 已知细节注意：`templates/navigation.html` 拼接单页链接取 `labels[0]`，而 `Gmeek.py` 按 `singlePage` 匹配决定文件名（单页 Issue 若带多标签，需保证单页标签在首位）；`createFeedXml()` 回写未变更的 `rss.xml` 时未显式传 `encoding='utf-8'`

## 验证方式

无自动化测试套件。最小检查：

```powershell
python -c "import ast, pathlib; ast.parse(pathlib.Path('Gmeek.py').read_text(encoding='utf-8')); print('ast ok')"
python -c "import github, requests, xpinyin, feedgen, jinja2, transliterate; print('imports ok')"
```

生成器或模板改动应使用一次性测试仓库与测试配置，不要用生产凭据。至少检查：

- `docs/index.html`、至少一篇 `docs/post/*.html`
- `docs/tag.html`、`docs/archive.html`（若开启）
- `docs/postList.json`、`docs/rss.xml`
- `docs/robots.txt`、`docs/sitemap.xml`
- PWA 开启时的 `manifest.webmanifest`、`sw.js`

涉及发布条件、下线、草稿、定时、置顶、搜索索引或元数据时，分别验证 `runAll` 与 `runOne`，并在需要时验证 `--preview`。

## 部署说明

本仓库 `static.yml` 只部署仓库自身内容到 GitHub Pages，**不会**调用 `Gmeek.py` 构建博客。生产博客的生成与部署在目标博客仓库（如 `cao-gift.github.io`）的 Actions 中完成。修改生成器后需推送到 `cao-gift/Gmeek`，再把博客侧 `config.json` 的 `GMEEK_VERSION` 更新为包含改动的完整 40 位提交 SHA；推送 `config.json` 会触发一次全量构建。本地未推送的改动不会被生产使用。
