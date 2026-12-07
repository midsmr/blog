---
date: '2026-12-07T23:43:13+08:00'
draft: true
title: "用 rsync 发布静态博客：安装工具，创建专用 SSH 部署账号"
summary: "从一台可以 SSH 登录的 Linux 服务器开始，创建 deploy 账号，配置站点目录和部署公钥，再用一次 rsync 试传验证权限。"
tags: [Linux, rsync, SSH, GitHub Actions]
categories: [运维]
---

这个博客由 Hugo 生成。构建结束后，发布只需要把一批静态文件写进 Web 服务的站点目录。为此，我给博客单独准备一个 `deploy` 账号：它可以更新 `/var/www/blog`，而安装软件、管理服务仍用原来的管理员账号。以后更换部署密钥，也只需更新这个账号。

下面假设管理员已经能通过 SSH 登录服务器，`deploy` 是准备新建的账号，`/var/www/blog` 是新的站点目录。示例中的 `blog.example.com` 请换成实际的 **SSH 主机名**。

## 在服务器上安装 rsync

用管理员账号登录后，按服务器的发行版选择一组命令。Debian 和 Ubuntu 使用 `apt`：

```sh
sudo apt update
sudo apt install rsync
```

Fedora、Rocky Linux、AlmaLinux 和较新的 RHEL 使用 `dnf`：

```sh
sudo dnf install rsync
```

在服务器和发起上传的电脑上各执行一次 `rsync --version`，确认两端都有 rsync 3.x。传输时，本地 rsync 会通过现有的 SSH 连接启动服务器上的 rsync，因此只需使用已有的 SSH 端口。

## 创建 deploy 账号，分配站点目录

在 Debian 或 Ubuntu 上创建账号并为它生成家目录。`--disabled-password` 会跳过设置登录密码，稍后通过公钥登录。

```sh
sudo adduser --disabled-password --gecos '' deploy
```

使用 RHEL 系发行版时，改用下面这条命令创建账号、家目录和同名用户组，保留新账号默认锁定的密码。

```sh
sudo useradd --create-home --user-group --shell /bin/bash deploy
```

这里保留可执行命令的 shell，因为部署时 SSH 需要运行远端的 `rsync`。下面的命令只把新站点目录交给 `deploy`。`0755` 让属主能够写入，Web 服务能够进入目录并读取公开的静态文件。

```sh
sudo install -d -o deploy -g deploy -m 0755 /var/www/blog
id deploy
sudo -l -U deploy
sudo -u deploy test -w /var/www/blog && printf '%s\n' '站点目录可写'
```

检查 `id` 和 `sudo -l` 的输出，确认 `deploy` 只有预期的用户组和普通账号权限。然后把 Web 服务的文档根目录指向 `/var/www/blog`。如果是在已有站点上操作，先检查该目录的属主和权限，保留现有服务依赖的设置。

## 在本地生成密钥，把公钥交给服务器

在**自己的电脑**上为博客生成专用密钥，选择一个尚未使用的文件名。本文配套的 GitHub Actions 工作流使用无交互 SSH，生成这把自动化密钥时，在口令提示处直接按回车。

```sh
ssh-keygen -t ed25519 -f ~/.ssh/blog-deploy -C 'github-actions-blog'
cat ~/.ssh/blog-deploy.pub
```

复制第二条命令输出的整行**公钥**。切回**服务器的管理员会话**，为 `deploy` 准备 SSH 目录和密钥文件。这里用 `touch`，重复执行也会保留已有的密钥条目。

```sh
sudo install -d -o deploy -g deploy -m 0700 /home/deploy/.ssh
sudo -u deploy touch /home/deploy/.ssh/authorized_keys
sudo chmod 0600 /home/deploy/.ssh/authorized_keys
sudo -u deploy nano /home/deploy/.ssh/authorized_keys
```

在文件末尾另起一行，输入 `restrict`、一个空格，再粘贴刚复制的完整公钥。下面展示的是格式，`AAAAC3…` 代表你自己的完整密钥数据。服务器上也可用 `vi` 等其他编辑器。

```text
restrict ssh-ed25519 AAAAC3… github-actions-blog
```

`restrict` 会禁用终端分配以及端口、代理和 X11 转发，仍允许执行部署所需的远端命令。这把密钥能以 `deploy` 的身份运行程序，其文件访问范围取决于该账号的系统权限。启用 SELinux 的服务器还可以运行 `sudo restorecon -RFv /home/deploy/.ssh`，给密钥文件恢复 SSH 服务所需的安全上下文。

## 从本地验证 SSH 和 rsync

第一次连接要核对服务器身份。先从可信的服务器控制台读取 **SSH 主机公钥**的 SHA256 指纹：

```sh
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

在本地执行以下命令。`-p 22` 要换成实际端口。首次使用这个专用 `known_hosts` 文件时，SSH 会显示服务器指纹；与控制台输出逐字一致后，输入 `yes` 保存。成功时应看到 `deploy` 和 `站点目录可写`。

```sh
ssh -p 22 -i ~/.ssh/blog-deploy \
  -o IdentitiesOnly=yes -o HostKeyAlgorithms=ssh-ed25519 \
  -o UserKnownHostsFile=~/.ssh/blog-known-hosts -o StrictHostKeyChecking=ask \
  deploy@blog.example.com \
  'id -un && cd /var/www/blog && test -w . && printf "%s\n" "站点目录可写"'
```

回到本地博客仓库，把 Hugo 产物构建到空目录，用 rsync 预演并查看文件清单：

```sh
out=$(mktemp -d)
hugo --minify --destination "$out"
rsync -rt --dry-run --itemize-changes \
  -e 'ssh -p 22 -i ~/.ssh/blog-deploy -o IdentitiesOnly=yes -o BatchMode=yes -o UserKnownHostsFile=~/.ssh/blog-known-hosts -o StrictHostKeyChecking=yes' \
  "$out/" deploy@blog.example.com:/var/www/blog/
```

`"$out/"` 最后的斜杠表示把目录里的内容放进站点根目录，这样首页会落在 `/var/www/blog/index.html`。对第一次空目录部署，清单中应能看到 `index.html`。确认目标路径和清单后，去掉 `--dry-run` 再运行一次，即可实际写入并访问首页。这个同步命令会保留服务器独有的文件，撤下一篇文章时还需要清理对应的旧页面。

## 把验证过的配置交给 GitHub Actions

在仓库 **Settings → Environments → production** 中，将部署分支限制为 `main`，然后填入刚才实际用过的值。

| 类型 | 名称 | 本文示例 |
| --- | --- | --- |
| Variable | `DEPLOY_HOST`、`DEPLOY_USER` | `blog.example.com`、`deploy` |
| Variable | `DEPLOY_PORT`、`DEPLOY_PATH` | `22`、`/var/www/blog` |
| Secret | `DEPLOY_SSH_KEY` | 本地 `~/.ssh/blog-deploy` 私钥的完整内容，保留换行 |
| Secret | `DEPLOY_KNOWN_HOSTS` | 本地 `~/.ssh/blog-known-hosts` 中刚刚核验的主机条目 |

打开 **Actions → Deploy Blog → Run workflow**，选择 `main` 手动发布一次。在浏览器打开首页和 `/index.json` 核对页面与搜索索引。以后推送到 `main` 时，同一个工作流就会用 `deploy` 账号更新站点。
