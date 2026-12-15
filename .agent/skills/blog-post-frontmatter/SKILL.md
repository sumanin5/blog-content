---
name: blog-post-frontmatter
description: 生成、校验和更新博客文章的 YAML Frontmatter 元数据（以 Stillwater 构建脚本与内容合约的实际解析规则为准）。当创建新文章或优化 SEO 信息时使用。
---

# Blog Post Frontmatter 规范

此技能定义了本工作区内博客文章（`.md` / `.mdx` / 独立 `.html`）必须遵守的 Frontmatter 元数据标准。

## 适用场景

- 创建新的博客文章（`.md` / `.mdx`）时。
- 需要补充或优化文章的 SEO 信息（`meta_title`、`meta_description`、`meta_keywords`）时。
- 检查文章格式是否合规时。

## 核心规则（以构建脚本的实际行为为准）

解析与校验逻辑见本仓库 `tools/content_contract.py` 与 [Stillwater](https://github.com/yitom486/stillwater) 仓库 `scripts/build-content.ts`，与仓库根目录 `AGENTS.md` 保持一致。

1. **`slug` 必需**：显式稳定、全仓库文章唯一（小写字母、数字和连字符，最多 200 字符），移动目录时保留。
2. **`status` 强烈建议显式填写**：支持 `published` / `draft` / `archived`。Stillwater 未写 `status` 时默认按 `draft` 处理，公开发布**务必显式写 `status: published`**。
3. **`author` 可选（约定保留 `tomyi`）**：Stillwater 无后台用户系统，不校验用户表。
4. **单向构建**：网站只在构建期读取本仓库，不回填、不写文件、不推送。新文章不要添加原 `blog_fr` 数据库 ID；分类身份取自同目录 `index.md` 的显式 `slug`。
5. **内容类型和专栏由目录决定**：`articles/<专栏>/` 或 `ideas/<专栏>/`，frontmatter 里的 `type` 不起作用，不用写。

## 最小模板（想法流常用）

```yaml
---
author: tomyi
slug: my-stable-article
status: published
---
```

标题取文件名，发布时间从 Git 提交历史推断，摘要从正文自动截取。

## 推荐模板（专栏系列文章）

```yaml
---
title: "09-文章主标题"
author: tomyi
slug: my-stable-article
status: published
summary: "80–120 字的中文摘要，用于列表卡片与搜索结果。"
tags:
  - FastAPI
  - Python
meta_title: "SEO 标题 | 专栏名"
meta_description: "SEO 描述，包含核心关键词。"
meta_keywords: "关键词1, 关键词2"
cover: assets/article-cover.png
is_featured: false
---
```

## 字段详解

| 字段 | 必需 | 不写时 / 说明 |
| :--- | :--- | :--- |
| `slug` | **是** | 显式稳定 URL 标识（小写字母、数字和连字符，最多 200 字符），全仓库文章唯一，移动时保留 |
| `status` | 建议 | 支持 `published` / `draft` / `archived`。Stillwater 未写时默认按 `draft` 处理；公开发布请显式写 `status: published` |
| `author` | 否（约定） | 约定保留 `tomyi`；Stillwater 无用户表校验 |
| `title` | 否 | 使用文件名（不含扩展名；独立 `.html` 会先尝试提取 `<title>`）。专栏系列建议带 `NN-` 编号前缀 |
| `date` / `published_at` | 否 | `published_at` 优先于 `date`；无时区按北京时间解析，未来日期会定时发布；不写时从 Git 提交历史推断创建时间。支持 `2026-12-01`、`2026-12-01 09:00:00`、`2026-12-01T09:00:00+08:00`，避免 `2026/12/01` |
| `summary` / `excerpt` | 否 | 也可写 `description`；不写则从正文自动截取 |
| `tags` | 否 | **必须写成 YAML 列表**（Stillwater 不解析逗号分隔字符串）。尽量复用已有标签 |
| `cover` / `image` | 否 | 相对于当前文件的本地图片路径（如 `assets/x.png`），构建时按内容哈希复制到 `/content-media/`。**不要写不存在的裸文件名** |
| `meta_title` / `meta_description` / `meta_keywords` | 否 | 可选的 SEO 字段；未填时分别回退为 `title`、`summary`/`excerpt` 与 `tags` 拼接 |
| `featured` / `is_featured` | 否 | 默认 `false`，是否首页推荐 |
| `enable_jsx` | 否 | 默认 `false`（`.mdx` 文件自动启用）；只有使用 JSX 组件时才设为 `true`，普通 Markdown、数学公式与 Mermaid 不需要 |
| `render_mode` | 否 | 仅独立 `.html` 交互文章有效，可选 `immersive`（默认）或 `fullpage` |
| `author_id` / `category` / `category_id` / `cover_media_id` | 历史遗留 | 原 `blog_fr` 数据库字段，Stillwater 不再将其作为权威来源；新文章不要填写 |

`hidden`、`post_sort`、`sort`、`icon` 是专栏 `index.md` 的字段，写在文章里不起作用，见 `category-metadata` 技能。

## `summary` 撰写规范（硬性写作要求）

**核心原则：`summary` 写的是文章的“主旨”，绝不是“写作思路”或“行文大纲”。**

`summary` 直接展示在博客列表卡片上，必须当作全文核心命题与思想判断的凝练表达来写：

1. **只写文章主旨与核心观点（80–130 字）**：用自然、克制、有思考密度的书面中文，直接说出文章真正立住的观点与问题张力。
2. **严禁写成写作思路 / 目录报菜名**：绝对禁止“本文从 A 出发，穿过 B、C、D，再走向 E……”“文章先分析……再探讨……最后落脚于……”“结合某某组件展示了……”这类交代写作步骤的流水账。
3. **不要以开篇典故或零散例子领跑**：开头的引子、小说情节或单个生活比喻属于正文叙事，不要堆进 `summary`，直接提炼背后的主旨。
4. **区分 `summary` 与 `meta_description`**：`summary` 写给读者看主旨；`meta_description` 服务于搜索引擎，可适度包含检索关键词，但也应简洁自然。

**反面示例（禁止）**：
> 从杭州地铁图与深夜一句“晚安”出发，穿过硅片通天塔、抽象泄漏与复杂性分工，再走向科学模型与绩效报表背后的隐性现实……

**正面示例（推荐）**：
> 人的大脑如此有限，却能建造并驾驭远超自身理解能力的庞大系统，靠的就是“抽象”——有目的地遗忘无关细节，把复杂性一层层封装起来交给前人与底座承担。它不是单纯的谎言，而是一份有边界的承诺：人类文明之所以能不断累积，正是因为每个人都不必从零理解一切；但也正因如此，我们才更要时刻记得，手里的模型永远不等于世界的全部。

## 分类索引（Category Index）的特殊处理

### 什么是分类索引？

每个分类目录下的 `index.md` 文件是分类索引，用来展示该分类的说明、覆盖图和内容组织。

**示例路径**：
- `articles/FastAPI工程化实践/index.md`
- `articles/Django风格指南/index.md`

### 分类索引中的链接处理

#### 链接自动转换 ✅

分类索引中的**相对链接会被自动转换为绝对 URL**：

```markdown
# ❌ 不要这样写（虽然也能工作，但依赖自动转换）
- [FastAPI 01](./01-how-to-structure-fastapi-projects.md)

# ✅ 系统会自动将上面的链接转换为：
- [FastAPI 01](/posts/articles/how-to-structure-fastapi-projects-ee32vp)
```

#### 工作原理

当 Stillwater 构建内容（`scripts/build-content.ts`）时：
1. 扫描所有内容文件并先建立「源文件相对路径 → 线上 URL」映射表 `sourceToUrl`
2. 识别各专栏目录下的 `index.md` 为分类索引
3. 正文（含文章正文）中的相对文章链接由 `rewriteMarkdownLinksAndImages()` 自动重写为对应的 `/posts/<type>/<slug>` 绝对 URL
4. 产出编译后的静态分类数据与文章数据，打包进 Cloudflare Workers 部署产物

### 最佳实践

#### ✅ 推荐方式：使用相对链接

在分类索引中使用**相对路径**，让系统自动转换：

```markdown
## 系列文章

### 基础篇
- [第一篇介绍](./01-introduction.md)
- [第二篇高级](./02-advanced.md)

### 进阶篇
- [优化技巧](./03-optimization.md)
```

**优点**：
- 链接在文件系统中有效，开发时易于验证
- 系统转换相对文章链接；作者必须显式维护稳定 slug
- 即使重新组织目录结构，相对路径仍有效

#### ❌ 不推荐方式：硬编码绝对 URL

```markdown
# 不要这样做（slug 可能变化）
- [文章](./posts/articles/some-random-slug-abc123)
```

### 故障排查

**问题**：正文或分类索引中的链接显示为相对路径而不是线上 URL

**可能原因**：
1. 目标文件路径拼写有误（或大小写、中文目录名不匹配）
2. 链接格式不符合 Markdown 标准（如缺少 `]`）
3. 目标文件缺少合法的显式 `slug` 或不在本仓库对应路径下

**解决方案**：
1. 运行 `python tools/content_contract.py` 确认全部文章与分类索引通过校验
2. 检查链接格式是否为 `[text](./file.md)` 且目标文件存在
3. 在本地 `stillwater` 仓库中运行 `bun run content:build` 或 `bun run dev` 验证链接重写结果
