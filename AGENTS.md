# AGENTS.md

This workspace is for configuring and maintaining my self-hosted services. Every service runs on Docker Compose. Your job is to write and modify each service's configuration files according to the conventions below.

*When working outside the home directory, check whether `sudo` is needed.*

*Nothing is deployed on this local machine, so you don't need to execute anything yourself. Services are deployed on a VPS.*

*Do not use Chinese in file contents.*

*The final deliverable to the user is a guide. Do not create files locally.*

## Environment

- Services run on a server I manage. Each service is a separate Compose project.
- Services do not publish ports to the host. All public access goes through Cloudflare Tunnel: the `cloudflared` container shares a Docker network with the service and forwards traffic to it via `http://<service-name>:<container-port>`.
- The tunnel runs with a token. The mapping from public domains to internal services ("Public Hostname") is configured in the Cloudflare dashboard, not in local files. In the current dashboard this is under Networking > Tunnels > your tunnel > Routes > Published application.

## Directory layout

One directory per service, named after the service:

```
<service-name>/
├── compose.yaml     # Service definitions, no credentials
├── .env             # Real credentials, never committed
├── .env.example     # All variable names, values left empty
└── data/            # Persistent data (bind mount)
```

## Networking: no published ports

- Do not put `ports:` in `compose.yaml`. Ports published by Docker bypass host firewalls such as ufw and are exposed directly to the public internet, so all traffic goes through the Tunnel.
- Each Compose project includes its own `cloudflared` service on the same default network as the application.
- Only entry points that need public access (usually the web port) go through the Tunnel. Databases, caches and other internal components communicate only within the Compose network.
- Name the `cloudflared` service `<main-service-name>-cloudflared`, where `<main-service-name>` is the primary service of that project.
- Tell the user which internal Docker URL the domain should map to: `http://service-name:port`.
- If host access is really needed for debugging, bind to the loopback address only (`127.0.0.1:8080:8080`) and remind me to remove it afterwards. *This is not normally done.*

## Credentials: everything goes in .env

Usernames, passwords, tokens, API keys and other secrets must never appear in plaintext in `compose.yaml`, other config files, documentation or chat replies. Any of these may be committed, shared or screenshotted. Credentials belong in `.env` and nowhere else.

- Reference variables in `compose.yaml` as `${VAR:?message}`. A missing variable then fails loudly instead of starting with an empty password.
- Usernames count as credentials and also go in `.env`. The default is `admin`.
- If a service can only read credentials from its own config file, first look for an environment variable override or a `_FILE`-style mechanism. If neither exists, add that config file to `.gitignore` as well and tell me.
- Whenever you add a variable, update `.env.example` too (names only, values empty).
- Do not `cat .env`, and do not paste its contents into a reply.
- `docker compose config` prints the real substituted values. Use `docker compose config --quiet` for validation.

## Generating strong passwords

When a strong password or random secret is needed, don't ask me to make one up, and don't generate one and paste it into the reply. Give me a single copy-and-paste command that generates all random values at once and writes them to `.env`:

```bash
printf 'POSTGRES_USER=admin\nPOSTGRES_PASSWORD=%s\nCORE_SECRET=%s\nTUNNEL_TOKEN=\n' \
  "$(openssl rand -hex 24)" \
  "$(openssl rand -hex 32)" > .env
chmod 600 .env
```

Follow these rules when writing such commands:

- Use `openssl rand -hex N` for random values. Hex contains no `$`, `@`, `/` or similar characters, so Compose won't try to expand it and it won't break database connection strings.
- Use the length required by the service's documentation. If none is specified, use `-hex 24` for passwords and `-hex 32` for signing or encryption keys.
- Leave values I have to obtain elsewhere (such as `TUNNEL_TOKEN` or third-party API keys) empty in the command. After the command, add one sentence saying where to get each value and which variable to put it in.
- `>` overwrites existing files. If `.env` already exists, use `>>` and append only the missing variables. Never regenerate existing passwords, or already-initialized databases will reject the connection.
- The default time zone is Singapore (`Asia/Singapore`).

## compose.yaml template

```yaml
services:
  app:
    image: example/app:1.2.3
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_USER: ${POSTGRES_USER:?Set POSTGRES_USER in .env}
      DB_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
      SECRET_KEY: ${CORE_SECRET:?Set CORE_SECRET in .env}
    volumes:
      - ./data/app:/data
    depends_on:
      - db

  db:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:?Set POSTGRES_USER in .env}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
    volumes:
      # For postgres 18+, mount at /var/lib/postgresql instead
      - ./data/db:/var/lib/postgresql/data

  app-cloudflared:
    image: cloudflare/cloudflared:<version>
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN:?Set TUNNEL_TOKEN in .env}
    depends_on:
      - app
```

Other defaults:

- Pin images to specific version numbers instead of `latest`, so that upgrades are deliberate. Prefer the newest version, but check compatibility between versions.
- Add `restart: unless-stopped` to every service.
- Mount persistent data under `./data/` in the service directory, so it can be backed up as a whole.

## Deliverables for each service

*Output all of the following as a single linear, step-by-step guide.*

1. `compose.yaml` and `.env.example`.
2. A `printf` command that generates `.env` (following the rules above).
3. A list of variables to fill in manually, and where to get each value.
4. The Public Hostname settings to enter in Cloudflare: service type and URL, for example `HTTP` and `app:8080`.
5. Commands to start and verify:

```bash
docker compose config --quiet            # validate syntax and variables
docker compose up -d
docker compose ps                        # check container status
docker compose logs -f app-cloudflared   # confirm the tunnel is connected
```

Base the configuration on the service's official documentation. If you are unsure about an environment variable name or container port, check the docs or say clearly that you are unsure. Do not guess.

*When asking the user to write a file, default to vim.*
