# PRD: FreeLLMAPI on Render Free

## Context And Scope

- Deploy a single-user public endpoint from `ghcr.io/tashfeenahmed/freellmapi:v0.16.70` as a manually created Render Free **Existing Image** Web Service. No Dockerfile build, disk, or manually set `PORT`.
- Seed admin and provider keys using a Render Secret File, not a credential-bearing Git file. Keep the existing `ENCRYPTION_KEY` for restores.
- Preserve SQLite state using the image's built-in encrypted backup to a private Hugging Face model repository with a read/write token. Render Free has an ephemeral filesystem, spins down when idle, and has no Shell access.
- `render.yaml` is an optional configuration reference, not a replacement for creating the Secret File, repository, and token in the manual deployment.

## Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | Bind to `0.0.0.0`, serve `/api/ping` and the public OpenAI-compatible `/v1` and Anthropic-compatible `/v1/messages` endpoints. |
| FR-2 | Load `admin`, `keys`, and optional `routing` from `/etc/secrets/freellmapi.config.json` using `FREEAPI_CONFIG_PATH`; never commit populated config. |
| FR-3 | Set `ENCRYPTION_KEY` to the existing 64-hex-character value, `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true`, and `TRUST_PROXY=1` in Render. |
| FR-4 | Back up encrypted SQLite to `https://huggingface.co/<HF_USERNAME>/<PRIVATE_REPO>/resolve/main/freellmapi.db.backup` with `FREEAPI_DB_BACKUP_TOKEN` and `FREEAPI_DB_BACKUP_INTERVAL_MS=300000`; restore before database initialization on restart. |
| FR-5 | Preserve the unified API key, changed admin password, provider keys, and dashboard settings across successful backup/restore cycles. |

## Security And Operational Constraints

- Supply provider keys and the initial admin password via Render's Secret File (or Render's `FREEAPI_CONFIG_JSON` fallback); the database also holds application state. Keep the Hugging Face token and encryption key in Render environment variables, never in Git or chat. Keep the repository private. Protect the unified API key like a password.
- If `/etc/secrets/freellmapi.config.json` is unreadable (`EACCES`), remove `FREEAPI_CONFIG_PATH` and use the complete JSON document in `FREEAPI_CONFIG_JSON`; inline JSON takes precedence. `ENOENT` instead means the path or filename is wrong.
- Reuse the original encryption key for an existing backup; the backup encryption defaults to that key unless `FREEAPI_DB_BACKUP_KEY` was explicitly set. Do not overwrite a good backup with a fresh empty DB after decryption failure.
- Free tier cannot promise always-on latency. Encrypted backups are periodic snapshots, not synchronous durability; recent updates can be lost before upload. Remote availability and outbound limits remain risks.

## Success Criteria

1. Logs show config applied and `[db-backup] uploaded ... to ...`; `/api/ping` alone is insufficient. Initial remote GET 404 is expected before the first upload.
2. After changing the admin password, logs show another successful upload before redeploy or idle spin-down.
3. On the next start, logs show `[db-backup] restored ... from ...` before `Database initialized`; changed password and provider keys remain and the same unified key works at `/v1/models`.

Live upload and restore have **not yet been validated**. Do not report persistence as established until all three criteria are observed.
