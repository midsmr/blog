# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 开发与验证

在仓库根目录运行。本站已用 Hugo 0.171.1 验证。

```sh
git submodule update --init --recursive    # 首次检出或主题版本变动后，同步 PaperMod
hugo new content posts/my-first-post.md    # 从文章原型创建草稿
hugo server -D                             # 本地预览，包含草稿
hugo --minify                              # 正式构建到 public/，不含草稿
```

本站没有独立的 lint、自动化测试或单测命令。验证单篇文章时，用 `hugo server -D` 打开 `/posts/my-first-post/`（换成实际短名）。验证正式输出时，构建到新目录，避免把 `public/` 中残留的草稿误判为已发布：

```sh
out=$(mktemp -d)
hugo --minify --destination "$out"
```

定稿后检查 `$out/posts/<短名>/index.html`；涉及搜索时也检查 `$out/index.json`。`public/` 是构建产物，不是内容源。

## 内容与渲染

- `hugo.yaml` 连接中文站点配置、菜单和 PaperMod 主题。`themes/PaperMod` 是锁定版本的 Git 子模块；要覆盖模板，在站点 `layouts/` 下使用与主题相同的相对路径，而不是直接修改子模块。
- `archetypes/posts.md` 为 `content/posts/` 下的新文章生成 YAML 元数据，默认 `draft: true`；其他内容默认使用 `archetypes/default.md`。首页文章列表和归档由 `params.mainSections: [posts]` 选取，分类与标签则来自文章的 `categories`、`tags`。栏目标题来自各自的 `_index.md`，导航文字来自 `menu.main`，两处各自生效。
- `content/archives.md` 和 `content/search.md` 通过 `layout` 选用主题模板。搜索范围不限于 `posts`：主题的 `layouts/index.json` 根据首页的 JSON 输出生成索引，排除归档、搜索页及 `searchHidden: true` 的页面；搜索页在浏览器中用 Fuse.js 按 `params.fuseOpts` 检索。

## Git 提交规范

每完成并验证一件独立事项，就立即将该事项涉及的文件单独提交到本地 Git，不与下一件事合并。沿用仓库的 `类型: 中文说明` 格式，例如 `docs: 更新写作流程`；提交不等于推送。
