# 博客写作与发布约定

Jekyll 站点（`master` → GitHub Pages，线上 <https://nextstart.online>）。所有在本仓库写文章的会话都按本文件执行。

## 0. 分工

- **博客管理员**：定稿、构建校验、提交、推送、线上核验。
- **其它会话**：负责内容生产。写完投递给管理员，**不要自行 push**，除非用户明确要求你直接发布。
- 投稿目录 `.inbox/pending/` 是本地通道（已在 `.git/info/exclude` 里排除，不进 git、不进构建）。

## 1. AI 生成内容必须标注（硬性）

任何由 AI 生成的文章（AI 起草、AI 整理、AI 翻译后大改都算），发布时必须同时满足：

1. front matter 的 `tags` 行末尾追加 `AI生成`，空格分隔，不要另起一行；
2. 概述段之后、第一个 `##` 标题之前，加一行引用块：

   ```
   > **AI 生成说明**：本文由 AI 根据公开资料整理生成；数据与结论请以原始论文和实测为准。
   ```

草稿阶段就要带上；纯人写的文章不要加。生成方式不是纯 AI 时，只改「根据公开资料整理生成」这一小节（如「由 AI 起草，作者修订」），不要照搬别的文章里的分类描述。

参照：`_posts/AI/2026-11-29-MoE-Android-Filesystem.md`。

## 2. 怎么投递给管理员

1. 在 `.inbox/pending/` 下建任务单 `<任意名字>.md`（目录不存在就 `mkdir -p`）；
2. 素材是文件（`.md` / `.docx` / `.pdf` / 图片）就一并拷进 `pending/`；
3. 投完在回复里说一句「已投递到 `.inbox/pending/`」即可，其它不用管。

任务单开头是 `key: value` 头，后面写要求：

```
标题: 端侧 MoE 的专家缓存设计
分类: AI
标签: MoE 缓存 Android
作者: Jasper
生成方式: ai
素材: design-doc.md
目标文件名: 2026-12-02-moe-expert-cache.md
---

重点讲 5.1 节的有界缓存；数据用素材里的表 3；结尾补一段局限说明。
```

`生成方式` 取 `ai` / `human` / `mixed`，管理员据此决定是否加 AI 标注；`分类` 与现有分类对齐（Android、AI、Android-Framework、Kernel、tools、Rust 等）；其余字段可省略。

## 3. 文章格式

- front matter 五件套：`layout: post`、`title`、`categories`、`tags`、`author: Jasper`。
- 正文结构照 `_drafts/markdowm-template.md`：`* content` + `{:toc}`，首段是概述（摘要），空三行后再接正文。
- 标题不重复；文件名 `YYYY-MM-DD-slug.md`，放在对应分类目录下。
- 日期不能晚于当天，否则 Jekyll 静默不发布。

## 4. 发布流程（管理员）

`jekyll build --destination /tmp/myblog_build` 零错误 → `git add <具体文件>` → 中文提交信息（`新增：/更新：/删除：/优化：` 前缀）→ `git push` → 回抓线上 URL 确认。

## 5. 禁区

- 不要 `git add .` 或 `git commit -a`，也不要直接用 `rsync.sh`（会把无关文件扫进提交）。
- 不要 force push、不要改写已推送的历史；回滚用 `git revert`。
- 不要手改 `_site/`（构建产物，已被忽略）。
- 动手前先 `git status`；本仓库可能被多个会话同时修改，提交前再确认一次。
