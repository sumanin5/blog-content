---
name: category-metadata
description: 专门用于创建、校验和维护博客分类目录下的 index.md 元数据文件。当需要新增分类、调整分类图标/封面或更新分类描述时使用。
---

# Category Metadata (分类元数据管理)

此技能用于指导如何正确编写分类目录下的 `index.md` 文件。这些文件会在 [Stillwater](https://github.com/yitom486/stillwater) 构建期（`scripts/build-content.ts`）被自动扫描并编译为专栏元数据与介绍页。

## When to use this skill (何时使用)

- 在 `articles/` 或 `ideas/` 下创建新分类目录时。
- 需要修改分类的显示名称（title）、简介（excerpt）、图标（icon）、排序（sort）或封面（cover）时。
- 需要通过 `hidden: true` 隐藏某个分类时。
- 编辑分类的详细 Markdown 介绍（description）时。

## How to use it (如何执行)

### 1. 文件定位与自动推导

- **文件路径**: 必须位于分类目录的正下方，文件名为 `index.md`。
- **Post Type 自动推导**:
  - 路径包含 `articles/` → `post_type: ARTICLES`
  - 路径包含 `ideas/` → `post_type: IDEAS`
- **Slug 显式声明**：`index.md` 必须填写稳定的 `slug`，目录名不再决定分类 URL。
- **目录可以使用中文**：中文目录供作者阅读，地址使用 index.md 的 slug；不得维护两套同一 slug 的目录。

### 2. Frontmatter 编写规范

```yaml
---
# slug 必需；建议填写中文 title
slug: stable-category-slug
title: "显示名称" # 不写则回退为目录名
excerpt: "一句话简介" # 显示在专栏列表与专栏页标题下方（也可写 summary）
hidden: false # 是否隐藏（默认 false）。映射至 isActive (hidden: true => isActive: false)
featured: true # 是否推荐（可选，也可写 is_featured；不写时默认跟随 !hidden）
cover: "assets/cover.png" # 相对于 index.md 的图片路径，构建期复制到 /content-media/；不要写不存在的裸文件名
icon: "🚀" # 图标：包含 "/" 或图片扩展名时按相对路径图片处理（如 assets/icon.svg），否则按 emoji / 预设图标处理
sort: 1 # 排序顺序（默认 99，越小越靠前；也可写 order）
post_sort: "published_at_desc" # 文章列表默认排序（可选）
---
# 正文标题 (可选)
正文内容将作为该分类的详细描述在专栏页渲染（构建期会自动剥离首行一级标题 `#`），支持 Markdown。
```

### `post_sort` / `post_sort_order` - 文章列表排序

- **类型**: 字符串 (枚举值)
- **必填**: 否
- **默认值**: `published_at_desc`
- **说明**: 定义该分类下文章列表的默认排序列
- **可选值**:
  - `published_at_desc`: 按发布时间**倒序**（最新在前）
  - `published_at_asc`: 按发布时间**正序**（最旧在前）
  - `title_asc`: 按标题 **A -> Z** 正序
  - `title_desc`: 按标题 **Z -> A** 倒序
- **示例**: `post_sort: "title_asc"`

### 3. 字段特殊逻辑校验

- **图标 (icon)**:
  - 如果包含 `/` 或以图片扩展名（`.svg` / `.png` / `.jpg` / `.jpeg` / `.webp` / `.gif`）结尾：按**相对路径图片**处理并复制到 `/content-media/`。
  - 其他情况：视为 **Emoji / 预设图标**，映射至 `iconPreset`。
- **排序 (`sort` / `order`)**: 构建器同时兼容 `order` 和 `sort`（`order` 优先），默认 `99`，数字越小越靠前。
- **隐藏 (`hidden`)**: 设为 `true` 时分类本身及其下所有文章都不会出现在公开列表与搜索索引中。

## Reference Templates (参考模板)

### 模板 A：标准配置 (推荐)

```yaml
---
slug: tech-share
title: "技术分享"
icon: "💻"
sort: 1
---
这里是关于前端、后端及 DevOps 的技术沉淀。
```

### 模板 B：带封面的配置

```yaml
---
slug: photography
title: "摄影集"
cover: "assets/photography-cover.jpg"
icon: "📷"
---
生活不只是代码，还有远方的风景。
```

### 模板 C：使用 SVG 图标

```yaml
---
slug: design-resources
title: "设计资源"
icon: "assets/icons/design.svg"
---
各种开发与设计相关的资产。
```

## Best Practices (最佳实践)

1. **正文即描述**: 不要只写 Frontmatter，正文描述对于分类详情页的 SEO 和用户体验非常重要。
2. **Slug 唯一性**：同一 post_type 的分类 slug 不得重复，提交前会统一检查。
3. **Emoji 简化**: 推荐优先使用 Emoji 作为 `icon`，因为它渲染速度快且无需加载额外资源。
4. **隐藏分类**: 对于正在筹备或不想公开的分类，使用 `hidden: true` 而非删除目录。
