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

## 自动部署

推送到 `main` 会触发 GitHub Actions 构建并发布博客。也可在 **Actions → Deploy Blog → Run workflow** 选择 `main` 手动运行。两种方式都使用 Hugo `0.171.1` 构建正式产物，再通过 SSH 和 rsync 同步到服务器。

1. 在服务器上安装 `rsync` 3.x 并创建站点目录，例如 `/var/www/blog`。使用专用 SSH 部署账号，将其写权限限制在该站点目录，并在该账号的 `authorized_keys` 中添加部署公钥。将 `https://sweetyou.cn/` 的站点根目录指向该路径，确保 Web 服务能读取文件。GitHub 托管 runner 需要能连接服务器的 SSH 端口。
2. 在仓库的 **Settings → Environments** 创建 `production`，将部署分支限制为 `main`，并配置以下变量和密钥。

   | 类型 | 名称 | 值 |
   | --- | --- | --- |
   | Variable | `DEPLOY_HOST` | SSH 主机名或 IP 地址 |
   | Variable | `DEPLOY_USER` | SSH 部署账号 |
   | Variable | `DEPLOY_PORT` | SSH 端口，留空时使用 `22` |
   | Variable | `DEPLOY_PATH` | 服务器上已创建的站点绝对路径，例如 `/var/www/blog` |
   | Secret | `DEPLOY_SSH_KEY` | 部署账号的专用 SSH 私钥，须支持无交互登录 |
   | Secret | `DEPLOY_KNOWN_HOSTS` | 从服务器控制台等可信渠道核对过的 `known_hosts` 条目。非默认端口使用 `[主机]:端口` 格式 |

3. 首次运行后，在 Actions 中确认构建和上传均成功，再访问首页、`/about/` 和 `/index.json` 核对发布结果。

同步会更新生成的文件，并保留服务器上独有的文件。文章删除、改名或改回草稿后，请清理远端对应的旧页面，否则原网址仍可能访问。

## Git 提交规范

每完成并验证一件独立事项，就将相关文件单独提交到 Git。例如，草稿写完后提交一次；之后定稿并通过正式构建，再提交一次：

```sh
git add -- content/posts/my-first-post.md
git commit -m 'content: 添加第一篇文章草稿'

# 定稿并验证后
git add -- content/posts/my-first-post.md
git commit -m 'content: 定稿第一篇文章'
```
