# Advanced Usage

Power user features for managing multiple servers, custom AI rules, backups, SSH access, and automation.

---

## Managing Multiple Servers

**Pro Mode only.** Run separate servers for development, staging, and production.

### Add a New Server

**1. Go to Settings → Server**

Click **+ Add Server** button

**2. Configure server**

- **Name:** `Production API` (or any name)
- **Region:** US East, EU West, or Asia Pacific
- **Plan:** Inherits your account plan (Plus/Pro)

**3. Server provisions**

Takes 60-90 seconds to:
- Allocate resources
- Install OS (Ubuntu 22.04)
- Configure networking
- Install basic tools

**4. Switch between servers**

Use the **Server Selector** dropdown (top of any page):
- Production API
- Development Server
- Testing Environment

Each server is **completely isolated**—separate filesystems, processes, and network.

---

### Naming & Organizing Servers

Good names help you avoid mistakes (like deploying dev code to production).

**Naming tips:**
```
✅ Good names:
- production-api
- dev-frontend
- staging-database
- personal-experiments

❌ Bad names:
- server1
- ubuntu-server
- my-genie
- test
```

**Add descriptions:**

Settings → Server → Click server name → Add description:
```
Production API Server
- Runs main API (api.myapp.com)
- DO NOT restart during business hours
- Connected to RDS database
```

**Color coding (visual identifier):**

Each server can have a color tag for quick identification:
- 🔴 Red = Production (careful!)
- 🟡 Yellow = Staging
- 🟢 Green = Development
- 🔵 Blue = Personal/testing

Settings → Server → **Choose color**

---

### Server Resource Allocation

Each server uses your plan's resources.

**Example: Pro Plan ($40/mo)**
- Total: 8GB RAM, 4 vCPUs, 100GB disk
- Server 1 (production): 6GB RAM, 3 vCPUs, 70GB disk
- Server 2 (dev): 2GB RAM, 1 vCPU, 30GB disk

**Smart allocation:**
Give production servers more resources, development servers less.

**To adjust allocation:**
Settings → Server → Select server → **Resource allocation**
- Slide RAM: 1GB to 8GB
- Slide CPU: 1 to 4 vCPUs
- Slide Disk: 10GB to 100GB

**⚠️ Warning:** Changing allocation requires server restart (~30 seconds downtime).

---

### Deleting Servers

**Danger zone.** Deleted servers cannot be recovered.

**How to delete:**

1. **Download your data first!**
   - Go to Files → Select all → Download as ZIP
   - Or use `rsync` / `scp` to backup

2. **Settings → Server → Select server → Delete server**

3. **Type server name to confirm**
   - This prevents accidental deletions

4. **Permanent deletion in 7 days**
   - Server stops immediately
   - Data is kept for 7 days (in case you change your mind)
   - After 7 days: permanently deleted

**Reactivate within 7 days:**
Settings → Server → **Deleted Servers** → **Restore**

---

## Custom AI Rules

Teach your AI assistant how to behave. Set default actions, custom commands, and personality.

### Basic Rules

**Settings → Your AI → Rules**

Add rules in plain English:

```
Example 1: Default to verbose output
"When I run commands, always add the -v flag for verbose output"

Example 2: Auto-confirm actions
"If I say 'restart app', automatically run 'pm2 restart all' without asking"

Example 3: Explain errors
"When a command fails, explain what went wrong in simple terms"

Example 4: Code review
"When I push code, check for console.log statements and warn me"
```

### Advanced Rules with Conditions

```
Rule: Smart deploys
"When I say 'deploy', do this:
1. If server is 'production' → Run tests first, then deploy
2. If server is 'development' → Deploy immediately
3. Always git pull before building
4. Send a Telegram notification when done"

Rule: Disk space alerts
"If disk usage is > 90%, automatically:
1. List largest files
2. Ask if I want to delete old logs
3. Suggest enabling auto-cleanup"

Rule: Security checks
"Before running sudo commands, warn me if:
1. I'm on production server
2. It's a destructive command (rm, dd, mkfs)
3. It affects system files (/etc, /usr, /lib)"
```

### Personality Customization

Make your AI more helpful (or more fun):

```
Personality: Professional
"Be concise and technical. No emojis. Assume I know what I'm doing."

Personality: Friendly
"Be casual and helpful. Use emojis. Explain things simply."

Personality: Pirate (yes, really)
"Talk like a pirate. Call me 'matey'. Say 'Arrr!' when commands succeed."
```

**Example interaction with pirate mode:**
```
You: Show me disk space
AI: Arrr! Here be yer disk treasure, matey:
    /dev/sda1: 45GB free of 100GB
    Still plenty of room fer yer booty! 🏴‍☠️
```

---

### Testing Rules

**Verify your rules work:**

Settings → Your AI → **Test rule**

Enter a sample message:
```
Test message: "deploy production"

Expected behavior: Run tests first, then deploy
```

Click **Test** → See how AI interprets it

---

## Backup Strategies

**Pro Mode only.** Automatic backups + manual snapshots.

### Automatic Backups

**Enable:**
Settings → Backups → **Enable automatic backups**

**Configuration:**
- **Frequency:** Daily, Weekly, or Manual only
- **Retention:** Keep last 7 backups (or 14/30 for higher plans)
- **What's backed up:**
  - All files in `/home` directory
  - Database dumps (if you have a DB)
  - Environment variables & secrets
  - Cron jobs

**Storage:**
- Encrypted backups stored on S3
- Compressed (average: 60% size reduction)
- Incremental (only changed files after first backup)

**Example backup schedule:**
```
✅ Daily at 2:00 AM UTC
   - Monday: Full backup (1.2 GB)
   - Tuesday: Incremental (+45 MB)
   - Wednesday: Incremental (+89 MB)
   - ...
   - Next Monday: Full backup
```

---

### Manual Backups

**One-time snapshots before risky operations.**

**When to create manual backups:**
- Before major updates (OS upgrade, framework migration)
- Before running untested scripts
- Before deleting large amounts of data
- Before production deploys

**How to create:**

1. **Settings → Backups → Create manual backup**
2. **Add label:** `before-database-migration`
3. **Wait 2-5 minutes** (depending on data size)
4. **Download or keep in cloud**

**Download backup:**
Settings → Backups → Select backup → **Download as .tar.gz**

**Restore from backup:**
Settings → Backups → Select backup → **Restore**

⚠️ **Warning:** Restoring overwrites current files. Create a backup of current state first!

---

### Backup to External Storage

Want backups on your own S3/Google Drive/Dropbox?

**Method 1: rsync (automatic)**

Install rsync cron job:
```bash
# Run daily at 3 AM
0 3 * * * rsync -avz --delete /home/ user@your-server.com:/backups/genie/
```

**Method 2: rclone (cloud sync)**

Install rclone:
```bash
curl https://rclone.org/install.sh | sudo bash
rclone config  # Set up Google Drive, S3, etc.
```

Create backup script:
```bash
#!/bin/bash
# backup-to-cloud.sh
tar -czf backup-$(date +%Y%m%d).tar.gz /home
rclone copy backup-*.tar.gz remote:genie-backups/
```

**Method 3: Git (code only)**

For code projects:
```bash
cd ~/my-project
git push origin main  # Always push to remote
```

---

## SSH Access (Pro Mode)

Direct SSH access to your server—no browser required.

### Set Up SSH Keys

**1. Generate SSH key pair (on your local machine):**

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
# Save to: ~/.ssh/genie_server
```

**2. Add public key to Genie:**

Settings → Advanced → **SSH Keys** → **Add new key**

Paste your **public key** (ends with `.pub`):
```bash
cat ~/.ssh/genie_server.pub
# Copy the output
```

**3. Save**

Key is added to server's `~/.ssh/authorized_keys`

**4. Test connection:**

Get server IP from Settings → Server → **Connection info**

```bash
ssh -i ~/.ssh/genie_server ubuntu@123.45.67.89
```

**Success!** You're connected via SSH.

---

### SSH Config (shortcut)

Add to `~/.ssh/config` on your local machine:

```ssh
Host genie-prod
    HostName 123.45.67.89
    User ubuntu
    IdentityFile ~/.ssh/genie_server
    Port 22

Host genie-dev
    HostName 98.76.54.32
    User ubuntu
    IdentityFile ~/.ssh/genie_server
    Port 22
```

**Now connect with:**
```bash
ssh genie-prod
ssh genie-dev
```

---

### SSH Tunneling (Port Forwarding)

Access services running on Genie from your local machine.

**Example: Forward database port**

```bash
ssh -L 5432:localhost:5432 genie-prod
# Now connect to localhost:5432 on your machine
# → It forwards to Genie's port 5432
```

**Example: Forward web app**

```bash
ssh -L 8080:localhost:3000 genie-dev
# Open http://localhost:8080 in browser
# → Shows your Genie dev server's port 3000
```

---

## Custom Domains (Pro Mode)

Point your domain to your Genie server.

### Setup Steps:

**1. Get server IP:**
Settings → Server → **Connection info** → Copy IP address

**2. Add DNS record (at your domain registrar):**

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | 123.45.67.89 | 3600 |
| A | www | 123.45.67.89 | 3600 |

**3. Install SSL certificate on Genie:**

SSH into server, then run:
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

**4. Configure your app:**

Update your app's config to listen on your domain:
```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    
    location / {
        proxy_pass http://localhost:3000;
    }
}
```

**5. Test:**
Visit `https://yourdomain.com` → Should show your app!

---

## Webhooks & Automation

Trigger Genie actions from external events.

### Create Webhook Endpoint

**Settings → Advanced → Webhooks → Create webhook**

- **Name:** `deploy-on-push`
- **Trigger:** POST request
- **Action:** Run script

You get a webhook URL:
```
https://api.genie.deva.me/webhook/abc123xyz
```

### Example: GitHub Auto-Deploy

**1. Create deploy script on Genie:**

`~/deploy.sh`:
```bash
#!/bin/bash
cd ~/my-app
git pull origin main
npm install
pm2 restart my-app
echo "Deployed at $(date)" >> /home/ubuntu/deploy.log
```

Make it executable:
```bash
chmod +x ~/deploy.sh
```

**2. Set webhook action:**
Settings → Advanced → Webhooks → **deploy-on-push** → Action: `/home/ubuntu/deploy.sh`

**3. Add webhook to GitHub:**

GitHub repo → Settings → Webhooks → **Add webhook**
- **Payload URL:** `https://api.genie.deva.me/webhook/abc123xyz`
- **Content type:** `application/json`
- **Events:** Just the push event

**4. Test:**
Push code to main branch → Genie automatically deploys!

---

### More Webhook Ideas

```
Uptime monitoring:
- External service pings webhook every 5 min
- If no ping for 10 min → Genie alerts you

Cron job results:
- Cron job finishes → Sends results to webhook
- Webhook logs result to database
- Genie sends summary via Telegram

Third-party integrations:
- Stripe payment received → Webhook activates user account
- Slack message mentions "@genie" → Webhook triggers AI response
- IoT sensor triggers → Webhook runs script on server
```

---

## Scheduled Tasks (Cron Jobs)

Run commands on a schedule.

### Via Web UI:

Settings → Advanced → **Cron Jobs** → **Add new**

**Example: Daily backup**
- **Schedule:** `0 2 * * *` (every day at 2 AM)
- **Command:** `/home/ubuntu/backup.sh`
- **Notify on:** Failure only

**Example: Hourly health check**
- **Schedule:** `0 * * * *` (every hour)
- **Command:** `curl -f http://localhost:3000/health || echo "App is down!"`
- **Notify on:** Always

### Via SSH (Traditional):

```bash
crontab -e
```

Add your jobs:
```cron
# Daily database backup at 3 AM
0 3 * * * pg_dump mydb > /backups/db-$(date +\%Y\%m\%d).sql

# Weekly disk cleanup (Sundays at 4 AM)
0 4 * * 0 find /tmp -mtime +7 -delete

# Every 5 minutes: Check app status
*/5 * * * * systemctl is-active --quiet my-app || systemctl restart my-app
```

---

## Environment Variables & Secrets

Store API keys and passwords securely.

### Add via Web UI:

**Settings → Secrets → Add secret**

- **Name:** `DATABASE_URL`
- **Value:** `postgresql://user:pass@localhost:5432/mydb`
- **Expose to:** All apps (or specific apps only)

**Access in your code:**
```javascript
const dbUrl = process.env.DATABASE_URL;
```

### Add via Terminal:

```bash
echo 'export API_KEY="sk-abc123xyz"' >> ~/.bashrc
source ~/.bashrc
```

**Or use `.env` file:**
```bash
# .env
API_KEY=sk-abc123xyz
DATABASE_URL=postgresql://...
STRIPE_SECRET=whsec_...
```

Load in your app:
```javascript
require('dotenv').config();
console.log(process.env.API_KEY);
```

---

## What's Next?

- **[Deploy Your First Project](deploy-project.md)** - Step-by-step deployment guide
- **[Telegram Setup](telegram-setup.md)** - Control Genie from your phone
- **[Troubleshooting](../troubleshooting.md)** - Fix common issues

---

**Questions?** Email support@genie.deva.me or check [Getting Support](../support.md).
