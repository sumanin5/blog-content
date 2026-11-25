# AGENTS.md

本仓库只存放 Blog FR 的文章内容。推送到配置的内容分支会通过 Webhook 请求导入；只有导入成功且状态为 `published` 的文章才会公开。完整操作示例见 README.md。

字段的完整说明见 `.agent/skills/blog-post-frontmatter/SKILL.md`、`.agent/skills/category-metadata/SKILL.md`、`.agent/skills/mdx-components/SKILL.md`，流程图与架构图规范见 `.agent/skills/diagram-design/SKILL.md`；本文件是上传时必须遵守的规则，冲突时以本文件为准。

## 1. 目录规则

- 文章路径只能是 `articles/<专栏>/<文章>.md` 或 `ideas/<专栏>/<文章>.md`（`.mdx` 同理）。
- **不要**在仓库根目录、`articles/`、`ideas/` 第一层或专栏的子目录里放 `.md` 笔记：除说明文件外，这些位置的 `.md` 会被严格校验拒绝。
- 说明类文档只能使用这些文件名：`README`、`AGENTS`、`CLAUDE`、`LICENSE`、`CONTRIBUTING`、`CHANGELOG`。
- **专栏目录可用中文**，例如 `RL奥德赛`。分类地址只由 `index.md` 中显式的 `slug` 决定；目录改名不改变 URL。当前仓库的 canonical 目录为中文目录（如 `ideas/三十题记/`），不要重新创建拼音副本，也不要维护中文、拼音两套相同分类。

## 2. 新建专栏

在 `<类型>/<专栏目录>/` 下创建 `index.md`：

```yaml
---
title: FastAPI 工程化实践
slug: fastapi-engineering-practice
excerpt: 一句话介绍，显示在专栏列表和专栏页标题下方。
icon: "⚡"
cover: assets/fastapi-engineering-cover.png
sort: 1
post_sort: title_asc
hidden: false
---

# FastAPI 工程化实践

专栏介绍（正文会作为专栏页的描述，支持 Markdown）。

## 系列文章

- [01-项目结构怎么设计](./01-how-to-structure-fastapi-projects.md)
```

- 系列专栏用 `post_sort: title_asc`，配合标题里的编号前缀保证顺序。
- 正文里链接本专栏的文章时写相对路径 `./01-xxx.md`，同步时会转换成线上地址；不要手写 `/posts/...` 地址。
- `icon` 少于 10 个字符时按 emoji 处理；用图片时写相对路径，例如 `assets/icon.svg`。

## 3. 新建文章

### 解析器的硬性要求

同步时只有下面这些会报错或影响是否上线，其余都是约定：

| 字段 | 是否必需 | 不写 / 写错时 |
| --- | --- | --- |
| `author` | **必需** | 同步报错，文章不会导入；值必须是已存在的用户名（默认 `tomyi`） |
| `status` | 强烈建议 | **默认是草稿**，只在后台可见；只接受 `draft` / `published`，写其他值（如 `archived`）会报错 |
| `date` | 可选 | 不写则按同步时间发布；写未来时间即定时发布 |
| `title` | 可选 | 使用文件名（不含扩展名） |
| `slug` | **必需** | 稳定 URL 标识；全仓库文章不可重复，移动时保留；后端不回填 |
| `summary` | 可选 | 从正文自动截取摘要；也可写 `description` |
| `tags` | 可选 | 列表或逗号分隔字符串（`tags: FastAPI, Python`）均可 |

`date` 支持的写法：`2026-12-01`、`2026-12-01 09:00:00`、`'2026-12-01 09:00:00'`、`2026-12-01T09:00:00+08:00`。**不支持** `2026/12/01` 这类斜杠格式，会导致同步报错。

文件名没有格式要求，中文、英文均可。

### 最小可用写法（想法流常用）

```yaml
---
author: tomyi
slug: my-stable-article
status: published
---

正文……
```

标题取文件名，发布时间取同步时间，摘要从正文截取。

### 推荐写法（专栏系列文章）

```yaml
---
title: 09-FastAPI 后台任务该交给谁
author: tomyi
slug: my-stable-article
status: published
summary: 80–120 字的中文摘要，显示在列表卡片和搜索结果中。
tags:
  - FastAPI
  - Python
meta_title: FastAPI 后台任务：BackgroundTasks 与任务队列的边界 | FastAPI 工程化实践
meta_description: 一句话 SEO 描述，包含核心关键词。
meta_keywords: FastAPI, 后台任务, Celery
cover: assets/background-tasks-cover.png
---

# FastAPI 后台任务该交给谁

正文……
```

以下是**约定**，不遵守也能同步，但会影响展示效果：

- `articles/` 的系列专栏：文件名用 `NN-<英文短名>.md`，`title` 带同样的 `NN-` 前缀，配合 `index.md` 的 `post_sort: title_asc` 保证顺序。`ideas/` 不需要编号。
- **认真撰写 `summary`（写文章的主旨，严禁写写作思路）**：
  - `summary` 显示在首页/专栏列表卡片上，长度控制在 **80–130 字**。它必须是**文章核心主旨与思想判断的凝练表达**，像一本书的腰封导语，直接回答“这篇文章真正想说什么”。
  - **严禁把 `summary` 写成写作思路、行文路径或目录报菜名**（例如“本文从 XX 出发，穿过 A、B、C，再走向 D……”“文章首先分析……接着探讨……最后总结……”或“结合某某组件介绍了……”）。
  - **不要拿开篇的某个具体典故、小说桥段或单个举例当开头**，应直接提炼全文背后的真实命题与观点。
  - 若需要列出搜索关键词或场景词，放在 `meta_description` / `meta_keywords` 中，不要塞进 `summary`。
- 标签优先复用已有标签，大小写保持一致（`FastAPI`、`Next.js`）。
- 正文只写一个一级标题 `#`。
- 只有用到 JSX 组件时才设 `enable_jsx: true`（建议使用 `.mdx` 扩展名）；普通 Markdown、数学公式、Mermaid 不需要。
- 想让文章下线：改成 `status: draft`，不要删除文件。

## 3.5 MDX 组件与原子化组合规范

只有文章用到 JSX 组件时才在 Frontmatter 设置 `enable_jsx: true`（建议使用 `.mdx` 扩展名）。**全部已注册 MDX 组件（8 个交互引擎、自定义图表/按钮与所有 `shadcn/ui` 原子组件）的完整 Props、使用边界、Tailwind 类名白名单与可复制示例，统一维护在技能 `.agent/skills/mdx-components/SKILL.md`**，编写 `.mdx` 文章前请先按需读取该技能。

核心硬规则：

- **禁止写 `import ...`**：所有白名单组件已由前端注册中心全局注入，直接在正文中写标签即可。
- **禁止事件回调与 JS 状态代码**：默认使用 `next-mdx-remote/rsc` 服务端渲染，禁止传递 `onClick={() => ...}`、写 `useState` 等（交互必须封装在前端 `"use client"` 组件内部）。
- **禁止给自定义组件传 HTML `style="..."` 字符串**：统一样式请用 Tailwind CSS 语义化类名（见技能白名单）。
- **留空行且勿过度缩进**：块级 JSX 标签前后（以及闭合容器首尾内部）保留空行，且内部正文勿缩进超过 3 个空格，以免被 MDX 解析为缩进代码块。
- **导出降级**：`/posts/<type>/<slug>.md` 与 `llms-full.txt` 会把自闭合交互组件 `<Xxx />` 替换为 `*[交互内容：Xxx，请在原文页面查看]*`，成对容器剥离外层标签保留内部正文。

## 4. 身份字段与单向同步

内容只从 Git 导入数据库。后端不回填 Frontmatter、不修改文件、不提交或推送 Git。

- 每篇文章必须显式填写稳定 `slug`；分类也必须在 `index.md` 中填写 `slug`。不再依赖目录转拼音来决定地址。
- 已有文章保留原 `slug`，移动同一分类的文章时也保留它，以便复用原文章记录。
- 不要新增数据库专属的 `author_id`、`category_id`、`cover_media_id`、`icon_id`；使用作者名、分类目录和相对图片路径，便于重建数据库。
- 历史 ID 不要批量删除；涉及冲突时先记录原值，再确定权威源文件。
- 跨专栏移动时移除旧 `category` / `category_id`，让新路径决定分类。同一分类合并目录无需改变分类身份。
- 后台编辑只修改数据库，后续 Git 导入可能覆盖；需要持久修改请编辑此仓库。

## 5. 图片与图表

### 图片存放与封面规范

- 文章 `cover` 与分类 `index.md` 的 `cover` 独立。文章封面用于列表、详情和分享预览；正文图片不会自动成为封面，也不自动继承分类封面。
- 同一张图片不要在封面和正文开头重复出现。封面用于卡片/详情头图，正文图片用于叙事；若正文需要该图作为首图，请另选一张封面，或明确只保留正文图并接受列表无封面。
- 历史有效 `cover_media_id` 优先于 `cover`；替换本篇封面时移除旧封面 ID，再使用新相对路径。仅改图片字节不会自动重导所有引用文章，建议改图片名并同时更新 Markdown。
- 图片放在专栏的 `assets/` 子目录，用**相对于当前 `.md` 文件的路径**引用：`cover: assets/xxx.png`、`![说明](assets/xxx.png)`。
- **不要只写裸文件名**（`cover: cover.png`）而文件实际在子目录里：本地路径必须存在；后端按内容哈希或明确媒体引用解析，不会模糊选择同名图片。
- 文件名带上专栏或文章前缀，避免 `cover.png`、`icon.svg` 这种全库重名的名字。
- 优先使用 `.png`、`.jpg`、`.webp`（矢量图解可用 `.svg`）；单张图片控制在 1 MB 以内。封面建议横图，宽度不小于 1600px。

### 流程图与架构图规范（优先使用 `diagram-design`，不默认用 Mermaid）

- **新文章绘制流程图、架构图、时序图、状态机、分层图、数据流等静态技术图解时，统一优先调用 `.agent/skills/diagram-design/SKILL.md`（`diagram-design` skill），不要再默认使用 `mermaid` 代码块**（历史文章中已有的 Mermaid 保留即可，除非用户要求重绘）。
- **导出与引用**：按 `diagram-design` 规范完成设计并运行内置校验（`scripts/verify_geometry.py` / `scripts/self_check.py`）后，使用 `scripts/export_svg.py`（优先，后端对 SVG 原图直出、缩放无损）或 `scripts/export_png.py` 导出为独立静态文件，放入当前专栏的 `assets/` 目录（带文章或专栏前缀，如 `assets/<文章前缀>-<图名>.svg`），在正文里用标准相对路径 `![说明](assets/xxx.svg)` 引用。
- **不要将 `.html` 预览文件留在文章目录或 `assets/` 中**：预览用的 HTML 放在临时目录或导出后清理，避免混入内容仓库。
- **与第 3.5 节 MDX 组件的分工**：静态流程图、结构图、原理剖面图走 `diagram-design` 导出 `.svg` / `.png`；需要读者拖拽、切换状态或实时修改输入的交互内容，优先使用第 3.5 节已注册的 MDX 原子组件（`<LayerStepper />`、`<BoundaryCard />`、`<BitInspector />`、`<TimeScaleDemo />` 等）。

## 6. 提交规则

- 修改前先 `git pull`，获取其他作者的提交；网站不会产生回写提交。
- 一次提交只做一件事，提交信息写清楚涉及的专栏或文章，例如 `feat(fastapi): 新增 09 后台任务`。
- 不要 force push，不要改写已推送的历史，否则增量同步会失效。
- 不要提交 `.claude/` 等本地配置或凭据；不要手动修改 `.gitops_last_sync` 或其他同步状态文件。
- **未经用户确认，不要**：删除文章（删除文件即删除线上文章）、重命名或移动专栏目录、批量修改 frontmatter、推送到远端。

## 7. 写作风格

- 面向工程实践与独立思考：先给结论或直击问题，再讲来龙去脉，最后讲取舍与边界。
- 保持克制、平实、有思辨密度，**不要强行抒情或堆砌“浪漫”“温柔的童话”等浮夸腔调**；使用真实的代码、目录和流程，避免“最佳”“完美”“终极”等夸张表述。
- **不要把文章元说明（如“本文核心母题”“技术是切口，人文是落点”等写作提纲式自白）包装成卡片或弹窗塞进正文**。
- **专有名词要先铺垫、扣主旨**：不要突兀甩出未经铺垫的冷僻缩写或术语；正文先用平实的话说明它与主旨的关系，细节拆解可收纳进 `<Dialog>` 或 `<DeepDive>`，兼顾大众可读性与技术深度。
- **注意隐私边界**：举例时保持通用（如直接写“坐地铁”“买菜”），不要在无必要的情况下反复绑定特定城市或泄露作者个人身份信息。
- 代码块标注语言；中文与英文、数字之间留空格。

## 8. 提交前内容校验

首次使用：`python -m pip install -r tools/requirements.txt`，再运行 `python tools/install-hooks.py`。
手动校验：`python tools/content_contract.py`；检查待提交内容：追加 `--staged`。
钩子检查完整暂存区；CI 和网站导入前使用相同校验器。缺少 slug、重复 slug/URL、保留路由冲突或分类索引缺失时拒绝提交/导入。
README、AGENTS、CLAUDE 等说明文件不作为文章。修改它们仍会产生 push webhook，网站收到通知后忽略对应文件。
本地钩子可被绕过，远端需将 CI 的 `Content contract` 设为 main 的必需合并检查；不要直接推送绕过检查。
