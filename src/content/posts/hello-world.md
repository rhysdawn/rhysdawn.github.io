---
title: 你好，世界
pubDatetime: 2026-12-12T10:00:00+08:00
featured: true
draft: false
tags:
  - 随笔
description: 博客的第一篇文章，记录这个站点的搭建方式。
---

这是用 [AstroPaper](https://github.com/satnaing/astro-paper) 搭建的第一篇文章。

## 怎么写文章

在 `src/content/posts/` 下新建一个 `.md` 文件，填好 frontmatter 即可：

```md
---
title: 文章标题
pubDatetime: 2026-12-12T10:00:00+08:00
tags:
  - 标签
description: 文章摘要
---

正文内容。
```

提交并推送到 `main` 分支后，GitHub Actions 会自动构建并发布到 <https://rhysdawn.github.io>。

## 本地预览

```bash
pnpm dev
```
