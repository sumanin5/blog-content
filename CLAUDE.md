# CLAUDE.md

本仓库的写作与上传规则统一维护在 AGENTS.md，修改规则时只改那一份。

@AGENTS.md

## Claude Code 补充

- 新建文章、专栏或使用 MDX 交互组件前，先读对应的技能：`.agent/skills/blog-post-frontmatter/SKILL.md`、`.agent/skills/category-metadata/SKILL.md`、`.agent/skills/mdx-components/SKILL.md`。
- `git push` 等于线上发布：完成修改后先向用户展示改动清单，得到确认再推送。
- `.claude/` 是本地配置目录，含凭据，不要读取其中的密码，也不要提交。
