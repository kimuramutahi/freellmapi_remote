# FreeLLMAPI Remote Deployment

This project deploys a single-user FreeLLMAPI instance to Render using a Persistent Disk.

## Setup

1. **Config**: 
   - Copy `freellmapi.config.json.template` to `freellmapi.config.json`.
   - Update `email`, `password`, and your `platform` keys.
2. **Secrets**: 
   - Generate a 64-char hex key: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`. 
   - You will paste this into the Render service dashboard during setup.
3. **Deploy**:
   - Create a GitHub repository and push these files.
   - Go to Render Dashboard -> New -> Blueprint -> Select your repository.
   - During blueprint apply, Render will ask for the `ENCRYPTION_KEY`. Paste the key from step 2.

## Validation

1. **Wait for Live**: Wait for the service to show "Live" status.
2. **Ping**: `curl https://<service>.onrender.com/api/ping` (Expected: 200 OK)
3. **Login**: Open the Dashboard (`https://<service>.onrender.com`). Login with `admin` credentials from your config.
4. **Key Check**: Navigate to **Keys** page. All providers should show green health status.
5. **API Test**: 
   - Copy the "Unified API Key" from the Dashboard.
   - Test: `curl -H "Authorization: Bearer <UNIFIED_KEY>" https://<service>.onrender.com/v1/models`
6. **Usage**:
   - OpenAI-compatible: `https://<service>.onrender.com/v1`
   - Anthropic/Claude Code: `https://<service>.onrender.com/v1/messages`

## Maintenance

- **Redeploy**: Manual trigger via Render Dashboard (Dashboard > Service > Manual Deploy > Deploy latest commit).
- **Security**: Immediately change the admin password via Settings on first login.
