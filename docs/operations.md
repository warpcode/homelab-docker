# Operations, Workflows & Audit Notes

Operational guide for validating, deploying, updating, and troubleshooting the Swarm stacks in this repository. For per-stack configuration details, see [stacks.md](stacks.md).

---

## First-Time Deployment Order

`Makefile` expands `STACKS_DIRS` alphabetically (`ai`, `dns`, `documents`, `management`, `n8n`, `proxy`, `recipes`). Because `ai`, `dns`, `management`, `n8n`, and `recipes` all attach to the external overlay network `proxy_proxy`—which is created by `stacks/proxy`—**running `make deploy` on a fresh Swarm cluster will fail on the first stack**.

Deploy `proxy` first:

```bash
# 1. Verify Docker Swarm is active and check your target context
docker context show
docker info --format '{{.Swarm.LocalNodeState}}'

# 2. Deploy proxy to create the proxy_proxy overlay network and TLS certs volume
make deploy-proxy

# 3. Wait until cert-generator finishes and reverse-proxy is running
docker stack services proxy

# 4. Deploy remaining stacks (choose dns OR documents, not both on one node — port 3000 collides)
make deploy-management deploy-dns deploy-ai deploy-n8n deploy-recipes
```

> **Caution**: Running bare `make` executes the first target in [`Makefile`](../Makefile), which is `deploy` (deploys every stack). Always pass an explicit target.

---

## Environment Loading & Secrets

1. Copy [`example.envrc`](../example.envrc) to `.envrc` (gitignored) and fill in values from your secrets manager (e.g., KeePass).
2. Allow `direnv` to load the file: `direnv allow`.
3. Add any optional stack variables not listed in `example.envrc` if you deploy those stacks:
   - `WATCHTOWER_API_TOKEN` (used by `stacks/management` — avoid the default `CHANGEME`)
   - `PAPERLESS_API_TOKEN`, `PAPERLESS_API_USER` (used by `stacks/documents`)
   - `GENERIC_TIMEZONE` (used by `stacks/n8n`; defaults to `Europe/London`)
4. **Without `direnv`**: export variables manually before deploying, because `docker stack deploy` does **not** automatically read `.env` files inside stack directories:
   ```bash
   set -a && source .env && set +a
   make deploy-ai
   ```
   (The same applies to `make validate` when checking with real variable values.)

---

## Validation

Run non-destructive Compose validation across all active stacks (or a single stack):

```bash
make validate
make validate-ai
```

This runs `docker compose -f stacks/<stack>/docker-compose.yml config -q` and requires no running Docker daemon or Swarm cluster.

### Expected Warnings When Validating Without Host Env
When run with no exported secrets or on a non-Swarm machine, `make validate` exits `0` with warnings such as:
- `ai`: unset `GEMINI_API_KEY`, `GITHUB_API_KEY`, `GROQ_API_KEY`, `OPENAI_API_KEY`, `OPENROUTER_API_KEY` defaulting to blank strings.
- `documents`: unset `PAPERLESS_API_TOKEN` defaulting to a blank string.
- `dns` and `proxy`: `ports[].mode: host is only honored by the Swarm routing mesh`.

---

## Updating, Restarting & Teardown

### Updating Config or Image Tags
```bash
# Re-apply a stack after editing docker-compose.yml or config files (e.g., litellm-config.yml)
make deploy-<stack>

# Update all stacks (once proxy_proxy already exists)
make deploy
```

Note that `make restart-<stack>` runs the exact same `docker stack deploy` command as `make deploy-<stack>`. Docker Swarm only recreates tasks when the service spec changes (note: Swarm configs like `litellm-config` are immutable unless renamed or recreated via stack update/redeploy).

### Forcing a Task Restart
To force-restart an unchanged service (e.g., after rotating a mounted file or pulling a floating `:latest` tag):

```bash
docker service update --force <stack>_<service>
# Example:
docker service update --force ai_open-webui
```

### Automated Updates (Watchtower)
`stacks/management` deploys `containrrr/watchtower` with `WATCHTOWER_CLEANUP="true"` and `WATCHTOWER_SCHEDULE=0 * * * * *`. See [Known Issues & Audit Findings](#known-issues--audit-findings) regarding the 6-field cron schedule firing every minute and the default API token.

### Stopping & Removing Stacks
`make stop-<stack>` and `make down-<stack>` both run `docker stack rm <stack>` (and `make stop` / `make down` remove every stack under `stacks/*`).

```bash
make stop-n8n
# or alias:
make down-n8n
```

Removing a stack deletes its services and stack-owned overlay networks, **while preserving named volumes**.

### Persistent Named Volumes (Backup Targets)

| Stack | Named Volume(s) | Container Path |
|---|---|---|
| `ai` | `openwebui_data` | `/app/backend/data` |
| `dns` | `adguard_work`, `adguard_config` | `/opt/adguardhome/work`, `/opt/adguardhome/conf` |
| `management` | `portainer_data` | `/data` |
| `n8n` | `n8n_data` | `/home/node/.n8n` |
| `proxy` | `certs` | `/certs` |
| `recipes` | `mealie-data` | `/app/data/` |

*(Note: `documents/paperless-ai` currently has no active persistent volume — its bind mount is commented out.)*

---

## Using Helper Scripts

### `stacks/ai/group_filter_llms.sh`
Queries LiteLLM's `/v1/models` endpoint, groups model IDs by the final path segment after `/`, removes preview/deprecated/beta/embedding/tts/`*`/dated (`YYYY-MM-DD`) entries, and pretty-prints the JSON output:

```bash
./stacks/ai/group_filter_llms.sh
```

Prerequisites: `bash`, `curl`, `jq`, and reachable `http://litellm.ai.localhost/v1/models` accepting `Authorization: Bearer sk-1234` (both the URL and token are currently hardcoded in the script).

---

## Troubleshooting

| Symptom | Likely Cause | Check / Fix |
|---|---|---|
| `network proxy_proxy declared as external, but could not be found` | `make deploy` ran alphabetically before `proxy` | Run `make deploy-proxy` first and confirm with `docker network ls \| grep proxy_proxy` |
| Port `3000` bind failure when deploying `dns` and `documents` | `adguardhome` (`mode: host` `3000`) and `paperless-ai` (`3000:3000`) share host port `3000` | Deploy only one of the two on the same node, or remap one port |
| Port `53` bind failure on `adguardhome` | Host DNS stub listener (e.g., `systemd-resolved`) holds port `53` | Check `ss -tulpn \| grep :53` on the Swarm node |
| Browser TLS warning on `https://*.localhost` | Let's Encrypt `leresolver` is commented out; Traefik serves the self-signed `CN=*.warpcode.co.uk` cert | Expected in local/self-signed mode; configure ACME `leresolver` in `stacks/proxy` for trusted certs |
| `litellm.ai.<domain>` does not answer on HTTPS | HTTPS router and redirect middleware are commented out in `stacks/ai/docker-compose.yml` | Use `http://litellm.ai.${BASE_HOSTNAME:-localhost}` until TLS labels are enabled |
| `open-webui` cannot reach LiteLLM on custom domain / `localhost` | `OPENAI_API_BASE_URLS` is hardcoded to `http://litellm.ai.warpcode.co.uk/v1` | Override/update `OPENAI_API_BASE_URLS` (e.g., `http://litellm:4000/v1` on the shared `default` network) |
| `open-webui` stays exited after crash or reboot | `deploy.restart_policy.condition` is set to `none` | Check `docker service ps ai_open-webui` and restart manually |
| `n8n` restart policy rejected or ignored by Swarm | `condition: unless-stopped` is invalid in Swarm (valid: `none`, `on-failure`, `any`) | Inspect `docker service inspect n8n_n8n` and verify behavior |
| `deunhealth` does not restart unhealthy containers | `network_mode: "none"` is unsupported in Swarm, and active compose files lack `healthcheck:` blocks | Check `docker service logs management_deunhealth` |
| `litellm` rejects requests or fails upstream | Missing API key env var or `LITELLM_MASTER_KEY` mismatch (remember `docker stack deploy` ignores `.env`) | Verify exported env vars before running `make deploy-ai` |
| `cert-generator` exits with code 0 (looks "0/1" in `docker stack services proxy`) | Intentional one-shot init job with `restart_policy.condition: none` | Confirm completion with `docker service ps proxy_cert-generator` and check `/certs` volume |
| `old/*/docker-compose.yml` fails `docker compose config` | Mixed indentation in archived files | Expected; archived files are kept for historical reference only |

---

## Known Issues & Audit Findings

Documented from auditing the current repository state (no Compose files, scripts, or `Makefile` were modified during this audit):

### Security
- **Commented-out token literal** — `stacks/documents/docker-compose.yml:81` contains a hardcoded commented-out `PAPERLESS_API_TOKEN` value under `paperless-gpt`. Remove it and rotate the token if it was ever active.
- **Over-privileged `cert-generator`** — `stacks/proxy/docker-compose.yml:6-8` grants `SYS_ADMIN` and `NET_ADMIN` to a container that only runs `openssl` and writes `/certs/dynamic.yml`.
- **Unauthenticated Traefik dashboard** — `stacks/proxy/docker-compose.yml:49` enables `--api.insecure=true` and exposes port `8080` at `https://proxy.${BASE_HOSTNAME:-localhost}` with no auth middleware.
- **Default credentials/tokens** — `LITELLM_MASTER_KEY` falls back to `sk-1234` (`stacks/ai/docker-compose.yml:24`, `105`), and `WATCHTOWER_HTTP_API_TOKEN` falls back to `CHANGEME` (`stacks/management/docker-compose.yml:69`).
- **Docker socket exposure** — `portainer`, `deunhealth`, `watchtower`, and `reverse-proxy` mount `/var/run/docker.sock:ro`; `:ro` does not restrict read/write HTTP API calls to the Docker daemon.
- **Missing `no-new-privileges:true`** — Enforced on `adguardhome`, `portainer`, `cert-generator`, and `reverse-proxy`, but absent on `litellm`, `open-webui`, `paperless-ai`, `deunhealth`, `watchtower`, `n8n`, and `mealie`.
- **HTTP-only `litellm`** — `stacks/ai/docker-compose.yml` comments out the HTTPS redirect and `websecure` router, transmitting `Authorization` bearer headers over plaintext HTTP.

### Configuration & Swarm Compatibility
- **Watchtower cron schedule** — `stacks/management/docker-compose.yml:67` sets `WATCHTOWER_SCHEDULE: 0 * * * * *` (6-field cron: runs **every minute** at `:00`, rather than hourly `0 0 * * * *`).
- **Port `3000` collision** — `adguardhome` (`mode: host` `3000`) and `paperless-ai` (`3000:3000`) collide on single-node deployments.
- **Hardcoded `open-webui` backend URL** — `stacks/ai/docker-compose.yml:104` hardcodes `http://litellm.ai.warpcode.co.uk/v1` instead of `http://litellm:4000/v1` or `${BASE_HOSTNAME}`.
- **Invalid Swarm `restart_policy`** — `stacks/n8n/docker-compose.yml:18` uses `unless-stopped` (Swarm only supports `none`, `on-failure`, `any`).
- **Swarm-unsupported `network_mode`** — `stacks/management/docker-compose.yml:49` sets `network_mode: "none"` on `deunhealth`.
- **Non-standard Traefik label** — `stacks/proxy/docker-compose.yml:92` sets `traefik.providers.docker.network=proxy_proxy` instead of `traefik.docker.network=proxy_proxy`. `portainer`, `watchtower`, and `mealie` omit `traefik.docker.network`.
- **Service-level vs `deploy.labels`** — Traefik labels are placed at container level (`labels:`) rather than `deploy.labels:`, relying on `--providers.docker=true` (single-node Swarm only).
- **Missing `depends_on` ordering in Swarm** — `docker stack deploy` ignores `depends_on` on `reverse-proxy` (mitigated by `--providers.file.watch=true`).
- **Missing persistence on `paperless-ai`** — `./data/paperless-ai_data:/app/data` is commented out in `stacks/documents/docker-compose.yml:59-60`.
- **Hardcoded values in `group_filter_llms.sh`** — `stacks/ai/group_filter_llms.sh:4` hardcodes `http://litellm.ai.localhost/v1/models` and `Bearer sk-1234`.
- **Stale inline comments in `litellm-config.yml`** — `retry_delay: 30` is commented `# 1 second delay between retries`; Gemini `rpm`/`tpm` values (`5`/`10`, `250000`) differ from adjacent comments (`15 RPM`, `32k tokens`).
- **`Makefile` hygiene** — Line 1 has a leading space; aggregate targets (`deploy`, `stop`, `restart`, `down`, `validate`) lack `.PHONY`; `deploy` is the default target and runs alphabetically (`ai` before `proxy`).
- **`example.envrc` completeness** — Omits `WATCHTOWER_API_TOKEN`, `PAPERLESS_API_TOKEN`, `PAPERLESS_API_USER`, and `GENERIC_TIMEZONE`.
- **Broken YAML in `old/`** — Both archived files under `old/` have mixed indentation and fail `docker compose config -q`.
