# Self-Host AGENTS.md

[English](README.md) | **简体中文**

一份 [`AGENTS.md`](AGENTS.md) 指令文件（英文），让 AI 编程助手按统一约定为 VPS 上的自托管服务编写 Docker Compose 配置，并且只通过 Cloudflare Tunnel 对外访问。

AI 助手不会操作你的服务器。它只给出一份分步指南，由你自己执行。

## 你会得到什么

每配置一个服务，AI 助手会按要求交付：

- `compose.yaml` 和 `.env.example`
- 一条生成 `.env` 并写入随机密钥的命令
- 需要手动填写的变量清单，以及每个值的获取位置
- Cloudflare Tunnel 的路由配置
- 启动和验证服务的命令

## 设计原则

- **不映射端口。** 公网流量只走 Cloudflare Tunnel。
- **凭据只放在 `.env`。** Compose 文件、文档和对话中都不出现凭据。
- **高强度随机密钥**，在你的服务器上用 `openssl` 生成。
- **镜像固定版本号**，升级是有意识的操作。
- **控制权在你手上。** 执行前请先检查指南内容。

## 架构

```mermaid
flowchart LR
    U[访问者] -->|HTTPS| CF[Cloudflare]
    subgraph VPS
        subgraph NET[Compose 项目网络]
            T[app-cloudflared] -->|"http://app:port"| A[app]
            A --> D[(数据库)]
        end
    end
    CF <-->|"隧道，由 VPS 主动建立"| T
```

## 前置条件

- 一台装有 Docker Engine 和 Docker Compose 插件的 VPS
- 一个 Cloudflare 账号，以及一个托管在 Cloudflare 上的域名
- 一个能读取 `AGENTS.md` 的 AI 编程助手（如果你用的工具使用其他文件名，让它指向本文件即可）

## 使用方法

1. 克隆本仓库，或将 `AGENTS.md` 复制到你自己的工作区。
2. 用 AI 助手打开该目录。
3. 提出需求，例如：*“帮我部署 Uptime Kuma，域名是 status.example.com。”*
4. 在 Cloudflare 控制台进入 **Networking > Tunnels**，创建一个隧道并复制 token。
5. 在 VPS 上按生成的指南操作，将 token 填入 `.env`。
6. 在该隧道的 **Routes** 标签页添加 **Published application**，填写域名和内部服务地址，例如 `http://app:8080`。

> [!IMPORTANT]
> 每个服务单独创建一个隧道。使用同一 token 的多个连接器会被视为同一隧道的副本，请求可能被分到一个无法解析目标服务的 `cloudflared` 容器上。

## 服务目录结构

```
<服务名>/
├── compose.yaml     # 服务定义，不含任何凭据
├── .env             # 真实凭据，不进版本库
├── .env.example     # 只列变量名
└── data/            # 持久化数据（bind mount）
```

## 提交前注意

如果你用 Git 管理服务目录，请在 `.gitignore` 中加入：

```gitignore
.env
data/
```

## 自定义

按你的环境修改 `AGENTS.md`。最常需要改的默认值：

| 设置项 | 默认值           |
| ------ | ---------------- |
| 用户名 | `admin`          |
| 时区   | `Asia/Singapore` |
| 编辑器 | `vim`            |

# Self-Host AGENTS.md

**English** | [简体中文](README.zh-CN.md)

An [`AGENTS.md`](AGENTS.md) that tells an AI coding agent how to configure self-hosted services with Docker Compose on a VPS, exposed only through Cloudflare Tunnel.

The agent never touches your server. It gives you a step-by-step guide, and you run it yourself.

## What you get

For each service you ask for, the agent is instructed to deliver:

- `compose.yaml` and `.env.example`
- A single command that generates `.env` with random secrets
- A list of values to fill in manually, and where to find them
- The Cloudflare Tunnel route settings
- Commands to start and verify the service

## Principles

- **No published ports.** Public traffic goes through Cloudflare Tunnel only.
- **Secrets stay in `.env`.** No credentials in Compose files, docs or chat.
- **Strong random secrets**, generated on your server with `openssl`.
- **Pinned image versions**, so upgrades are deliberate.
- **You stay in control.** Review the guide before you run it.

## Architecture

```mermaid
flowchart LR
    U[Visitor] -->|HTTPS| CF[Cloudflare]
    subgraph VPS
        subgraph NET[Compose project network]
            T[app-cloudflared] -->|"http://app:port"| A[app]
            A --> D[(database)]
        end
    end
    CF <-->|"tunnel, opened from the VPS"| T
```

## Prerequisites

- A VPS with Docker Engine and the Docker Compose plugin
- A Cloudflare account and a domain managed by Cloudflare
- An AI coding agent that reads `AGENTS.md` (if yours uses a different file name, point it to this file)

## Usage

1. Clone this repository, or copy `AGENTS.md` into your own workspace.
2. Open the folder with your AI agent.
3. Ask for a service, for example: *"Set up Uptime Kuma at status.example.com."*
4. In the Cloudflare dashboard, go to **Networking > Tunnels**, create a tunnel and copy its token.
5. Follow the generated guide on your VPS, putting the token in `.env`.
6. In the tunnel's **Routes** tab, add a **Published application** with your hostname and the internal service URL, such as `http://app:8080`.

> [!IMPORTANT]
> Create a separate tunnel for each service. Connectors that share a token are treated as replicas of one tunnel, so a request can reach a `cloudflared` container that cannot resolve the target service.

## Service directory layout

```
<service-name>/
├── compose.yaml     # Service definitions, no credentials
├── .env             # Real credentials, never committed
├── .env.example     # Variable names only
└── data/            # Persistent data (bind mount)
```

## Before you commit

If you keep your service directories in Git, add this to `.gitignore`:

```gitignore
.env
data/
```

## Customization

Edit `AGENTS.md` to match your setup. The defaults you are most likely to change:

| Setting  | Default          |
| -------- | ---------------- |
| Username | `admin`          |
| Time zone | `Asia/Singapore` |
| Editor   | `vim`            |
