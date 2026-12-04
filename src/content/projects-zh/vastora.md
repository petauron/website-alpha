---
title: Vastora
description: 一个基于 Center–Agent 架构构建的集中式服务器管理平台。
featured: true
order: 1
repository: https://github.com/petauron/vastora
installationGuide: https://github.com/petauron/vastora/blob/main/deploy/center/README.md
publishedAt: 2026-08-15
---

Vastora 是 Petauron 当前唯一的产品。

## 快速开始（自托管）

完整部署说明与参数请参考[官方 `deploy/center` 安装指南](https://github.com/petauron/vastora/blob/main/deploy/center/README.md)。

### 已验证的系统要求

- **Vastora Center：** Ubuntu 24.04（`x86_64` 或 `ARM64`），需已安装 Docker Engine、Docker Compose v2 并具备 SSH 访问权限。安装过程不需要 Git、域名、TLS 证书或空闲的公网 443 端口。
- **Vastora Agent（受管 Node）：** Debian 12/13 或 Ubuntu 22.04/24.04/26.04（`x86_64` 或 `ARM64`）。每个 Node 通过已运行的 Center 生成的一次性限时命令接入；若目标主机尚未安装 Docker，Agent 安装器可从官方软件源自动安装。

### 安装 Vastora Center 并完成首次配置

在 Ubuntu 24.04 服务器上执行官方公开引导命令：

```sh
curl -LsSf https://vastora.petauron.com/install.sh | sudo sh -s -- center
```

安装器会下载并校验最新 Center 发布包安装至 `/opt/vastora/center`，仅在主机回环地址（`127.0.0.1:8080`）监听初始化端口，不会将未配置的初始化页面暴露到公网。

1. 等待 Vastora Center 启动健康后，在本机终端运行安装器打印的 SSH 隧道命令（例如 `ssh -N -L 18082:127.0.0.1:8080 <user>@<server>`）并保持运行。
2. 在浏览器中打开安装器打印的本地地址（默认 `http://127.0.0.1:18082`），进入首次配置向导。
3. 在网页向导中创建首个管理员账号、建立首个位置（Location），并选择 Vastora Agent 连接 Vastora Center 的方式。
4. 在 Center 控制台进入 **Nodes → Add node** 生成一次性 Vastora Agent 安装命令，在目标主机上执行即可添加主机（Center 所在主机本身也可共址安装 Agent）。

## 产品构成

Vastora Center 与 Vastora Agent 是两个对外产品组件。

## Center–Agent 架构

Vastora Center 提供集中式 Control Plane。Vastora Agent 运行在每个受管 Node 上，并将该 Node 接入 Control Plane。
