# Secrets Management

Store API keys, passwords, and sensitive data securely. Never hardcode secrets again.

---

## What are Secrets?

**Secrets** are sensitive pieces of information like:
- API keys (OpenAI, Stripe, AWS)
- Database passwords
- OAuth tokens
- Encryption keys
- Service credentials

Instead of hardcoding these in your code or config files, store them in Genie's encrypted Secrets vault.

---

## Why Use Secrets?

### ✅ Security
- **Encrypted at rest** using AES-256
- **Encrypted in transit** over HTTPS
- **Never logged** in plain text
- **Access-controlled** (only you can read them)

### ✅ Convenience
- Access secrets from anywhere (terminal, code, scripts)
- No need to copy/paste API keys
- Update once, use everywhere

### ✅ Safety
- Don't commit secrets to Git
- Don't share secrets in chat
- Don't paste them in plain text files

---

## How to Add a Secret

**Path:** Settings → Secrets → Add New Secret

### Step 1: Click "Add New Secret"

You'll see a form:
- **Name** - Identifier for this secret (e.g., `OPENAI_API_KEY`)
- **Value** - The actual secret (e.g., `sk-abc123...`)
- **Description** (optional) - What this secret is for

### Step 2: Fill in the Details

**Example:**
- Name: `OPENAI_API_KEY`
- Value: `sk-proj-abc123xyz...`
- Description: "OpenAI API key for GPT-4 access"

**Naming conventions:**
- Use UPPERCASE for environment variables (standard practice)
- Use descriptive names: `STRIPE_SECRET_KEY` not `KEY1`
- No spaces (use underscores: `DB_PASSWORD`, not `db password`)

### Step 3: Save

Click **Save Secret**. It's now stored encrypted.

---

## How to Use Secrets

### Option 1: Environment Variables (Recommended)

Genie automatically injects your secrets as environment variables in your terminal sessions.

**Example:**

After adding `OPENAI_API_KEY` as a secret, you can use it in code:

**Python:**
```python
import os

api_key = os.getenv("OPENAI_API_KEY")
print(f"API Key: {api_key[:10]}...")  # Prints first 10 chars
```

**Node.js:**
```javascript
const apiKey = process.env.OPENAI_API_KEY;
console.log("API Key:", apiKey.substring(0, 10) + "...");
```

**Bash:**
```bash
echo $OPENAI_API_KEY
curl -H "Authorization: Bearer $OPENAI_API_KEY" https://api.openai.com/v1/models
```

### Option 2: Config Files (Manual)

You can manually reference secrets in config files using placeholders.

**Example `.env` file:**
```env
OPENAI_API_KEY=${OPENAI_API_KEY}
DATABASE_URL=${DATABASE_URL}
STRIPE_SECRET_KEY=${STRIPE_SECRET_KEY}
```

Genie replaces `${SECRET_NAME}` with the actual value when you run your app.

### Option 3: CLI Command

Get a secret value directly:

```bash
genie secret get OPENAI_API_KEY
```

Output:
```
sk-proj-abc123xyz...
```

Use in scripts:
```bash
API_KEY=$(genie secret get OPENAI_API_KEY)
curl -H "Authorization: Bearer $API_KEY" https://api.openai.com/v1/models
```

---

## Managing Secrets

**Path:** Settings → Secrets

### View All Secrets

You'll see a list of all your secrets:
- **Name** - Identifier
- **Description** - What it's for
- **Created** - When you added it
- **Last Used** - Last time it was accessed

**Security note:** The actual VALUE is never shown in the list (for security). You'll see:
```
OPENAI_API_KEY: ••••••••••••••••
```

### Update a Secret

1. Find the secret in the list
2. Click **Edit**
3. Update the value (you'll need to re-enter it)
4. Click **Save**

### Delete a Secret

1. Find the secret in the list
2. Click **Delete**
3. Confirm

⚠️ **Warning:** Deleting a secret breaks any code/scripts that depend on it.

### Copy a Secret Value

1. Find the secret in the list
2. Click **Reveal**
3. Confirm your identity (password/2FA)
4. The value shows briefly
5. Click **Copy** to copy it to clipboard

**Security:** The value hides automatically after 30 seconds.

---

## Common Secrets to Store

### API Keys
- `OPENAI_API_KEY` - OpenAI API
- `ANTHROPIC_API_KEY` - Claude API
- `STRIPE_SECRET_KEY` - Stripe payments
- `AWS_ACCESS_KEY_ID` - AWS services
- `GITHUB_TOKEN` - GitHub API

### Database Credentials
- `DATABASE_URL` - PostgreSQL connection string
- `MONGO_URI` - MongoDB connection
- `REDIS_URL` - Redis connection

### OAuth Tokens
- `GOOGLE_OAUTH_CLIENT_SECRET` - Google OAuth
- `DISCORD_BOT_TOKEN` - Discord bot
- `TELEGRAM_BOT_TOKEN` - Telegram bot

### Service Credentials
- `SMTP_PASSWORD` - Email sending
- `TWILIO_AUTH_TOKEN` - Twilio SMS
- `SENDGRID_API_KEY` - SendGrid email

---

## Security Best Practices

### ✅ Never Commit Secrets to Git

**Bad:**
```python
# config.py
OPENAI_API_KEY = "sk-proj-abc123..."  # DON'T DO THIS
```

**Good:**
```python
# config.py
import os
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")  # Get from Genie Secrets
```

Add this to `.gitignore`:
```
.env
secrets.json
*.key
```

### ✅ Use Descriptive Names

**Bad:** `KEY1`, `SECRET_2`, `TOKEN`

**Good:** `OPENAI_API_KEY`, `STRIPE_SECRET_KEY`, `DB_PASSWORD`

### ✅ Rotate Secrets Regularly

For high-security environments:
- Rotate API keys every 90 days
- Update database passwords quarterly
- Revoke old tokens after rotation

### ✅ Limit Access

Only add secrets you actually need. Don't store things "just in case."

### ✅ Use Different Secrets for Dev/Prod

**Development:**
- `STRIPE_TEST_KEY`
- `DB_DEV_PASSWORD`

**Production:**
- `STRIPE_LIVE_KEY`
- `DB_PROD_PASSWORD`

Keep them separate.

---

## Secrets vs Environment Variables

**What's the difference?**

| Feature | Genie Secrets | Manual Env Vars |
|---------|---------------|------------------|
| Encryption | ✅ Encrypted | ❌ Plain text |
| Synced across servers | ✅ Yes | ❌ No (manual copy) |
| UI management | ✅ Settings panel | ❌ Edit files manually |
| Git-safe | ✅ Never committed | ⚠️ Easy to commit accidentally |
| Access control | ✅ Account-based | ❌ Anyone with file access |
| Audit logs | ✅ Tracked | ❌ No tracking |

**Recommendation:** Use Genie Secrets for anything sensitive. Use manual env vars for non-sensitive config (like `NODE_ENV=production`).

---

## Exporting Secrets (Backup)

Want to back up your secrets?

### Step 1: Export

**Path:** Settings → Secrets → Export

Click **Export Secrets**. You'll download a JSON file:

```json
{
  "secrets": [
    {
      "name": "OPENAI_API_KEY",
      "value": "sk-proj-abc123...",
      "description": "OpenAI API key"
    },
    {
      "name": "DATABASE_URL",
      "value": "postgresql://user:pass@host/db",
      "description": "Production database"
    }
  ],
  "exported_at": "2026-03-25T04:08:00Z"
}
```

### Step 2: Store Safely

**DO:**
- Store in a password manager (1Password, Bitwarden)
- Encrypt the file with GPG
- Store on an encrypted drive

**DON'T:**
- Commit to Git
- Email it
- Store in plain text

### Step 3: Import (if needed)

To import secrets on a new server or after re-install:

**Path:** Settings → Secrets → Import

Upload the JSON file. All secrets get restored.

---

## Troubleshooting

**Problem: Secret not available as environment variable**  
**Fix:**
1. Check the secret name (case-sensitive: `OPENAI_API_KEY` ≠ `openai_api_key`)
2. Restart your terminal session (secrets inject at session start)
3. Verify the secret exists: `genie secret list`

**Problem: "Access denied" when revealing a secret**  
**Fix:**
- Re-authenticate (password/2FA)
- Check if your session expired (log out, log back in)
- Verify you own this account (can't access other people's secrets)

**Problem: Secret value has special characters breaking scripts**  
**Fix:**
- Wrap in quotes: `API_KEY="${API_KEY}"`
- Escape special chars: `PASSWORD="pass\$word"`
- Use single quotes in bash: `PASSWORD='pass$word'`

**Problem: Can't delete a secret**  
**Fix:**
- Check if it's in use by a running process (stop the process first)
- Verify you have permission (account owner only)

---

## Advanced: Secret Scoping

**Coming soon:** Scope secrets to specific servers or projects.

**Example:**
- `OPENAI_API_KEY` (global) - Available on all servers
- `PROD_DB_PASSWORD` (production server only) - Only on prod server
- `DEV_DB_PASSWORD` (dev server only) - Only on dev server

For now, all secrets are global (available on all your servers).

---

## What's Next?

- [Security best practices →](../security/best-practices.md)
- [Enable backups →](backups.md)
- [Account security settings →](account-security.md)
- [Advanced settings →](advanced.md)

---

**Keep your secrets secret. Let Genie handle the security.**
