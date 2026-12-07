---
date: '2026-12-07T23:43:13+08:00'
draft: false
title: "在 CI 中用 SSH 和 rsync 发布构建产物"
summary: "以一个 Go 命令行工具为例，在 Linux 服务器上安装 rsync、创建 deploy 账号，让 CI 上传已构建的文件并核对校验和。"
tags: [CI/CD, Linux, rsync, SSH, GitHub Actions]
categories: [运维]
---

假设团队有一个命令行工具 `reportctl`，需要让服务器上的定时任务调用。每次合并到 `main`，CI 都会运行测试并编译出新版本。发布这一步只需把构建好的 `dist/reportctl` 放到服务器的 `/srv/reportctl/reportctl`，确认文件完整且可执行。服务器上只需要 SSH 和 rsync，Go 工具链留在 CI runner 上。

前端的 `dist/`、文档站点的 `public/`、供下载的压缩包也可以这样交付。以下示例假设管理员已经能登录服务器 `release.example.com`，SSH 使用 22 端口，runner 能访问该端口。

## 在服务器上安装 rsync，创建部署账号

rsync 通过 SSH 在远端启动另一个 rsync 进程。发送端和接收端都需要安装 rsync，传输会复用现有的 SSH 端口。

用管理员账号在 **Debian 或 Ubuntu 服务器**上执行以下命令。`--disabled-password` 会跳过设置登录密码，稍后用公钥登录。

```sh
sudo apt update
sudo apt install rsync
sudo adduser --disabled-password --gecos '' deploy
```

在 **RHEL、Rocky Linux、AlmaLinux 或 Fedora 服务器**上，使用对应的命令创建账号、家目录和同名用户组。

```sh
sudo dnf install rsync
sudo useradd --create-home --user-group --shell /bin/bash deploy
```

给新项目准备一个独立的接收目录。示例中的工具供普通系统账号调用，所以目录使用 `0755`，`deploy` 可写，定时任务的账号可进入目录并执行工具。

```sh
sudo install -d -o deploy -g deploy -m 0755 /srv/reportctl
rsync --version
sudo -u deploy test -w /srv/reportctl && printf '%s\n' '发布目录可写'
sudo -l -U deploy
```

检查最后一条命令的输出，确认 `deploy` 没有 sudo 权限。它需要一个可执行命令的登录 shell，SSH 才能启动远端 rsync。对于已有的应用目录，先核对属主以及使用它的服务账号，再选择权限。

## 给 CI 一把专用密钥，核验服务器身份

在**管理员自己的电脑**上生成这一个项目专用的部署密钥。选取尚未使用的文件名。下文的 CI 示例采用无交互登录，生成这把密钥时在口令提示处直接按回车。

```sh
ssh-keygen -t ed25519 -f ~/.ssh/reportctl-deploy -C 'ci-reportctl'
cat ~/.ssh/reportctl-deploy.pub
```

复制输出的公钥。回到**服务器的管理员会话**，创建密钥文件并用编辑器打开。`touch` 会保留已有条目。

```sh
sudo install -d -o deploy -g deploy -m 0700 /home/deploy/.ssh
sudo -u deploy touch /home/deploy/.ssh/authorized_keys
sudo chmod 0600 /home/deploy/.ssh/authorized_keys
sudo -u deploy vi /home/deploy/.ssh/authorized_keys
```

在文件末尾新增一行，写入 `restrict`、一个空格和刚复制的完整公钥。实际使用时，下面的 `AAAAC3…` 应是 `.pub` 文件里的完整密钥数据。

```text
restrict ssh-ed25519 AAAAC3… ci-reportctl
```

`restrict` 会关闭终端分配和 SSH 转发，仍允许 rsync 执行远端命令。持有私钥的一方可以用 `deploy` 的身份运行程序，能访问哪些文件取决于该账号的系统权限。

还要让 CI 认出服务器。在**可信的服务器控制台**上运行下面的命令，将 `release.example.com` 换成 CI 实际连接的主机名。输出是一条可以直接存入 `known_hosts` 的记录。

```sh
awk '{print "release.example.com", $1, $2}' /etc/ssh/ssh_host_ed25519_key.pub
```

在 GitHub 仓库的 **Settings → Environments** 中创建 `production`，将部署分支限制为 `main`。添加两个环境 Secret，`DEPLOY_SSH_KEY` 保存本地 `~/.ssh/reportctl-deploy` 的完整私钥并保留换行，`DEPLOY_KNOWN_HOSTS` 保存控制台输出的主机公钥记录。若使用其他端口，例如 `2222`，记录开头写成 `[release.example.com]:2222`，连接时也要为 `ssh` 指定 `-p 2222`。

## 在流水线里构建、上传和验收

下面以 GitHub Actions 为例，将工作流保存为 `.github/workflows/release.yml`。示例项目用 `go.mod` 声明 Go 版本，命令入口位于 `./cmd/reportctl`，可以关闭 cgo 编译，目标机器为 Linux x86-64。测试和编译都成功后，发布步骤才会读取 `dist/`。在 GitLab CI 或 Jenkins 中也可以复用这段上传命令，只需用对应的凭据管理功能向发布步骤提供密钥。

```yaml
name: Publish reportctl
on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-24.04
    environment: production
    concurrency: reportctl-production
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod

      - name: Test and build
        run: |
          go test ./...
          mkdir -p dist
          CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o dist/reportctl ./cmd/reportctl
          (cd dist && sha256sum reportctl > SHA256SUMS)

      - name: Publish dist and verify
        env:
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          DEPLOY_KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
        run: |
          umask 077
          mkdir -p ~/.ssh
          printf '%s\n' "$DEPLOY_SSH_KEY" > ~/.ssh/id_ed25519
          printf '%s\n' "$DEPLOY_KNOWN_HOSTS" > ~/.ssh/known_hosts
          export RSYNC_RSH='ssh -o BatchMode=yes -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes'
          rsync -rt --checksum --executability --itemize-changes \
            dist/ deploy@release.example.com:/srv/reportctl/
          ssh -o BatchMode=yes -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes \
            deploy@release.example.com 'cd /srv/reportctl && sha256sum -c SHA256SUMS && test -x reportctl'
```

这个示例使用 GitHub 托管的一次性 runner。首次配置时，可以先给 `rsync` 加上 `--dry-run`，暂时跳过最后的远端验收命令。在空的目标目录上，清单应列出 `reportctl` 和 `SHA256SUMS`。`dist/` 末尾的斜杠表示复制目录里的内容，所以远端路径是 `/srv/reportctl/reportctl`。

确认清单后，去掉 `--dry-run` 并启用验收命令。`--executability` 会同步工具的可执行属性。远端输出 `reportctl: OK` 表示文件与本次构建生成的 SHA256 清单一致，最后的 `test -x` 则确认部署账号可以执行它。定时任务下次启动时就能调用这个路径。

换成其他项目时，从实际产物选择验收方式。例如，发布压缩包可以核对校验和，发布前端资源可以请求一个带版本号的资源 URL。如果交付的是常驻服务程序，运行中的进程仍使用已加载的版本，服务重启和健康检查需要单独的发布步骤。这条 rsync 命令会保留远端独有文件，多个文件也会依次更新；需要整批切换版本的应用，可以先传到按提交号命名的目录，验收后再切换 `current` 符号链接。
