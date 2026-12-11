# FreeLLMAPI Remote Deployment

Run the official pinned image on a manually created Render Free **Existing Image** Web Service. Render Free has no persistent disk or Shell access and spins down after inactivity. SQLite state survives only when the image uploads an encrypted backup to a private Hugging Face repository and restores it on startup. A healthy HTTP response alone does not demonstrate persistence. `render.yaml` is an optional Blueprint reference, not the deployment path for the existing service; it does not create the required Secret File or Hugging Face repository.

## Prepare

1. Create a **private Hugging Face model repository** with a `main` branch and a fine-grained token authorized to read and write that repository. The backup URL must have the form `https://huggingface.co/<HF_USERNAME>/<PRIVATE_REPO>/resolve/main/freellmapi.db.backup`. Do not use a read-only or expiring download URL. Keep both the private repository and token protected; the backup is encrypted, not public data.
2. In Render, create or edit a Free Web Service using **Existing Image** `ghcr.io/tashfeenahmed/freellmapi:v0.16.70`. Do not select a Git/Dockerfile build, add a disk, or set `PORT` manually.
3. Under Environment > Secret Files, create a file with the **filename** `freellmapi.config.json`. Use `freellmapi.config.json.template` as the shape for valid JSON with your actual admin, provider keys, and optional routing. Render mounts it at `/etc/secrets/freellmapi.config.json`; there is no custom mount-path setting. Never commit or share a populated config, credentials, or tokens.
4. Under Environment > Environment Variables, set `NODE_ENV=production`, `HOST=0.0.0.0`, `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true`, `TRUST_PROXY=1`, `FREEAPI_CONFIG_PATH=/etc/secrets/freellmapi.config.json`, `FREEAPI_DB_BACKUP_URL` to your private repository URL above, and `FREEAPI_DB_BACKUP_INTERVAL_MS=300000`. Set `FREEAPI_DB_BACKUP_TOKEN` to the repository's read/write token and `ENCRYPTION_KEY` to your **existing** 64-character hex key. Generate a new key only for a genuinely new installation (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`). Keep the key unchanged for restores; the backup uses it unless `FREEAPI_DB_BACKUP_KEY` was explicitly configured. Store it securely outside Git. The `.env.example` is a reference, not a file to deploy with filled-in secrets. Save and deploy.

## Verify Backup And Restore

1. Inspect Render logs for successful config application and `[db-backup] uploaded ... to ...`. An initial backup GET 404 is normal before the first upload. Do not redeploy merely because `/api/ping` responds or logs say `Database initialized`; neither proves the backup succeeded.
2. Once upload is confirmed, check `https://<service>.onrender.com/api/ping`, log in, inspect provider keys, and save the unified API key in a password manager. Change the admin password in the dashboard and wait for the **next confirmed upload** before testing persistence.
3. Redeploy from the Render service dashboard (or let the Free service spin down and wake it). Check logs for `[db-backup] restored ... from ...` **before** `Database initialized`. Verify the changed admin password, provider keys, and the **same** unified key using `curl -H "Authorization: Bearer <UNIFIED_KEY>" https://<service>.onrender.com/v1/models`. OpenAI-compatible clients use `https://<service>.onrender.com/v1`; Anthropic-compatible clients use `https://<service>.onrender.com/v1/messages`.

## Troubleshooting And Limits

- If the config path fails with `ENOENT`, verify the Secret File filename and `FREEAPI_CONFIG_PATH`. If it fails with `EACCES`, remove `FREEAPI_CONFIG_PATH` and set `FREEAPI_CONFIG_JSON` to the **entire JSON document** as a Render environment variable. Inline JSON takes precedence over the path. Do not set it to a filename, and do not use Shell or chmod on Free.
- If config validation fails, check the image's v0.16.70 schema and `[config]` warnings; unknown fields or invalid JSON can stop startup. `injected env (0) from .env` reports dotenv file loading, not the number of Render environment variables.
- If upload fails with 401/403, check token scope and private repository access; a commit 404 suggests the repository, branch, or path is wrong. If restore cannot decrypt, recover the original encryption or explicitly configured backup key. Do not overwrite a valid remote backup with a new empty database.
- Free instances can take roughly a minute to wake. Backups are periodic snapshots, not transactional storage: changes since the last confirmed upload can be lost on sleep, restart, or redeploy. Render Free outbound limits and remote backup availability also affect reliability. Provider seeding does not preserve the generated unified key on its own.

The backup/restore procedure is **not yet verified on a live service**; complete the log and key checks above before treating the deployment as persistent.
