# AGENTS.md

这个工作区用来配置和维护我的 self-host 服务。所有服务都用 Docker Compose 运行，你的任务是按下面的约定编写和修改各服务的配置文件。

*注意非家目录是不是需要sudo*

*不是部署在本机，你不需要动手操作；是部署在vps上*

*文件内容不要用中文*

*最终给用户的是一份指南，不要在本地创建文件*

## 环境背景

- 服务跑在一台自有主机上，每个服务是一个独立的 Compose 项目。
- 服务不向宿主机映射端口，公网访问全部通过 Cloudflare Tunnel：`cloudflared` 容器与服务在同一个 Docker 网络内，用 `http://<服务名>:<容器端口>` 把流量转发给服务。
- Tunnel 用 token 方式运行，公网域名到内部服务的映射（Public Hostname）在 Cloudflare Zero Trust 后台配置，不在本地文件里。

## 目录约定

每个服务一个目录，目录名就是服务名：

```
<服务名>/
├── compose.yaml     # 服务定义，不含任何凭据
├── .env             # 真实凭据，不进版本库
├── .env.example     # 列出所有变量名，值留空
└── data/            # 持久化数据（bind mount）
```

## 网络：不映射端口

- `compose.yaml` 里不要写 `ports:`。Docker 发布的端口会绕过 ufw 等主机防火墙，直接暴露在公网上，所以这里统一只走 Tunnel。
- 每个 Compose 项目自带一个 `cloudflared` 服务，和应用在同一个默认网络里。
- 只有需要公网访问的入口（通常是 Web 端口）才经过 Tunnel。数据库、缓存等内部组件只在 Compose 网络内互通。
- `cloudflared` 服务命名为`*该docker中主服务名*-cloudflared`
- 要告诉用户应该要用域名映射的docker内服务的网址 `http://service-name:port`
- 如果调试时确实要从宿主机访问，只绑定回环地址（`127.0.0.1:8080:8080`），并提醒我调试完删掉。*一般不这么做*

## 凭据：全部放进 .env

用户名、密码、token、API key、各种 secret 一律不得明文出现在 `compose.yaml`、其他配置文件、文档或对话回复里。这些文件可能被提交、分享或截图，凭据只应存在于 `.env` 这一个地方。

- 在 `compose.yaml` 中用 `${VAR:?提示信息}` 引用变量。这样变量缺失时会直接报错，而不是带着空密码启动。
- 用户名也算凭据，同样放进 `.env`；默认是`admin`。
- 如果某个服务只能从自己的配置文件读取凭据，优先找它的环境变量覆盖方式或 `_FILE` 类机制。实在不行，把该配置文件也加入 `.gitignore` 并告诉我。
- 每次新增变量，同步更新 `.env.example`（只写变量名，值留空）。
- 不要 `cat .env`，也不要把 `.env` 的内容贴到回复里。
- `docker compose config` 会输出替换后的真实值，校验时用 `docker compose config --quiet`。

## 生成高强度密码

需要高强度密码或随机 secret 时，不要让我自己去想，也不要由你生成后贴在回复里。直接给一条可以复制执行的命令，一次生成所有随机值并写入 `.env`：

```bash
printf 'POSTGRES_USER=app\nPOSTGRES_PASSWORD=%s\nCORE_SECRET=%s\nTUNNEL_TOKEN=\n' \
  "$(openssl rand -hex 24)" \
  "$(openssl rand -hex 32)" > .env
chmod 600 .env
```

写这类命令时遵守以下规则：

- 随机值用 `openssl rand -hex N`。hex 不含 `$`、`@`、`/` 等字符，不会被 Compose 当作变量展开，也不会破坏数据库连接串。
- 长度按服务文档的要求来。没有要求时，密码用 `-hex 24`，签名或加密密钥用 `-hex 32`。
- 需要我从外部获取的值（如 `TUNNEL_TOKEN`、第三方 API key）在命令里留空，并在命令后面用一句话说明去哪里获取、填到哪个变量。
- `>` 会覆盖已有文件。如果 `.env` 已存在，改用 `>>` 且只追加缺少的变量，不要重新生成已有的密码，否则已初始化的数据库会连不上。
- time zone默认为新加坡

## compose.yaml 模板

```yaml
services:
  app:
    image: example/app:1.2.3
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_USER: ${POSTGRES_USER:?请在 .env 中设置 POSTGRES_USER}
      DB_PASSWORD: ${POSTGRES_PASSWORD:?请在 .env 中设置 POSTGRES_PASSWORD}
      SECRET_KEY: ${CORE_SECRET:?请在 .env 中设置 CORE_SECRET}
    volumes:
      - ./data/app:/data
    depends_on:
      - db

  db:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:?请在 .env 中设置 POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?请在 .env 中设置 POSTGRES_PASSWORD}
    volumes:
      - ./data/db:/var/lib/postgresql/data

  cloudflared:
    image: cloudflare/cloudflared:<版本号>
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN:?请在 .env 中填写 TUNNEL_TOKEN}
    depends_on:
      - app
```

其他默认做法：

- 镜像固定到具体版本号，不用 `latest`，这样升级是有意识的操作；尽量用最新版本，但是要注意版本之间的兼容
- 所有服务加 `restart: unless-stopped`。
- 持久化数据挂到服务目录下的 `./data/`，方便整体备份。

## 每次配置服务时交付的内容
#将这些内容output为一份线性操作的指南

1. `compose.yaml` 和 `.env.example`。
2. 一条生成 `.env` 的 `printf` 命令（按上面的规则）。
3. 需要手动填写的变量清单，以及每个值的获取位置。
4. Cloudflare 后台要填的 Public Hostname 配置：服务类型和 URL，例如 `HTTP`、`app:8080`。
5. 启动和验证命令：

```bash
docker compose config --quiet   # 校验语法和变量
docker compose up -d
docker compose ps               # 确认容器状态
docker compose logs -f cloudflared   # 确认 tunnel 已连接
```

配置依据以该服务的官方文档为准。不确定某个环境变量名或容器端口时，先查文档或明确告诉我你不确定，不要猜。

*让用户写文件时，默认用vim*