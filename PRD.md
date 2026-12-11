# PRD: FreeLLMAPI on Render (Option A)

## Context

- **Upstream:** `tashfeenahmed/freellmapi` (TypeScript monorepo, server = Node/Express + SQLite, client = React dashboard).
- **Current stable release:** `v0.16.70`.
- **Published Docker image (multi-arch):** `ghcr.io/tashfeenahmed/freellmapi:v0.16.70` (also `latest`, `main`, `sha-*`).
- **Target:** Public endpoint reachable from any device, with the user's own provider keys pre-loaded.
- **Chosen approach:** Render Web Service using the official GHCR image + Render Persistent Disk at `/app/server/data` + unattended key seeding via `FREEAPI_CONFIG_PATH`.

---

## Goals
1. Run FreeLLMAPI server as a public HTTPS endpoint on Render.
2. Provider API keys (Groq, Google, OpenRouter, etc.) are pre-loaded and survive redeploys.
3. Endpoint is reachable from any device on the internet via `https://<service>.onrender.com/v1` (OpenAI-compatible) and `https://<service>.onrender.com/v1/messages` (Anthropic/Claude Code).
4. Deployment is reproducible: all configuration is versioned in `freellmapi_remote` and can be re-applied by an automated agent.

## Non-Goals
- Local Docker / LAN deployment (covered by Option B, out of scope).
- Forking/building the image from source (we use the official GHCR image).
- Multi-user / team tenancy (FreeLLMAPI is single-user by design).
- Custom domain / TLS termination beyond Render's built-in `onrender.com` cert.

## Users
- **Primary:** The requester (single human operator).
- **Clients:** Any OpenAI-compatible SDK / CLI (Cursor, Codex, Claude Code, `openai` Python/JS, etc.) configured with the service URL and the unified API key.

## Functional Requirements
| ID | Requirement |
|----|-------------|
| FR-1 | Service runs on Render Web Service, pinned to image `ghcr.io/tashfeenahmed/freellmapi:v0.16.70`. |
| FR-2 | A Render Persistent Disk (≥1 GB) is mounted at `/app/server/data` and persists SQLite DB + encrypted keys across redeploys. |
| FR-3 | Provider keys are seeded at first boot from a JSON config file (`freellmapi.config.json`) via `FREEAPI_CONFIG_PATH`. No manual dashboard import required. |
| FR-4 | An admin account is created automatically at first boot (closes the setup-code window). |
| FR-5 | Health check endpoint `/api/ping` returns 200; used by Render for liveness. |
| FR-6 | Environment variables set per spec below (encryption, host binding, SSRF guard, proxy trust). |
| FR-7 | The public endpoint accepts requests from any device on the internet. |
| FR-8 | Unified API key from the dashboard is the sole credential for `/v1` and `/v1/messages`. |

## Non-Functional Requirements
| ID | Requirement |
|----|-------------|
| NFR-1 | **Availability:** Paid Render Starter plan (512 MB or 1 GB) — free tier spins down after inactivity, violating "any device, always reachable." |
| NFR-2 | **Security:** `ENCRYPTION_KEY` is a unique 64-char hex per deployment, stored only as a Render secret. `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true` prevents SSRF. `TRUST_PROXY=1` for correct client-IP rate limiting behind Render's LB. |
| NFR-3 | **Secrets hygiene:** Provider keys exist only in the seed config file (mounted on the encrypted persistent disk), never in repo or env vars. |
| NFR-4 | **Observability:** Render logs show startup, health checks, and request traffic. Dashboard at `/` shows live analytics. |
| NFR-5 | **Reproducibility:** All config lives in `freellmapi_remote/` as code; an implementation agent can re-create the service from scratch. |

## Security Considerations
- `/v1` is protected **only by the unified API key** — treat it like a password. Rotate if exposed.
- `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true` blocks custom-provider URLs pointing at cloud metadata / private IPs.
- `ENCRYPTION_KEY` encrypts the SQLite key store; generate a fresh one per environment (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`).
- Admin password in seed config is temporary; change it on first login via the dashboard.

## Success Criteria
- `curl https://<service>.onrender.com/api/ping` → 200 OK.
- `curl -H "Authorization: Bearer <unified-key>" https://<service>.onrender.com/v1/models` returns a model list.
- Dashboard loads at `https://<service>.onrender.com` without a setup code (admin pre-created).
- Provider keys added in seed config appear in the dashboard (Keys page) after first boot.
- Redeploy (Render "Manual Deploy") preserves keys and DB (disk is re-attached).

## Out of Scope
- Custom domain / Cloudflare / Caddy in front.
- Watchtower auto-update profile (optional, not needed for pinned image).
- Outbound proxy (`PROXY_URL`) — add later if provider geo-blocks require it.
- Backup/restore of the SQLite DB beyond the persistent disk.

## Environment Variable Spec
| Variable | Value | Notes |
|----------|-------|-------|
| `NODE_ENV` | `production` | Standard. |
| `HOST` | `0.0.0.0` | Bind all interfaces; Render publishes the port. |
| `ENCRYPTION_KEY` | 64-char hex | **Render secret**, not in repo. Store in a password manager. |
| `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS` | `true` | Mandatory for public installs (SSRF guard). |
| `TRUST_PROXY` | `1` | Render's LB is one hop; rate limits/analytics see real client IPs. |
| `FREEAPI_CONFIG_PATH` | `/app/server/data/freellmapi.config.json` | Seeds admin + keys idempotently at every boot. |
| `PORT` | (Render-injected) | Do **not** hardcode. |

## Client URL Reference
- OpenAI-compatible: `https://<service>.onrender.com/v1`
- Anthropic/Claude Code: `https://<service>.onrender.com/v1/messages`
