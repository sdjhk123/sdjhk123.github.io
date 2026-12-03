# 交接说明（给接手本项目的 AI 助手）

> 这是一份自包含的交接文档。所有「硬性规则」都来自站主的明确要求，请照做，
> 不要用你自己的审美或最佳实践去覆盖它——其中好几条是站主否决过某个方案之后才定下来的。

---

## 1. 这个项目是什么

站主的个人博客。**站主写内容，AI 只做排版、分类、提交、发布。**

- 线上：https://sdjhk123.github.io
- 仓库：https://github.com/sdjhk123/sdjhk123.github.io （`main` 分支推送即自动部署）
- 技术栈：Hugo extended 0.169.0 + PaperMod 主题（git submodule）→ GitHub Actions → GitHub Pages
- 语言：中文站点（`hasCJKLanguage = true`，`timeZone = Asia/Shanghai`）

站主的定位：大一计算机学生，能写 Markdown，但不想碰 Git 命令和 HTTP 细节。
**所有技术动作由 AI 执行，站主只负责「我更新了，你发一下」。**

---

## 2. 本地环境

```bash
# Hugo 可执行文件（不在 PATH 里，用绝对路径）
C:/Users/sdjhk123/.hugo-bin/hugo.exe

# 构建
cd "F:/Sdjhk123 blog" && "C:/Users/sdjhk123/.hugo-bin/hugo.exe" --gc --minify --cleanDestinationDir

# 本地预览（会起 http://localhost:1313）
C:/Users/sdjhk123/.hugo-bin/hugo.exe server -D
```

VS Code 新建文章的代码片段：`C:\Users\sdjhk123\AppData\Roaming\Code\User\snippets\markdown.json`（prefix `post`）。

---

## 3. 目录结构（只看关键的）

```
content/posts/
  tech/_index.md            → 分类「技术」
  literature/_index.md      → 分类「文学」
    fiction/_index.md       → 子目录「小说」（仅做面包屑，不单独成分类）
    history/_index.md       → 子目录「历史」
  thoughts/_index.md        → 分类「杂感」
  <栏目>/<英文slug>.md      ← 文章本体
drafts/_模板.md             ← 站主自用的空白模板（可参考格式）
static/images/              ← 文章图片，md 里写 /images/xxx.png
assets/css/extended/custom.css  ← 自定义样式（Hugo 会自动合并进主题 CSS）
layouts/                    ← 覆盖主题的 4 个文件，见第 6 节
hugo.toml                   ← 全站配置（含 Giscus 参数）
docs/git-github-basics.md   ← 给站主看的 Git 教程，不用改
```

三个栏目的 `_index.md` 用 `cascade` 自动给文章打分类和作者，所以**文章 front matter 里不写 `categories`**：

```yaml
title: "杂感"
cascade:
  author: "sdjhk123"
  categories: ["杂感"]
```

---

## 4. 硬性规则（等于需求，不可自行改动）

### 4.1 绝不改字句

只允许改：front matter、段落切分、标题层级、空行、代码块、列表、图片路径。

禁止改：字、词、语序、标点、语气。

发现错别字（如「不经」应为「不禁」）、疑似漏字（句子断在半截）、书名号缺失——
**在对话里指出来，等站主决定，绝不代改**。这是站主三令五申的一条。

### 4.2 位置决定分类

`content/posts/<栏目>/` 决定分类，文章里不写 `categories`。
新增子目录时必须补 `_index.md`，否则页面标题会是英文。

### 4.3 文末署名自动生成

由 `layouts/_partials/extend_post_content.html` 自动输出，右对齐，格式 `sdjhk123 · 2026.11.23`。
**正文里绝对不要手写落款**，会重复。

### 4.4 正文一律顶格

不首行缩进、不首字下沉。站主先后否决过这两项（首字放大「太丑」，缩进也取消了）。
`custom.css` 里已无任何 `text-indent` / `::first-letter` 规则，**不要再加回来**。

### 4.5 「（误）」句式 → 删除线

原文出现「……（误）」，表示被划掉的那部分是玩笑。处理成 `~~xxx~~`，`（误）` 本身保留。

- **正文**：Markdown 删除线即可。
- **标题**：front matter 写两行——
  ```yaml
  title: "痛骂(误)锐评司马三父子"           # 干净版，给 <title>、SEO、RSS
  displayTitle: "~~痛骂~~(误)锐评司马三父子"  # 页面实际显示
  ```
  `layouts/single.html` 和 `layouts/list.html` 已改成优先读 `displayTitle` 并 markdownify。
- 整段都是玩笑、划掉等于删段的，不划，另行确认。
- 站主写在正文里、给 AI 看的操作指令（如「(DS后续请…)」）处理完即删，不留在正文。

### 4.6 文件名

英文、小写、短横线。文件名直接进 URL：`content/posts/tech/git-basics.md` → `/posts/tech/git-basics/`。

**禁用**：`&`（会被吞）、等号、空格、中文（会变百分号编码）、下划线（不符合本站规范）。

### 4.7 日期

```yaml
date: 2026-11-23T18:55:00+08:00
```

必须有 `T` 分隔符，**且不能晚于当前时间**（`buildFuture` 默认 false，未来日期的文章不会生成）。

### 4.8 标题由 AI 提炼时必须说明

站主投稿常常没有标题（正文第一行就是标题，或压根没写）。
AI 提炼的标题，必须在回复里明确说「标题是我起的，想换随时说」。

---

## 5. 每次接活的固定流程

站主说「我又写了一篇」「更新了，你发一下」时，按下面走：

```bash
# 1. 看有什么新东西
cd "F:/Sdjhk123 blog" && git status --short

# 2. 读原文（完整读，不要只看前几行）

# 3. 规范化文件名（mv），图片从 content 目录移到 static/images/
#    md 里引用改成 /images/xxx.png

# 4. 重写 md：补 front matter + 标题移出正文 + 段落顶格 + 保住每个字

# 5. 本地构建
C:/Users/sdjhk123/.hugo-bin/hugo.exe --gc --minify --cleanDestinationDir
```

**构建后必须逐项核对**（这一步不能省，出过错）：

| 检查 | 命令 |
|---|---|
| 段落数与原文一致 | 提取 `public/.../index.html` 里的 `<p>` 计数 |
| 标题正确 | `grep -o '<title>[^<]*</title>'` |
| 署名日期 | `grep -o 'sig-date[^>]*>[^<]*'` |
| 归属分类 | 检查 `public/categories/<分类>/index.html` |
| 列表收录 | 检查 `public/posts/<栏目>/index.html` |
| 图片存在 | `public/images/xxx.png` 有没有被复制过去 |
| 删除线 | `grep -o '<del>[^<]*</del>'`，Goldmark 有坑（见 7.4） |

```bash
# 6. 提交
git add -A && git commit -m "新增文章：<标题>"

# 7. 推送（代理有坑，见 7.6）
c=$(curl -x http://127.0.0.1:7897 -m 10 -s -o /dev/null -w "%{http_code}" https://github.com)
[ "$c" = "200" ] && env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY \
  git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 push origin main

# 8. 等部署（约 20–60 秒），轮询线上 URL 直到 200，再核对一遍内容
for i in 1 2 3 4 5 6; do
  code=$(curl -x http://127.0.0.1:7897 -m 12 -s -o /dev/null -w "%{http_code}" <线上URL>)
  echo "check $i: $code"; [ "$code" = "200" ] && break; sleep 12
done
```

---

## 6. 覆盖主题的 4 个文件（升级主题时必须同步）

PaperMod 是 submodule，以下文件在站点 `layouts/` 里覆盖了主题同名文件。
**执行 `git submodule update --remote` 升级主题前，先 diff 这 4 个文件**：

| 文件 | 改了什么 |
|---|---|
| `layouts/single.html` | 标题优先取 `displayTitle` 并 markdownify（支持标题删除线） |
| `layouts/list.html` | 同上；另外栏目列表用 `.RegularPagesRecursive`，否则 `/posts/` 只显示文件夹不显示文章 |
| `layouts/_partials/comments.html` | 主题原本是空占位，这里填了 Giscus 渲染 + 深浅色同步 |
| `layouts/_partials/extend_post_content.html` | 文末自动署名 |

---

## 7. 踩过的坑（都会复发，认一下）

### 7.1 文件名带 `&`
`S&T` 这种目录名 → URL 变成 `/posts/st/`，`&` 被当参数分隔符吞掉。
已有教训：`sense&sensibility.md` 也必须改成 `sense-and-sensibility.md`。

### 7.2 front matter 日期缺 `T`
写成 `2026-11-06 18:30:00` 也能渲染，但会被当成 UTC 或解析失败，导致文章排到列表最底部。
统一用 `2026-11-06T18:30:00+08:00`。

### 7.3 未来日期
`date` 晚于当前时间 → 页面不生成，构建日志里也不会报错，只是没有这个文件。探针测试时踩过。

### 7.4 Goldmark 的删除线限制
`~~（内容）~~` 这种「`~~` 后紧跟全角括号」的写法**不会渲染成删除线**（括号算标点，前面又是汉字，
被判为非 left-flanking）。解决办法：把括号挪到删除线外面——

```
（~~这里点名批评柯镇恶~~）    ← 正确
~~（这里点名批评柯镇恶）~~    ← 不渲染
```

在 `<del>` 里、`~~客观上…~~`（后接汉字）这两种情况是正常的。

### 7.5 GitHub Pages 的 Source
仓库 Settings → Pages → Source 必须是 **GitHub Actions**。
如果被改成 Deploy from a branch，会和 `.github/workflows/deploy.yml` 抢发布位置，表现为整站 404。

### 7.6 推送时的代理问题（环境相关）
先确认 GitHub 是否可达（`curl -x http://127.0.0.1:7897 ...`）。
本机 Clash 监听 `127.0.0.1:7897`，必须用 `env -u` 清掉环境里注入的失效 `http_proxy`，
再显式 `-c http.proxy=...` 走 Clash。节点不通时表现为 TLS 握手断连（`unexpected eof`），
这时代码没问题，让站主换节点即可。

### 7.7 删除线的颜色
`del` 的划线颜色默认跟随 `color`。若把 `color` 设成 `var(--secondary)`，暗色背景下几乎看不见。
`custom.css` 里已显式写 `text-decoration-color: var(--primary)`，别删。

### 7.8 中文标题的站点标题
各目录 `_index.md` 用来把英文默认标题改成中文（`Tags` → `标签`、`Posts` → `文章`）。

---

## 8. 评论系统（Giscus）

- 数据存在**本站仓库**的 GitHub Discussions 里，分类 `Announcements`。
- 全局开关：`hugo.toml` 里 `[params] comments = true` + `[params.giscus]` 块。
- `categoryId` 留空则整个评论区不渲染（这是有意的降级设计）。
- 每篇文章按 URL 路径（`data-mapping="pathname"`）对应一个讨论串，第一条评论出现时才创建。
- 主题切换时用 MutationObserver 监听 `data-theme`，postMessage 同步 Giscus 配色。
- 作者署名、评论管理都在 GitHub 网页端操作。

---

## 9. 现有文章

| 路径 | 标题 | 日期 |
|---|---|---|
| `thoughts/start.md` | README | 2026-11-06 |
| `tech/start.md` | 待写（占位） | 2026-11-06 |
| `literature/yulinling-review.md` | 逐句锐评柳永《雨霖铃·寒蝉凄切》 | 2026-11-06 |
| `literature/history/judgement-on-sima.md` | ~~痛骂~~(误)锐评司马三父子 | 2026-11-09 |
| `literature/fiction/judge-yang-guo.md` | 浅谈《神雕侠侣》中的「孤儿」 | 2026-11-13 |
| `thoughts/repetitive-gaming.md` | 两千小时 | 2026-11-22 |
| `thoughts/sense-and-sensibility.md` | 浅谈理性与感性 | 2026-11-23 |

---

## 10. 待办 / 悬而未决

1. **域名未购买。** 已调研：`sdjhk123.com` 三个后缀均未注册，建议阿里云买 3 年（¥275）。
   买完后需要：配 DNS（4 条 A 记录指向 GitHub Pages）+ 仓库加 `static/CNAME` 文件，
   否则每次构建都会覆盖掉自定义域名。**GitHub Pages 无需备案**，只需域名实名认证。
2. **子目录是否升级为分类。** 现在 `literature/history`、`literature/fiction` 只是路径层，
   「分类」页面里看不到。站主还没决定要不要提升为真分类（改 `_index.md` 加 cascade 即可）。
3. **`tech/start.md`** 还是「待写」占位，可删可留。
4. 归档页和站内搜索的标题仍显示不划线的纯文本（未使用 `displayTitle`），
   为一行标题再覆盖两个模板不划算，暂不处理。

---

## 11. 和站主沟通的方式

- 中文，直接给结论，不要客套。
- 交付后给一张小表格列「改了什么」，再单独指出「需要你决定的地方」（错别字、漏字、标题、文案）。
- 站主反感自作主张：**没确认的样式改动不要做**（引用块、加粗、标题层级都属于此类）。
- 站主会自己改 md 然后说「我又改了，你重新发一下」——这时先 `git diff` 看他改了什么，
  然后只做构建发布，不要重新排版一遍（会覆盖他的改动）。
