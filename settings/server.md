# Server Settings

Configure your server's name, region, resources, and manage multiple servers (Pro feature).

---

## Server Name & Description

**Give your server a memorable name.**

### Change Server Name:

1. **Settings → Server → Server name**
2. Enter new name: `Production API` (or any name you want)
3. **Save**

**Good naming practices:**
```
✅ Good:
- production-api
- dev-frontend  
- staging-db
- personal-projects

❌ Bad:
- server1
- my-genie
- ubuntu
```

**Add description:**

Click **+ Add description** below server name:
```
Production API Server
- Runs api.myapp.com
- Connected to PostgreSQL on port 5432
- DO NOT restart during business hours (9-5 PM)
```

This helps you (and your team) remember what each server does.

---

## Server Region

**Choose where your server physically runs.**

### Available Regions:

- **US East** (Virginia) - Low latency for East Coast / Europe
- **US West** (Oregon) - Low latency for West Coast / Asia
- **EU West** (Ireland) - Low latency for Europe / Africa
- **Asia Pacific** (Singapore) - Low latency for Asia / Australia

**Change region:**
1. **Settings → Server → Region**
2. Select new region
3. **⚠️ Warning:** This requires server rebuild (15-30 min downtime)
4. Confirm

**Data migration:**
- Your files are backed up automatically
- Server is rebuilt in new region
- Files are restored from backup
- Same server name and settings

**When to change region:**
- You moved to a different continent
- Your users are in a different region (reduce latency)
- Better pricing/features in new region

---

## Restart / Reboot Server

**Fixes most server issues.**

### Restart (Soft Reboot):

**Settings → Server → Restart server**

- Stops all running processes
- Reboots operating system
- Services auto-start (if configured)
- **Downtime:** ~30 seconds

**When to restart:**
- Server feels slow or unresponsive
- After installing system updates
- Memory leaks (RAM usage stuck at 100%)
- Network issues

**⚠️ Warning:** This stops all running apps! Save your work first.

---

### Rebuild (Hard Reset):

**Settings → Server → Rebuild server**

- Wipes entire server (fresh Ubuntu install)
- All files deleted
- All installed packages removed
- Reset to default state

**Downtime:** 15-30 minutes

**⚠️ DANGER:** This is permanent! Download backups first.

**When to rebuild:**
- Server is severely broken (won't boot)
- Want to start fresh
- Switching OS versions
- Testing deployment automation

**Before rebuild:**
1. **Download backup** (Settings → Backups → Download)
2. Double-check you have all important files
3. Click **Rebuild** → Type server name to confirm
4. Wait for rebuild to complete

---

## View Server Specs

**Check your server's resources.**

### Current Resources:

**Settings → Server → Specs**

| Resource | Value |
|----------|-------|
| **RAM** | 2 GB |
| **CPU** | 2 vCPUs |
| **Disk** | 50 GB SSD |
| **Network** | 100 Mbps |
| **OS** | Ubuntu 22.04 LTS |

**Real-time usage:**

Click **View usage** to see live stats:
- CPU: 23% (0.46 / 2 vCPUs)
- RAM: 1.2 GB / 2 GB (60%)
- Disk: 12 GB / 50 GB (24%)
- Network: 0.5 Mbps down, 0.1 Mbps up

**Historical usage:**

View graphs for last 24 hours / 7 days / 30 days:
- CPU usage over time
- Memory usage trends
- Disk space growth
- Network bandwidth

---

## Resource Allocation (Pro Mode)

**Customize how much RAM/CPU/Disk your server gets.**

**Pro Mode only.** Requires Pro or Enterprise plan.

### Adjust Allocation:

**Settings → Server → Resource allocation**

**Sliders:**
- **RAM:** 1 GB ↔ 8 GB (based on your plan)
- **CPU:** 1 vCPU ↔ 4 vCPUs
- **Disk:** 20 GB ↔ 200 GB

**Example (Pro Plan with 2 servers):**

Server 1 (Production):
- 6 GB RAM
- 3 vCPUs  
- 150 GB disk

Server 2 (Development):
- 2 GB RAM
- 1 vCPU
- 50 GB disk

**Total:** 8 GB RAM, 4 vCPUs, 200 GB (your plan's limit)

**⚠️ Warning:** Changing allocation requires server restart (~30 sec downtime).

---

## Multiple Servers (Pro Mode)

**Pro Mode only.** Run multiple isolated servers.

### Add New Server:

**Settings → Server → + Add server**

1. **Name:** `Development Server`
2. **Region:** US West
3. **Allocation:** 2 GB RAM, 1 vCPU, 30 GB disk
4. **Create**

**Provisioning takes 60-90 seconds:**
- Allocating resources
- Installing OS (Ubuntu 22.04)
- Configuring network
- Setting up user account

### Switch Between Servers:

**Use Server Selector** (top of any page):

Dropdown menu shows all servers:
- 🟢 Production API (running)
- 🟡 Development Server (running)
- 🔴 Testing Environment (stopped)

Click any server to switch. Terminal, files, and chat all switch to that server.

### Manage Servers:

**Settings → Server → All servers**

List of all servers:
- Name, Status, Region, Resources, Actions

**Actions:**
- Start / Stop
- Restart
- View details
- Delete

**Limits by plan:**
- Go: 1 server
- Plus: 1 server
- Pro: 3 servers
- Enterprise: Unlimited

---

### Delete Server:

**⚠️ DANGER ZONE**

**Settings → Server → Select server → Delete server**

1. **Download backup first!** (no undo)
2. Type server name to confirm
3. Click **Delete permanently**

**What happens:**
- Server stops immediately
- Data kept for 7 days (in case you change your mind)
- After 7 days: permanently deleted
- Credits released back to account

**Restore within 7 days:**
Settings → Server → **Deleted servers** → Click **Restore**

---

## Auto-Shutdown (Save Credits)

**Automatically stop server when idle.**

### Enable Auto-Shutdown:

**Settings → Server → Auto-shutdown**

- **Idle timeout:** 2 hours (server stops if no activity)
- **Schedule:** Stop daily at 2 AM UTC (restart at 8 AM UTC)
- **Manual:** Only stop when you click "Stop"

**What counts as "activity":**
- Terminal commands
- File uploads/downloads
- AI chat messages
- Running processes (CPU > 5%)

**Why use auto-shutdown:**
- Save credits (stopped servers don't consume credits)
- Personal projects (only need server 8 hours/day)
- Development environments (stop overnight)

**⚠️ Don't use for:**
- Production servers (customers need 24/7 access)
- Services with cron jobs
- Servers running background tasks

**Manually stop/start:**
Settings → Server → **Stop server** / **Start server**

---

## Server Connection Info

**Details for SSH access (Pro) and API connections.**

### Connection Details:

**Settings → Server → Connection info**

```
Hostname: genie-prod-a1b2c3.deva.me
IP Address: 203.0.113.45
SSH Port: 22
User: ubuntu
Region: us-east-1
Server ID: srv_a1b2c3d4e5
```

**Copy to clipboard:**
Click the 📋 icon next to any value.

---

### SSH Access (Pro Mode Only):

**Connect via terminal:**
```bash
ssh ubuntu@203.0.113.45
```

**Or use hostname:**
```bash
ssh ubuntu@genie-prod-a1b2c3.deva.me
```

**Set up SSH keys:**
See [SSH Keys](advanced.md#ssh-access) in Advanced Settings.

---

### API Access:

**For programmatic control (Enterprise only):**

**Base URL:** `https://api.genie.deva.me/v1`

**Endpoints:**
- `GET /servers` - List servers
- `POST /servers/{id}/restart` - Restart server
- `GET /servers/{id}/stats` - Get resource usage
- `POST /servers/{id}/execute` - Run command

**Authentication:**
Use API token from Settings → Advanced → API Tokens

**Example:**
```bash
curl -H "Authorization: Bearer sk_live_abc123" \
  https://api.genie.deva.me/v1/servers/srv_a1b2c3d4e5/stats
```

---

## Notifications & Alerts

**Get notified when server events happen.**

### Enable Notifications:

**Settings → Server → Notifications**

**Alert types:**
- ✅ Server stopped unexpectedly
- ✅ High CPU usage (> 90% for 5 min)
- ✅ Low disk space (< 10% free)
- ✅ RAM exhausted (out of memory)
- ✅ Server restarted
- ❌ Normal shutdowns (manual stop)

**Delivery channels:**
- Email (always enabled)
- Telegram (if connected)
- Discord (if connected)
- Webhook (custom URL)

**Example alert:**
```
🚨 Alert: High CPU Usage

Server: Production API
CPU: 95% (sustained for 6 minutes)
Top process: node (2.8 GB RAM)

Suggested actions:
• Restart the app
• Check for infinite loops
• Scale to larger server
```

---

## What's Next?

- **[Advanced Settings](advanced.md)** - SSH keys, webhooks, API tokens
- **[Backups](backups.md)** - Automatic and manual backups
- **[Multiple Servers Guide](../guides/advanced-usage.md#managing-multiple-servers)** - Detailed multi-server setup

---

**Questions?** Check [Troubleshooting](../troubleshooting.md) or [Get Support](../support.md).
