# Stack Specifications & Legacy Archive

Detailed ground-truth reference for every active stack under `stacks/` and the archived Compose files under `old/`. For operational workflows and troubleshooting, see [operations.md](operations.md).

---

## Active Stacks (`stacks/`)

### `ai`

**Path**: [`stacks/ai/`](../stacks/ai/)
**Files**: `docker-compose.yml`, `config/litellm-config.yml`, `group_filter_llms.sh`, `.env.example`, `.gitignore` (ignores `models/`)

Provides a unified OpenAI-compatible LLM gateway (`litellm`) and chat UI (`open-webui`).

#### Service: `litellm`
- **Image**: `ghcr.io/berriai/litellm:main-stable`
- **Purpose**: Proxies multiple cloud LLM providers behind a single OpenAI-compatible API endpoint.
- **Command**: `--config /config/config.yml --port 4000 --num_workers 8`
- **Ports**: No published host ports (`4000:4000` is commented out). Exposed via Traefik on container port `4000`.
- **Networks**: `default`, `proxy_proxy` (external).
- **Configs / Persistence**: Swarm config `litellm-config` mounts `./config/litellm-config.yml` at `/config/config.yml`. No database volume is active (`database_url` is commented out in `litellm-config.yml`, and `litellm-prompts` config is commented out).
- **Deploy**: `restart_policy.condition: on-failure`.
- **Environment variables**:
  - `LITELLM_LOG=INFO`
  - `LITELLM_MASTER_KEY=${LITELLM_MASTER_KEY:-sk-1234}` *(fallback default is `sk-1234`)*
  - `GEMINI_API_KEY=${GEMINI_API_KEY}`
  - `GITHUB_API_KEY=${GITHUB_API_KEY}`
  - `GROQ_API_KEY=${GROQ_API_KEY}`
  - `OPENAI_API_KEY=${OPENAI_API_KEY}`
  - `OPENROUTER_API_KEY=${OPENROUTER_API_KEY}`
- **Traefik & labels**:
  - `deunhealth.restart.on.unhealthy=true`
  - `traefik.enable=true`, `traefik.docker.network=proxy_proxy`
  - **HTTP only**: router `litellm` on entrypoint `web`, rule ``Host(`litellm.ai.${BASE_HOSTNAME:-localhost}`)``, service `litellm`, port `4000`.
  - HTTPS redirect middleware and `litellm-secure` router (`websecure` / `leresolver`) are **commented out**.
- **Security hardening**: No `security_opt: no-new-privileges:true`.

#### LiteLLM Configuration ([`stacks/ai/config/litellm-config.yml`](../stacks/ai/config/litellm-config.yml))
- **`general_settings`**: `block_robots: true` (`database_url` commented out).
- **`litellm_settings`**: `global_prompt_directory: "/prompts"` (no prompts volume/config is currently mounted), `check_provider_endpoint: true`, `max_budget: 0`, `budget_duration: 30d`.
- **`provider_settings`** *(non-LiteLLM YAML anchor block)*:
  - `groq`: `rpm: 30`, `tpm: 6000`, `api_key: os.environ/GROQ_API_KEY`
  - `openrouter`: `rpm: 20`, `api_key: os.environ/OPENROUTER_API_KEY`
  - `openai`: `api_key: os.environ/OPENAI_API_KEY` *(no RPM/TPM override)*
  - `github`: default `rpm: 15`, `max_tokens: 8000`; high `rpm: 10`, `max_tokens: 8000`; `api_key: os.environ/GITHUB_API_KEY`
  - `gemini`: `rpm: 5`, `tpm: 250000`, `api_key: os.environ/GEMINI_API_KEY`
- **`router_settings`**: `enable_pre_call_checks: false`, `model_group_alias: {"_gemini_2_5": ["gemini-2.5-pro"]}`, `num_retries: 3`, `retry_delay: 30` *(inline comment inaccurately says `# 1 second delay between retries`)*, `cooldown_time: 60`.
- **Active `model_list` (8 logical model names, 11 provider deployments)**:

| `model_name` | Upstream LiteLLM Model | Notable Overrides |
|---|---|---|
| `qwen3-coder` | `openrouter/qwen/qwen3-coder:free` | `max_tokens: 65536`, `repetition_penalty: 1.05`, `temperature: 0.7`, `top_k: 20`, `top_p: 0.8` |
| `gpt-oss-20b` | `openrouter/openai/gpt-oss-20b:free` | OpenRouter anchor (`rpm: 20`) |
| `gpt-oss-20b` | `groq/openai/gpt-oss-20b` | Groq anchor (`rpm: 30`, `tpm: 6000`) |
| `gpt-oss-120b` | `groq/openai/gpt-oss-120b` | Groq anchor (`rpm: 30`, `tpm: 6000`) |
| `llama-4-maverick-17b-instruct` | `github/Llama-4-Maverick-17B-128E-Instruct-FP8` | GitHub default anchor (`rpm: 15`, `max_tokens: 8000`) |
| `llama-4-maverick-17b-instruct` | `openrouter/meta-llama/llama-4-maverick:free` | OpenRouter anchor (`rpm: 20`) |
| `llama-4-maverick-17b-instruct` | `groq/meta-llama/llama-4-maverick-17b-128e-instruct` | Groq anchor (`rpm: 30`, `tpm: 6000`) |
| `gemini-2.5-pro` | `gemini/gemini-2.5-pro` | `rpm: 5`, `tpm: 250000` *(inline comments say 15 RPM / 32k TPM)* |
| `gemini-2.5-flash` | `gemini/gemini-2.5-flash` | `rpm: 10`, `tpm: 250000` *(inline comments say 15 RPM / 32k TPM)* |
| `o3-mini` | `openai/o3-mini` | OpenAI anchor |
| `deepseek-v3` | `github/DeepSeek-V3-0324` | GitHub high anchor (`rpm: 10`, `max_tokens: 8000`) |

Commented-out model entries remain for `tinyllama-1.1b-chat`, `grok-4-fast`, and wildcard provider mappings (`github/*`, `openai/*`, `groq/*`, `gemini/*`, `openrouter/*`).

#### Service: `open-webui`
- **Image**: `ghcr.io/open-webui/open-webui:main-slim`
- **Purpose**: Web chat interface connecting to LiteLLM via the OpenAI-compatible API.
- **Ports**: No published host ports (`8282:8080` is commented out). Exposed via Traefik on container port `8080`.
- **Volumes**: `openwebui_data:/app/backend/data`.
- **Networks**: `default`, `proxy_proxy` (external).
- **Extra hosts**: `host.docker.internal:host-gateway`.
- **Deploy**: `restart_policy.condition: none` *(will not auto-restart on failure or node reboot)*.
- **Environment variables**:
  - `ENABLE_OPENAI_API=true`
  - `OPENAI_API_BASE_URLS=http://litellm.ai.warpcode.co.uk/v1` *(hardcoded domain; internal `http://litellm:4000/v1` line is commented out)*
  - `OPENAI_API_KEYS=${LITELLM_MASTER_KEY:-sk-1234}`
  - Commented out: `OLLAMA_BASE_URL`, `WEBUI_SECRET_KEY`.
- **Traefik & labels**:
  - `deunhealth.restart.on.unhealthy=true`
  - `traefik.enable=true`, `traefik.docker.network=proxy_proxy`
  - HTTP router `ai` (`web`, ``Host(`ai.${BASE_HOSTNAME:-localhost}`)``) redirects to HTTPS via `ai-https-redirect`.
  - HTTPS router `ai-secure` (`websecure`, ``Host(`ai.${BASE_HOSTNAME:-localhost}`)``, `tls.certresolver=leresolver`, port `8080`).
- **Security hardening**: No `security_opt: no-new-privileges:true`.

#### Helper Script: [`stacks/ai/group_filter_llms.sh`](../stacks/ai/group_filter_llms.sh)
- Executable Bash script (`set -euo pipefail`) requiring `curl` and `jq`.
- Queries `GET http://litellm.ai.localhost/v1/models` with `curl -f -sSL` and hardcoded header `Authorization: Bearer sk-1234`.
- Groups `.data` entries by the substring after the last `/` in `.id`, falling back to `{}` via `(add // {})` if empty.
- Filters out keys containing any exact token (split on `-`, `_`, space, or `:`) in `preview`, `deprecated`, `*`, `beta`, `embedding`, `tts`, or matching a `YYYY-MM-DD` date pattern.
- Pretty-prints the resulting JSON object via `jq`.
- **Caveat**: Both the URL and bearer key are hardcoded and do not read `BASE_HOSTNAME` or `LITELLM_MASTER_KEY`.

#### Commented-Out Services
`model-tinyllama` (`ghcr.io/ggerganov/llama.cpp:server-vulkan`), `ollama` (`ollama/ollama:rocm`), `gpt4free` (`hlohaus789/g4f`), and `private-gpt` (`zylonai/private-gpt:0.6.2-ollama`).

---

### `dns`

**Path**: [`stacks/dns/`](../stacks/dns/)
**Files**: `docker-compose.yml`

Provides network-wide DNS resolution and ad/tracker blocking via AdGuard Home (replacing the legacy Pi-hole configuration in `old/compose/`).

#### Service: `adguardhome`
- **Image**: `adguard/adguardhome:latest`
- **Ports** (all `mode: host`):
  - `53/tcp` → `53/tcp` (DNS over TCP)
  - `53/udp` → `53/udp` (DNS over UDP)
  - `3000/tcp` → `3000/tcp` (initial setup wizard UI; **conflicts with `paperless-ai` in `stacks/documents`** on the same host)
  - Commented out: `80` → `8888`, `443` → `8443`
- **Volumes**: `adguard_work:/opt/adguardhome/work`, `adguard_config:/opt/adguardhome/conf`.
- **Networks**: `proxy_proxy` (external).
- **Deploy**: `restart_policy.condition: on-failure`.
- **Environment variables**: `TZ=Europe/London` (hardcoded).
- **Traefik & labels**:
  - `deunhealth.restart.on.unhealthy=true`
  - `traefik.enable=true`, `traefik.docker.network=proxy_proxy`
  - HTTP router `dns` (`web`, ``Host(`dns.${BASE_HOSTNAME:-localhost}`)``) redirects to HTTPS via `dns-https-redirect`.
  - HTTPS router `dns-secure` (`websecure`, ``Host(`dns.${BASE_HOSTNAME:-localhost}`)``, `tls.certresolver=leresolver`, port `80`).
- **Security hardening**:
  - `security_opt: ["no-new-privileges:true"]`
  - `cap_add: ["NET_BIND_SERVICE"]` (required to bind privileged port `53`).

---

### `documents`

**Path**: [`stacks/documents/`](../stacks/documents/)
**Files**: `docker-compose.yml`

Runs `paperless-ai` against an external Paperless-ngx instance. The bundled Paperless-ngx, Gotenberg, Tika, Redis, and Paperless-GPT services are commented out.

#### Service: `paperless-ai`
- **Image**: `clusterzx/paperless-ai` *(implicit `:latest`)*
- **Ports**: `3000:3000` *(conflicts with `adguardhome` host port `3000` if deployed on the same Swarm node)*.
- **Volumes**: **None active** (`./data/paperless-ai_data:/app/data` is commented out, so container state is lost on recreation).
- **Networks**: Stack default network only (not connected to `proxy_proxy`; no Traefik routing).
- **Extra hosts**: `host.docker.internal:host-gateway`.
- **Deploy**: `restart_policy.condition: on-failure`.
- **Environment variables**:
  - `PAPERLESS_API_URL=http://host.docker.internal:8000/api`
  - `PAPERLESS_API_TOKEN=${PAPERLESS_API_TOKEN}` *(not in `example.envrc`)*
  - `PAPERLESS_API_USER=${PAPERLESS_API_USER:-warpcode}` *(not in `example.envrc`)*
  - `AI_PROVIDER=custom`
  - `CUSTOM_BASE_URL=http://host.docker.internal:8080/v1`
  - `CUSTOM_API_KEY="na"`
  - `CUSTOM_BASE_MODEL="/models/gemma-3-4b-it-q4_k_m.gguf"`
- **Security hardening**: No `security_opt: no-new-privileges:true`.

#### Commented-Out Services
`webserver` (`ghcr.io/paperless-ngx/paperless-ngx:latest`, port `8000`), `gotenberg` (`docker.io/gotenberg/gotenberg:8.7`), `tika` (`ghcr.io/paperless-ngx/tika:latest`), `broker` (`docker.io/library/redis:7`), and `paperless-gpt` (`icereed/paperless-gpt:latest`, port `8999:8080`).

> **Security note**: `stacks/documents/docker-compose.yml` line 81 contains a commented-out hardcoded `PAPERLESS_API_TOKEN` literal under `paperless-gpt`. Do not reuse it; remove it from the Compose file and rotate the token if it was ever active.

---

### `management`

**Path**: [`stacks/management/`](../stacks/management/)
**Files**: `docker-compose.yml`

Container administration, unhealthy-container restart monitoring, and automated image updates.

#### Service: `portainer`
- **Image**: `portainer/portainer-ce:latest`
- **Ports**: No published host ports (`9000` is commented out). Routed by Traefik on container port `9000` (Edge router on port `8000` is commented out).
- **Volumes**: `/etc/localtime:/etc/localtime:ro`, `/var/run/docker.sock:/var/run/docker.sock:ro`, `portainer_data:/data`.
- **Networks**: `proxy_proxy` (external).
- **Deploy**: `restart_policy.condition: on-failure`.
- **Traefik & labels**:
  - `traefik.enable=true` *(`traefik.docker.network` is not explicitly set)*
  - HTTP router `portainer` redirects to HTTPS via `portainer-https-redirect`.
  - HTTPS router `portainer-secure` (`websecure`, ``Host(`portainer.${BASE_HOSTNAME:-localhost}`)``, `tls.certresolver=leresolver`, port `9000`).
- **Security hardening**: `security_opt: ["no-new-privileges:true"]`. Note that mounting `/var/run/docker.sock:ro` still exposes the full read/write Docker API to the container.

#### Service: `deunhealth`
- **Image**: `qmcgaw/deunhealth` *(implicit `:latest`)*
- **Purpose**: Restarts unhealthy containers carrying `deunhealth.restart.on.unhealthy=true`.
- **Hostname**: `deunhealth`
- **Network**: `network_mode: "none"` *(unsupported/ignored in Docker Swarm `docker stack deploy`)*.
- **Ports**: None published (internal health server configured on `127.0.0.1:9999`).
- **Volumes**: `/var/run/docker.sock:/var/run/docker.sock:ro`.
- **Deploy**: `restart_policy.condition: on-failure`.
- **Environment variables**: `LOG_LEVEL=info`, `HEALTH_SERVER_ADDRESS=127.0.0.1:9999`, `TZ=Europe/London`.
- **Security hardening**: No `security_opt: no-new-privileges:true`; mounts Docker socket.
- **Note**: While `litellm`, `open-webui`, `adguardhome`, `watchtower`, and `n8n` set `deunhealth.restart.on.unhealthy=true`, none of the active Compose definitions include a `healthcheck:` block (only image-embedded healthchecks, if any, would trigger restarts).

#### Service: `watchtower`
- **Image**: `containrrr/watchtower` *(implicit `:latest`)*
- **Purpose**: Polls and updates running containers automatically and exposes a Prometheus/HTTP metrics API.
- **Hostname**: `watchtower`
- **Ports**: No published host ports. Routed by Traefik on container port `8080`.
- **Volumes**: `/var/run/docker.sock:/var/run/docker.sock:ro`.
- **Networks**: `proxy_proxy` (external).
- **Deploy**: `restart_policy.condition: on-failure`.
- **Environment variables**:
  - `WATCHTOWER_CLEANUP="true"`
  - `WATCHTOWER_INCLUDE_STOPPED="false"`
  - `WATCHTOWER_TIMEOUT=30s`
  - `WATCHTOWER_SCHEDULE=0 * * * * *` *(6-field cron with seconds: fires at second `0` of **every minute**, likely intended as hourly `0 0 * * * *`)*
  - `WATCHTOWER_HTTP_API_METRICS="true"`
  - `WATCHTOWER_HTTP_API_TOKEN=${WATCHTOWER_API_TOKEN:-CHANGEME}` *(not in `example.envrc`; insecure default `CHANGEME`)*
- **Traefik & labels**:
  - `deunhealth.restart.on.unhealthy=true`
  - `traefik.enable=true` *(`traefik.docker.network` is not explicitly set)*
  - HTTP router `watchtower` redirects to HTTPS via `watchtower-https-redirect`.
  - HTTPS router `watchtower-secure` (`websecure`, ``Host(`watchtower.${BASE_HOSTNAME:-localhost}`)``, `tls.certresolver=leresolver`, port `8080`).
- **Security hardening**: No `security_opt: no-new-privileges:true`; mounts Docker socket; exposes HTTP API externally via Traefik with default token `CHANGEME`.

---

### `n8n`

**Path**: [`stacks/n8n/`](../stacks/n8n/)
**Files**: `docker-compose.yml`, `.env.example`, `.gitignore` (ignores `.env`)

Workflow automation and API integration suite.

#### Service: `n8n`
- **Image**: `docker.n8n.io/n8nio/n8n:latest`
- **Ports**: No published host ports. Routed by Traefik on container port `5678`.
- **Volumes**: `n8n_data:/home/node/.n8n`.
- **Networks**: `proxy_proxy` (external).
- **Deploy**: `restart_policy.condition: unless-stopped` *(invalid in Docker Swarm `deploy.restart_policy.condition`, which only accepts `none`, `on-failure`, or `any`)*.
- **Environment variables**:
  - `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true`
  - `N8N_HOST=n8n.${BASE_HOSTNAME:-localhost}`
  - `N8N_PORT=5678`
  - `N8N_PROTOCOL=https`
  - `N8N_RUNNERS_ENABLED=true`
  - `NODE_ENV=production`
  - `WEBHOOK_URL=https://n8n.${BASE_HOSTNAME:-localhost}/`
  - `GENERIC_TIMEZONE=${GENERIC_TIMEZONE:-Europe/London}`
  - `TZ=${GENERIC_TIMEZONE:-Europe/London}`
- **Traefik & labels**:
  - `deunhealth.restart.on.unhealthy=true`
  - `traefik.enable=true`, `traefik.docker.network=proxy_proxy`
  - HTTP router `n8n` redirects to HTTPS via `n8n-https-redirect`.
  - HTTPS router `n8n-secure` (`websecure`, ``Host(`n8n.${BASE_HOSTNAME:-localhost}`)``, `tls.certresolver=leresolver`, port `5678`).
- **Security hardening**: `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true`. No `security_opt: no-new-privileges:true`.

---

### `proxy`

**Path**: [`stacks/proxy/`](../stacks/proxy/)
**Files**: `docker-compose.yml`

Provides Traefik v3.5 reverse proxy, self-signed TLS certificate generation, and the shared `proxy_proxy` Swarm overlay network. **Must be deployed before stacks that depend on `proxy_proxy`.**

#### Service: `cert-generator`
- **Image**: `alpine:latest`
- **Purpose**: One-shot init job that generates a 10-year (`-days 3650`) self-signed RSA 4096-bit keypair (`/certs/tls.key` mode `600`, `/certs/tls.crt` mode `644`, subject `/C=US/ST=State/L=City/O=Org/CN=*.warpcode.co.uk`) if `/certs/tls.crt` is absent, then writes `/certs/dynamic.yml` configuring it as Traefik's `default` TLS certificate store.
- **Ports**: None.
- **Volumes**: `certs:/certs`.
- **Networks**: Stack default network.
- **Deploy**: `restart_policy.condition: none` (prevents infinite Swarm restart loop after exit).
- **Security hardening**: `security_opt: ["no-new-privileges:true"]`. Also specifies `cap_add: ["SYS_ADMIN", "NET_ADMIN"]`, which appear unnecessary for running `openssl` and writing `/certs/dynamic.yml`.

#### Service: `reverse-proxy`
- **Image**: `traefik:v3.5`
- **Depends on**: `cert-generator` *(note: `docker stack deploy` ignores `depends_on`, though `--providers.file.watch=true` picks up `/certs/dynamic.yml` once created)*.
- **Command flags**:
  - `--api.insecure=true` *(disables auth on the dashboard/API)*
  - `--api.dashboard=true`
  - `--entrypoints.web.address=:80`
  - `--entrypoints.websecure.address=:443`
  - `--log.level=ERROR`
  - `--providers.docker.exposedbydefault=false`
  - `--providers.docker=true`
  - `--providers.swarm=true`
  - `--providers.file.directory=/certs`
  - `--providers.file.watch=true`
  - Commented out: Let's Encrypt ACME HTTP-challenge flags for `leresolver`.
- **Ports** (all `mode: host`):
  - `80/tcp` → `80/tcp` (HTTP)
  - `443/tcp` → `443/tcp` (HTTPS)
  - Commented out: `8080/tcp` → `8080/tcp`
- **Volumes**: `/var/run/docker.sock:/var/run/docker.sock:ro`, `certs:/certs:ro` *(commented out: `./acme.json:/acme.json`)*.
- **Networks**: `proxy` (creates Swarm overlay network `proxy_proxy`).
- **Deploy**: `restart_policy.condition: on-failure`.
- **Traefik & labels**:
  - `traefik.enable=true`
  - `traefik.providers.docker.network=proxy_proxy` *(non-standard label key; Traefik expects `traefik.docker.network`)*
  - HTTP router `proxy` redirects to HTTPS via `proxy-https-redirect`.
  - HTTPS router `proxy-secure` (`websecure`, ``Host(`proxy.${BASE_HOSTNAME:-localhost}`)``, `tls.certresolver=leresolver`, port `8080`).
- **Security hardening**:
  - `security_opt: ["no-new-privileges:true"]`
  - `--providers.docker.exposedbydefault=false`
  - **Caveats**: `--api.insecure=true` exposes the Traefik dashboard/API without auth middleware via `https://proxy.${BASE_HOSTNAME:-localhost}`; Docker socket `:ro` mount still grants full Docker API access.
- **Swarm label placement note**: Across all stacks, `traefik.*` labels sit under service-level `labels:` (read by `--providers.docker=true`) rather than `deploy.labels:` (read by `--providers.swarm=true`). This works on a single-node Swarm where Traefik inspects local containers, but multi-node Swarm deployments require `deploy.labels:`.

---

### `recipes`

**Path**: [`stacks/recipes/`](../stacks/recipes/)
**Files**: `docker-compose.yml`, `.gitignore` (ignores `assets/`)

Self-hosted recipe management and meal planning.

#### Service: `mealie`
- **Image**: `ghcr.io/mealie-recipes/mealie:v3.0.2` *(pinned version)*
- **Ports**: No published host ports. Routed by Traefik on container port `9000`.
- **Volumes**: `mealie-data:/app/data/`.
- **Networks**: `proxy_proxy` (external).
- **Deploy**: `restart_policy.condition: any`, `resources.limits.memory: 1000M`.
- **Environment variables**:
  - `ALLOW_SIGNUP="false"`
  - `PUID=1000`
  - `PGID=1000`
  - `TZ=Europe/London`
  - `BASE_URL=https://recipes.${BASE_HOSTNAME:-localhost}`
- **Traefik & labels**:
  - `traefik.enable=true` *(`traefik.docker.network` is not explicitly set)*
  - HTTP router `mealie` redirects to HTTPS via `mealie-https-redirect`.
  - HTTPS router `mealie-secure` (`websecure`, ``Host(`recipes.${BASE_HOSTNAME:-localhost}`)``, `tls.certresolver=leresolver`, port `9000`).
- **Security hardening**: Signups disabled (`ALLOW_SIGNUP="false"`), memory cap (`1000M`), runs as UID/GID `1000`. No `security_opt: no-new-privileges:true`.

---

## Legacy Archive (`old/`)

Archived Compose definitions retained strictly for historical reference. Neither is managed by `Makefile` (which only scans `./stacks/*`).

**Both archived files currently fail YAML validation** due to mixed 3/4/5-space indentation left over from historical edits:
- `old/compose/docker-compose.yml` fails with `yaml: line 11: did not find expected key`.
- `old/task-management/docker-compose.yml` fails with `yaml: line 8: did not find expected key`.

### [`old/compose/`](../old/compose/)
Files: `docker-compose.yml`, `.gitignore` (ignores `data/`).

Earlier combined management, registry, and DNS stack using named volumes and a `reverse_proxy` network:
- `portainer` (`portainer/portainer-ce:latest`, `no-new-privileges:true`, `portainer_data`, Traefik `portainer.localhost` and `edge.localhost`)
- `registry` (`registry:2`, port `5000:5000`, `registry_data`, `registry_certs`, `registry_auth`; TLS/htpasswd auth commented out)
- `consul` (`hashicorp/consul`, ports `8300`, `8301/tcp+udp`, `8500`, `8600/tcp+udp`)
- `pihole` (`pihole/pihole:latest`, `cap_add: NET_ADMIN`, `TZ=Europe/London`, `PIHOLE_WEBPASSWORD:-CHANGEME`, `pihole_etc`, `pihole_dnsmasq_d`, Traefik `pihole.localhost`) — superseded by AdGuard Home in `stacks/dns/`
- Commented-out drafts: `mosquitto`, `freshrss` *(empty `image:`)*, `homeassistant`, `zigbee2mqtt`, `nodered`.

### [`old/task-management/`](../old/task-management/)
Files: `docker-compose.yml`, `.gitignore` (ignores `data/`).

Despite the directory name, this contains an earlier bind-mounted (`./data/...`) Portainer and Docker Registry setup attached to external network `proxy_proxy`:
- `portainer` (`portainer/portainer-ce:latest`, `no-new-privileges:true`, `./data/portainer/data:/data`, Traefik `portainer.localhost` and `edge.localhost`)
- `registry` (`registry:2`, port `5000:5000`, `./data/registry/*` bind mounts)
- Same commented-out drafts: `mosquitto`, `freshrss`, `homeassistant`, `zigbee2mqtt`, `nodered`.
