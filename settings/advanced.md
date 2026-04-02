# Advanced Settings

Power-user features. SSH keys, API tokens, webhooks, and more.

---

## SSH Access (Pro Plan)

**Connect to your server from your terminal:**

```bash
ssh your-server@genie.deva.me
```

No browser needed. Full terminal power.

### Enable SSH Access

**Step 1:** Settings → Advanced → SSH Access

**Step 2:** Click **Enable SSH**

**Step 3:** Add your public SSH key

**Generate a key (if you don't have one):**
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

**Copy your public key:**
```bash
cat ~/.ssh/id_ed25519.pub
```

**Paste into Genie:**
Settings → Advanced → SSH Access → Add Key

**Step 4:** Test connection

```bash
ssh ubuntu@your-server.genie.deva.me
```

---

## API Tokens

**Automate Genie operations via API.**

### Use Cases:
- CI/CD pipelines (trigger deploys from GitHub Actions)
- Monitoring scripts (check server status)
- Custom dashboards (pull metrics)
- Webhooks (receive events)

### Create an API Token

**Step 1:** Settings → Advanced → API Tokens

**Step 2:** Click **Create New Token**

**Step 3:** Name it (e.g., "GitHub Actions", "Monitoring Script")

**Step 4:** Choose permissions:
- Read-only (safe for monitoring)
- Deploy (can trigger deploys)
- Full access (can do everything)

**Step 5:** Copy token immediately

⚠️ **Warning:** Token shown only once. Save it in your password manager or `.env` file.

**Example usage:**
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  https://api.genie.deva.me/v1/servers/status
```

### Revoke a Token

**If compromised or no longer needed:**

Settings → Advanced → API Tokens → [Token] → Revoke

Token stops working immediately.

---

## Webhooks

**Get notified about events in real-time.**

### What are Webhooks?

When something happens in Genie (deploy completes, server restarts, error occurs), Genie sends an HTTP POST to your URL.

### Use Cases:
- Slack notifications ("Deploy succeeded!")
- Custom monitoring dashboards
- Trigger other automation (IFTTT, Zapier)
- Log aggregation

### Set Up a Webhook

**Step 1:** Settings → Advanced → Webhooks

**Step 2:** Click **Add Webhook**

**Step 3:** Enter your endpoint URL

```
https://your-app.com/genie-webhook
```

**Step 4:** Choose events to receive:
- `server.started`
- `server.stopped`
- `server.restarted`
- `deploy.started`
- `deploy.completed`
- `deploy.failed`
- `backup.created`
- `error.occurred`

**Step 5:** Test it

Click **Send Test Event**. Check if your endpoint received the POST.

**Step 6:** Save

### Webhook Payload Example

```json
{
  "event": "deploy.completed",
  "server_id": "srv_abc123",
  "server_name": "Production Server",
  "timestamp": "2026-03-25T19:22:00Z",
  "data": {
    "commit": "a3f2c1b",
    "branch": "main",
    "duration_seconds": 45
  }
}
```

### Secure Your Webhook

**Verify requests are from Genie:**

Genie signs webhooks with HMAC-SHA256.

**Check the signature:**
```python
import hmac
import hashlib

def verify_webhook(request_body, signature, secret):
    expected = hmac.new(
        secret.encode(),
        request_body.encode(),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature)
```

**Webhook secret:** Settings → Advanced → Webhooks → [Your Webhook] → Secret

---

## Custom Domains (Pro Plan)

**Use your own domain instead of `*.genie.deva.me`**

### Example:
- Before: `my-server-abc123.genie.deva.me`
- After: `dev.yourcompany.com`

### Set Up Custom Domain

**Step 1:** Add domain in Genie

Settings → Advanced → Custom Domains → Add Domain

Enter: `dev.yourcompany.com`

**Step 2:** Configure DNS

**Add CNAME record at your DNS provider:**

```
Type: CNAME
Name: dev
Value: your-server.genie.deva.me
TTL: 3600
```

**Or A record:**
```
Type: A
Name: dev
Value: (IP provided by Genie)
```

**Step 3:** Verify

Genie checks DNS automatically. Takes 1-60 minutes.

**Step 4:** SSL Certificate

Genie provisions Let's Encrypt certificate automatically. Takes 2-5 minutes.

**Done!** Your server is now accessible at `https://dev.yourcompany.com`

---

## Environment Variables (Advanced)

**Beyond Secrets: Complex environment configs**

### Difference: Secrets vs Env Vars

| Feature | Secrets | Env Vars (Advanced) |
|---------|---------|---------------------|
| Encrypted | ✅ Yes | ❌ No |
| Use for | API keys, passwords | Non-sensitive config |
| Synced | ✅ Across servers | ⚠️ Per-server |

### Set Advanced Env Vars

Settings → Advanced → Environment Variables

**Example:**
```bash
NODE_ENV=production
DEBUG=false
MAX_WORKERS=4
REGION=us-east-1
```

**Apply changes:** Restart your app to load new vars.

---

## Cron Jobs

**Schedule tasks to run automatically.**

### Use Cases:
- Daily database backups
- Clear logs every week
- Send reports every Monday
- Health checks every 5 minutes

### Add a Cron Job

Settings → Advanced → Cron Jobs → Add Job

**Example 1: Daily backup at 2am**
```
0 2 * * * /home/ubuntu/scripts/backup.sh
```

**Example 2: Clear logs every Sunday**
```
0 0 * * 0 rm -rf /var/log/*.gz
```

**Example 3: Health check every 5 minutes**
```
*/5 * * * * curl -s https://healthchecks.io/ping/abc123
```

**Cron syntax:**
```
* * * * * command
│ │ │ │ │
│ │ │ │ └─ Day of week (0-7, Sunday=0 or 7)
│ │ │ └─── Month (1-12)
│ │ └───── Day of month (1-31)
│ └─────── Hour (0-23)
└───────── Minute (0-59)
```

**Helper:** Use [crontab.guru](https://crontab.guru) to build cron expressions.

---

## Log Streaming

**Send logs to external services.**

### Supported Services:
- Datadog
- Splunk
- Loggly
- Papertrail
- Custom syslog endpoint

### Set Up Log Streaming

Settings → Advanced → Log Streaming → Add Destination

**Example: Papertrail**
1. Select "Papertrail"
2. Enter host: `logs.papertrailapp.com`
3. Enter port: `12345`
4. Test connection
5. Save

**Your logs now stream in real-time to Papertrail.**

---

## IP Whitelisting (Enterprise)

**Restrict access to specific IPs.**

### Use Case:
- Only office network can access server
- Only VPN IPs allowed
- Block all except specific IPs

### Add Whitelist

Settings → Advanced → IP Whitelist → Add IP

**Example:**
```
203.0.113.0/24  # Office network
198.51.100.42   # VPN gateway
```

**Save.** Now only these IPs can connect.

⚠️ **Warning:** Don't lock yourself out. Add your current IP first!

---

## Server Limits

**Adjust resource limits (Pro/Enterprise):**

Settings → Advanced → Resource Limits

**CPU Limit:**
- Default: 100% (2 vCPUs)
- Increase: Up to 800% (8 vCPUs)

**Memory Limit:**
- Default: Based on plan
- Increase: Up to 32GB

**Disk I/O Priority:**
- Standard (default)
- High (for database-heavy workloads)

**Why adjust?**
- Prevent runaway processes from killing server
- Allocate more resources to critical apps

---

## Developer Mode

**Extra debugging tools and verbose logging.**

Settings → Advanced → Developer Mode → Enable

**What you get:**
- ✅ Verbose logs (see every HTTP request)
- ✅ Debug console (JavaScript errors visible)
- ✅ API request inspector
- ✅ Performance metrics (response times, memory usage)

**Disable for production** (logs can get huge).

---

## Export Server Configuration

**Download all settings as JSON.**

Settings → Advanced → Export Configuration

**Use cases:**
- Backup your config
- Clone to another server
- Version control your infrastructure
- Share with team

**What's exported:**
```json
{
  "server_name": "Production",
  "env_vars": { ... },
  "cron_jobs": [ ... ],
  "webhooks": [ ... ],
  "ssh_keys": [ ... ],
  "custom_domains": [ ... ]
}
```

**Import to new server:** Settings → Advanced → Import Configuration

---

## Danger Zone

⚠️ **Irreversible actions. Use with caution.**

### Reset Server to Factory Defaults

**Deletes:**
- All files in `~/workspace`
- All installed packages
- All configurations
- All cron jobs
- Everything

**Keeps:**
- Your Genie account
- Your plan/billing
- Backups (can restore from these)

**Use when:**
- Starting a new project
- Server is corrupted beyond repair
- You want a clean slate

Settings → Advanced → Danger Zone → Reset Server

### Delete Server

**Permanently deletes this server.**
- All data erased
- Cannot be recovered (even from backups)
- Billing stops

Settings → Advanced → Danger Zone → Delete Server

---

## Troubleshooting

### Problem: SSH connection refused

**Fix:**
1. Check SSH is enabled (Settings → Advanced → SSH Access)
2. Verify your public key is added
3. Check firewall (port 22 must be open)
4. Try from different network (corporate firewalls block SSH)

### Problem: API token not working

**Fix:**
1. Check token hasn't expired
2. Verify permissions (token might be read-only)
3. Check Authorization header format: `Bearer YOUR_TOKEN`
4. Regenerate token if lost

### Problem: Webhook not receiving events

**Fix:**
1. Check endpoint URL is publicly accessible
2. Test with `curl -X POST https://your-endpoint.com`
3. Verify webhook is enabled
4. Check webhook logs (Settings → Advanced → Webhooks → Logs)

---

## What's Next?

- [Backups →](backups.md)
- [Secrets Management →](secrets.md)
- [Security Overview →](../security.md)
- [API Reference →](../reference.md)

---

**Advanced settings = advanced power. Use responsibly!**
