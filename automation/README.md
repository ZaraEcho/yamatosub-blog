# YamatoSub 自动博客投递

V3.2.3 提供 `/api/internal/blog-import`，用于把 Codex / ChatGPT 云端任务生成的文章安全导入博客。

推荐链路：Codex / ChatGPT Plus 云端定时任务 → GitHub `automation/blog-inbox/*.json` → GitHub Action → YamatoSub 导入接口 → 草稿。

## 文章 JSON 格式

```json
{
  "title": "SRT 字幕时间轴不准确怎么办？",
  "slug": "fix-srt-subtitle-timeline",
  "excerpt": "介绍字幕整体提前或延后时的检查与修复方法",
  "content": "<h2>...</h2><p>...</p>",
  "category": "字幕教程",
  "tags": ["SRT", "时间轴", "字幕教程"],
  "seoTitle": "SRT 字幕时间轴不准确怎么办？| 大和字幕",
  "seoDescription": "...",
  "source": "codex-scheduled-task"
}
```

正文使用受限 HTML，站点导入时仍会再次清洗。重复 slug 或重复标题会被拒绝。

## GitHub Secrets

- `YAMATOSUB_BLOG_IMPORT_URL`: 例如 `https://www.yamatosub.com/api/internal/blog-import`
- `YAMATOSUB_BLOG_IMPORT_TOKEN`: 在 Admin → 博客与 SEO 内容 → AI 自动内容入口生成

建议先把“导入后状态”设置为“仅保存草稿”，观察两周后再决定是否自动发布。

## Dot 四语言批次（官网多语言导入版本部署后使用）

每篇一个 YYYY-MM-DD-<slug>.json，简中沿用上面的字段，额外增加 translations 对象，键为 zh-TW、ja、en。每个译文必须且只能包含 title、excerpt、content、seoTitle、seoDescription，均为非空字符串。content 为受限 HTML，译文纯文本至少 300 字符；简中遵循后台最低值。共享 slug、分类、标签、封面，不传 sourceKey。未带 translations 的旧稿仍按原流程处理。

同一北京时间日期最多 4 篇（scripts/blog-validation.mjs 的 DAILY_LIMIT），同一 PR 新增 1–4 份文件并逐一更新 seo-topics.json 对应 pending 项的 status、usedAt、articleSlug。最新 main 上通过校验后才可合并。每篇四语言一起成功或回滚。遵从后台导入状态；draft 不等于发布。先核对失败项在后台是否存在，禁止盲目重发已成功稿件。
