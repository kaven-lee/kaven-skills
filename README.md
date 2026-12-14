# kaven-skills

可安装到 Cursor、Claude Code、Codex 的 agent skills。

## 安装

```bash
npx skills add kaven-lee/kaven-skills
```

## Skills

| Skill | 用途 |
| --- | --- |
| `resolve-merge-conflicts` | 读取当前分支和合并来源，解决已经出现的冲突。行为取舍先问，再改文件 |
| `i18n-next-intl` | 做需求时把用户可见文案写入 `messages/en` 和 `messages/zh-cn`，外链用 next-intl rich 标签，并列出本次文案表 |
