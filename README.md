# Jackey's Blog

[Jackey's Blog](https://sweetyou.cn/) 是一个记录技术笔记与日常见闻的中文静态博客。文章用 Markdown 编写，由 Hugo 和 PaperMod 主题生成网页。读者可以按分类、标签或归档浏览，也可以搜索标题、摘要和正文。

## 本地预览

准备好 Git 和 Hugo（本站已用 `0.171.1` 验证），然后在仓库根目录运行：

```sh
git submodule update --init --recursive
hugo version
hugo server -D
```

第一条命令会检出仓库指定版本的 PaperMod 主题。打开终端显示的本地地址；`-D` 会让草稿也出现在预览中。保存 Markdown 后页面会自动刷新，按 `Ctrl+C` 停止服务。

## 写一篇文章

```sh
hugo new content posts/my-first-post.md
```

将 `my-first-post` 换成文章的网址短名。打开生成的 `content/posts/my-first-post.md`，把 `title` 改成中文标题，按需填写 `summary`、`categories` 和 `tags`，在第二个 `---` 后写正文。保留 `draft: true`，即可在本地 `/posts/my-first-post/` 查看草稿。

## 定稿与构建

将 `draft` 改为 `false`，确认 `date` 是预期的发表时间（站点时区为 `Asia/Shanghai`）。运行正式构建：

```sh
hugo --minify
```

可部署的静态文件位于 `public/`，无需提交到 Git。若要确认某篇文章是否会发布，请构建到一个空目录，避免检查到先前预览留下的文件：

```sh
out=$(mktemp -d)
hugo --minify --destination "$out"
ls "$out/posts/my-first-post/index.html"  # 换成实际短名；已到发表时间的定稿应存在
```

## Git 提交规范

每完成并验证一件独立事项，就将相关文件单独提交到 Git。例如，草稿写完后提交一次；之后定稿并通过正式构建，再提交一次：

```sh
git add -- content/posts/my-first-post.md
git commit -m 'content: 添加第一篇文章草稿'

# 定稿并验证后
git add -- content/posts/my-first-post.md
git commit -m 'content: 定稿第一篇文章'
```
