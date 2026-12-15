# Blog Content

[Stillwater](https://github.com/yitom486/stillwater)（公开阅读站 `https://ty1547.com`，承接自原 `blog_fr`）的文章内容仓库。

合并或推送到 `main` 分支后，本仓库的 GitHub Actions（[.github/workflows/validate-content.yml](.github/workflows/validate-content.yml)）会先运行 `Content contract` 校验；校验通过后向 `yitom486/stillwater` 发送 `content-updated` 事件（`repository_dispatch`），触发 Stillwater 检出本仓库、在构建期编译全部文章与静态资源，并部署到 Cloudflare Workers。网站只单向读取本仓库，没有后台管理编辑，也不会回写或推送本仓库。

只有 `status: published`（且所属专栏未设为 `hidden: true`）的文章才会公开显示；草稿请显式写 `status: draft`。本仓库使用 `.content-contract.json` v1 显式 `slug` 与中文专栏目录协议。

## 目录结构

```text
blog-content/
├── articles/                     # 「专栏专题」
│   └── <专栏目录>/
│       ├── index.md              # 专栏元数据与介绍
│       ├── 01-<文章>.md          # 文章
│       ├── 01-<文章>.summary.yaml # 同名四语阅读摘要
│       └── assets/               # 图片、图标（也可以叫 media/）
├── ideas/                        # 「想法流」
│   └── <专栏目录>/ ...
├── .agent/skills/                # 写作辅助技能（frontmatter、专栏元数据）
├── AGENTS.md / CLAUDE.md         # AI 助手的写作与上传规则
└── README.md
```

- 一级目录决定内容类型，只能是 `articles` 或 `ideas`。
- 二级目录是专栏，可以使用中文名；分类地址取自该目录 `index.md` 的显式 slug，与目录名解耦。
- 文章只放在专栏目录的第一层；子目录（`assets/`、`media/`）只放图片。

各类型下的专栏清单见 [articles/README.md](articles/README.md) 和 [ideas/README.md](ideas/README.md)。

## 哪些文件会被构建

| 文件 | 处理方式 |
| --- | --- |
| `<类型>/<专栏>/*.md`、`*.mdx` | 编译为文章（`.md` 由 `@tanstack/markdown` 解析；`.mdx`、设 `enable_jsx: true` 或含数学公式的文章在构建期由 `@mdx-js/mdx` 预编译） |
| `<类型>/<专栏>/*.html` | Stillwater 构建期支持独立 `.html` 交互文章（支持 `<!-- --- ... --- -->` 注释包裹 frontmatter，以沙箱 `iframe` 展示；注意 `tools/content_contract.py` 当前只校验 `.md`/`.mdx`） |
| `<类型>/<专栏>/index.md` | 编译为专栏元数据与介绍 |
| 文章或 `index.md` 引用的本地图片 | 构建期按内容哈希复制到 `/content-media/` 并自动重写引用 |
| `README`、`AGENTS`、`CLAUDE`、`LICENSE`、`CONTRIBUTING`、`CHANGELOG`（任意层级，不区分大小写） | **跳过** |
| 以 `.` 开头的文件或目录（`.agent/`、`.claude/`、历史遗留的 `.gitops_last_sync`） | **跳过** |

> 根目录或过深目录中的文章 Markdown 会被校验拒绝；说明类文档请使用上面的文件名。修改 `README`、`AGENTS` 等说明文件并推送到 `main` 仍会触发工作流，但 Stillwater 构建期会跳过这些文件，不会将其发布为文章。

## 写作与上传流程

### 首次准备

在当前内容仓库根目录执行（需要 Python 和 Git）：

```powershell
python -m pip install -r tools/requirements.txt
python tools/install-hooks.py
python tools/content_contract.py
```

每次新克隆都要安装本地钩子。重复文章 slug、同板块重复分类 slug、缺少 slug 或索引、路由冲突都会阻止提交。钩子可以绕过，因此远端还应将 CI 的 `Content contract` 配置为必需合并检查。仅有工作流文件不等于已经配置分支保护。

### 新建文章

例如新建 `ideas/比特漫笔/我的第一篇文章.md`，图片放在同一分类的 `assets/` 中：

```text
ideas/比特漫笔/
├── index.md
├── 我的第一篇文章.md
└── assets/我的第一篇文章-封面.png
```

文章内容示例：

```markdown
---
title: 我的第一篇文章
slug: my-first-article
author: tomyi
status: draft
summary: 一句话介绍文章。
cover: assets/我的第一篇文章-封面.png
tags:
  - 随笔
---

# 我的第一篇文章

这里写正文。
```

`slug` 使用小写英文字母、数字和连字符，文章在整个仓库内唯一；文件名和目录名可以用中文。现有文章改名或移动时保留原 `slug`，避免改变链接。`author` 为约定保留字段（默认 `tomyi`），Stillwater 无后台用户系统，不校验用户表；`tags` 须写成 YAML 列表；Stillwater 未写 `status` 时默认按 `draft` 处理，公开发布务必显式写 `status: published`。

检查并提交（示例只添加本篇文章和封面）：

```bash
python tools/content_contract.py
git add -- "ideas/比特漫笔/我的第一篇文章.md" "ideas/比特漫笔/assets/我的第一篇文章-封面.png"
python tools/content_contract.py --staged
git commit -m "feat(content): 新增我的第一篇文章"
```

本地提交不会触发上线，也不会改变网站。确认要发布时，将 `status` 改为 `published`，提交后推送分支或通过 PR 合并到 `main`。待本仓库 `Validate content` 工作流通过并触发 Stillwater 的 `Deploy Stillwater` 工作流完成后，变更即上线。

### 本地预览

如果本地已检出 [Stillwater](https://github.com/yitom486/stillwater) 仓库（默认自动探测同级目录 `../blog-content`），可在 Stillwater 目录执行：

```bash
bun run dev
# 或显式指定本仓库路径
CONTENT_DIR=/path/to/blog-content bun run dev
```

### 单篇文章封面与分类封面

| 写在哪里 | 作用 |
| --- | --- |
| 分类 `index.md` 的 `cover` | 分类卡片 / 分类页封面 |
| 文章 `.md` 的 `cover` | 文章列表卡片、文章详情页、分享预览图 |
| 正文 `![说明](assets/图片.png)` | 正文内图片，不会自动成为封面 |

文章没有填写 `cover` 时不显示文章封面，也不会自动继承分类封面。路径相对于当前文章文件，必须指向实际存在的本地文件；新文章不要填写历史字段 `cover_media_id`。

构建时，Stillwater 会读取相对路径引用的本地图片，按内容 SHA-256 哈希复制到静态资源目录 `/content-media/<文件名>-<哈希>.<扩展名>` 并重写路径（SVG 原样输出）。封面不需要再插入正文，避免显示两次；替换或更新图片内容后，会在下次构建部署时自动生成新哈希并生效。历史文章中残留的 `cover_media_id` 等旧字段在 Stillwater 中已不再作为封面来源，无需批量清理，替换为新封面时直接更新 `cover` 路径即可。

### 修改、下线与新增分类

- 修改文章：编辑原文件并保留 `slug`，校验通过后提交。
- 下线文章：改为 `status: draft`（或 `archived`）；删除源文件会在下次构建部署后从站点移除，请谨慎使用。
- 新建分类：在中文分类目录中创建 `index.md`，至少填写 `title` 和显式 `slug`，完整模板见 [AGENTS.md](AGENTS.md)。分类 `slug` 在同一板块（`articles` / `ideas`）内唯一。
- 图片、文章源码和同名阅读摘要一起提交。普通部署不调用模型。

## 文章页的 AI 摘要

写文章的助手在定稿后通读全文，在同一目录把原文件的扩展名换成 `.summary.yaml`，创建或更新这份摘要。示例见 [三角形的四语摘要](ideas/数海拾贝/一个三角形要滚多远才会变成圆.summary.yaml)。文章改名或移动时，摘要也一起改名或移动。

- `model` 记录实际写摘要的助手或模型身份。`author` 是摘要署名，默认与 `model` 相同，也可使用用户明确指定的笔名。不同助手各署其名。第一人称随笔中的“我”仍指原文叙述者。保留原文的作者与用于列表和搜索的 `summary`。
- `locales` 下用 `zh`、`en`、`ja`、`ko` 四个多行文本块写 Markdown。数学使用 `$...$` 或 `$$...$$`，在 YAML 的 `|-` 块中原样保留反斜杠。
- `sourceSha256` 对应完整原文文件，按 UTF-8、LF 换行计算。原文更新后先核读修改摘要，再用下方命令取得新校验值。发布时若没有有效摘要或匹配的备用缓存，页面会隐藏摘要入口。

```bash
python3 -c 'import hashlib, pathlib, sys; print(hashlib.sha256(pathlib.Path(sys.argv[1]).read_text(encoding="utf8").encode()).hexdigest())' "ideas/数海拾贝/一个三角形要滚多远才会变成圆.html"
python3 tools/content_contract.py
```

## 相关文档

- [AGENTS.md](AGENTS.md)：文章、专栏、图片与写作风格规则
- [.agent/skills/blog-post-frontmatter](.agent/skills/blog-post-frontmatter/SKILL.md)：文章 frontmatter 字段详解
- [.agent/skills/category-metadata](.agent/skills/category-metadata/SKILL.md)：专栏 `index.md` 字段详解
- [.agent/skills/mdx-components](.agent/skills/mdx-components/SKILL.md)：MDX 交互组件与排版原语指南

## 快速检查

```bash
python -m pip install -r tools/requirements.txt
python tools/install-hooks.py
python tools/content_contract.py
```

提交钩子检查暂存区，CI 检查提交快照，Stillwater 构建前也会执行同样的 `.content-contract.json` v1 校验；纯本地校验，不依赖数据库或网络。
