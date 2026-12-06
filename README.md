# Jackey's Blog

## 新环境准备

在仓库根目录运行以下命令，检出当前站点使用的 PaperMod 主题，并查看本机的 Hugo 版本。本项目已用 Hugo 0.171.1 验证。

```sh
git submodule update --init --recursive
hugo version
```

## 写一篇草稿

```sh
hugo new content posts/my-first-post.md
```

把 `my-first-post` 换成文章的网址短名。打开生成的 `content/posts/my-first-post.md`，把 `title` 改为中文标题，在第二个 `---` 后写 Markdown 正文。`summary`、`categories` 和 `tags` 可以按需填写。写作时保留 `draft: true`。

```sh
hugo server -D
```

打开终端显示的本地地址，从首页或「文章」进入草稿。保存文件后，页面会自动刷新。按 `Ctrl+C` 停止预览。

把草稿保存为一次独立提交：

```sh
git add -- content/posts/my-first-post.md
git commit -m 'content: 添加第一篇文章草稿'
```

## 定稿与构建

将文章的 `draft` 改为 `false`，检查 `date` 是预期的发表时间，再运行正式构建。

```sh
hugo --minify
```

输出位于 `public/`。检查文章页 `public/posts/my-first-post/index.html` 后，将定稿单独提交。若想确认所有待发布页面，可在空目录做一次构建，避免先前预览留下的文件干扰判断。

```sh
output_dir=$(mktemp -d)
hugo --minify --destination "$output_dir"
ls "$output_dir/posts/"
```

```sh
git add -- content/posts/my-first-post.md
git commit -m 'content: 定稿第一篇文章'
```
