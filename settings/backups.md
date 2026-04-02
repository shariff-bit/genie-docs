# Backups

Protect your work. Set up automatic backups so you never lose data.

---

## Why Backups Matter

**Worst case scenarios:**
- Accidentally deleted important files
- Server corruption
- Bad deployment wiped your code
- Ransomware attack
- Hard drive failure

**With backups:** Restore to any previous state. Problem solved in 5 minutes.

**Without backups:** Start over. Lose hours/days/weeks of work.

---

## How Genie Backups Work

**What gets backed up:**
- ✅ All files in your workspace (`~/workspace`)
- ✅ Installed packages (list of packages, not binaries)
- ✅ Environment variables (from Genie Secrets)
- ✅ Cron jobs and scheduled tasks
- ✅ Server configuration

**What doesn't get backed up:**
- ❌ Running processes (they restart on restore)
- ❌ Temporary files (`/tmp`)
- ❌ System binaries (Ubuntu packages reinstall automatically)

**Backup frequency:**
- Daily (default)
- Every 12 hours
- Every 6 hours
- Manual only

---

## Enable Automatic Backups

### Step 1: Go to Settings

**Settings → Backups**

### Step 2: Toggle "Enable Automatic Backups"

Click the switch. It turns green.

### Step 3: Choose Frequency

**Options:**
- Daily (recommended for most users)
- Every 12 hours (for active development)
- Every 6 hours (for critical production)
- Manual only (you create backups yourself)

### Step 4: Set Retention

**How many backups to keep:**
- 7 backups (default) - keeps 1 week of history
- 14 backups - keeps 2 weeks
- 30 backups - keeps 1 month

**Older backups are automatically deleted** to save space.

### Step 5: Save

Click **Save Changes**. Your first backup starts in the next cycle.

---

## Manual Backup

**When to use:**
- Before major deployments
- Before risky changes
- Before upgrading frameworks
- Right before trying something experimental

### How to Create a Manual Backup

**Option 1: Via Dashboard**

1. Settings → Backups
2. Click **Create Backup Now**
3. Wait 30-60 seconds (depends on data size)
4. Done! Backup shows in list

**Option 2: Via Terminal**

```bash
# Trigger backup via CLI
genie backup create

# With a description
genie backup create "Before production deploy"
```

---

## Download Backups

**Why download?**
- Extra safety (local copy)
- Move to different hosting
- Archive old projects
- Compliance requirements

### How to Download

**Step 1:** Settings → Backups

**Step 2:** Find the backup you want

**Step 3:** Click **Download**

**Step 4:** Save the `.tar.gz` file

**File size:** Typically 50MB-500MB (depends on your data)

**What you get:**
- Compressed archive (`.tar.gz`)
- Contains all workspace files
- Includes `manifest.json` (list of installed packages)

---

## Restore from Backup

### When to Restore

**Common scenarios:**
- Deleted important files
- Bad code pushed to production
- Corrupted database
- Server got hacked
- Want to rollback to last working state

### How to Restore

**Step 1:** Settings → Backups

**Step 2:** Find the backup (sorted by date)

**Step 3:** Click **Restore**

**Step 4:** Confirm (⚠️ THIS OVERWRITES CURRENT DATA)

**Step 5:** Wait 1-3 minutes

**What happens:**
1. Server shuts down gracefully
2. Current workspace is archived (just in case)
3. Backup is extracted to `~/workspace`
4. Packages are reinstalled
5. Server restarts
6. You're back to that point in time

**Time:** 1-5 minutes depending on backup size

---

## Restore from Downloaded Backup

**Scenario:** You downloaded a backup and want to restore it on a new/different server.

### Step 1: Upload the Backup

**Settings → Backups → Upload Backup**

Select your `.tar.gz` file.

### Step 2: Restore

Once uploaded, it appears in your backup list. Click **Restore** like normal.

---

## Backup Storage

**Where are backups stored?**
- Genie's secure cloud storage (AWS S3)
- Encrypted at rest (AES-256)
- Separate from your server (if server dies, backups are safe)

**Included in plan?**
- **Go:** 7 backups included
- **Plus:** 14 backups included
- **Pro:** 30 backups included
- **Enterprise:** Custom (unlimited available)

**Additional storage:** $0.10/GB/month if you exceed included backups

---

## Backup Best Practices

### ✅ Enable Automatic Backups

**Do this on Day 1.** Before you write any code. Before you configure anything.

### ✅ Download Critical Backups Locally

**Before major changes:**
1. Create manual backup
2. Download it
3. Keep local copy
4. Then make your changes

If something breaks, you have both cloud and local copy.

### ✅ Test Restores Occasionally

**Once a month:**
1. Spin up a test server
2. Restore a backup to it
3. Verify files are intact
4. Delete test server

This ensures your backups actually work.

### ✅ Use Git for Code

**Backups are great, but Git is better for code:**
- Version control every commit
- Easy to rollback specific changes
- Collaborate with team

**Use both:**
- Git for code changes
- Backups for full system state (including configs, data, etc.)

---

## What About Databases?

### Small Databases (< 1GB)

**If your database lives on the same server:**
- ✅ Included in backups automatically
- PostgreSQL data directory backed up
- MySQL data directory backed up

### Large Databases (> 1GB)

**Use database-specific backup tools:**

**PostgreSQL:**
```bash
pg_dump mydb > backup.sql
# Upload to S3 or external storage
```

**MySQL:**
```bash
mysqldump mydb > backup.sql
```

**MongoDB:**
```bash
mongodump --out /backup/mongo
```

**Then upload to external storage** (not just Genie backups).

### External Databases (Recommended)

**For production, use managed databases:**
- Supabase (PostgreSQL)
- PlanetScale (MySQL)
- MongoDB Atlas

They handle backups automatically.

---

## Backup Notifications

**Get notified when:**
- ✅ Backup completes successfully
- ❌ Backup fails
- ⚠️ Backup storage limit reached

**Settings → Backups → Notifications:**
- Email notifications
- Telegram alerts
- Discord webhooks

---

## Troubleshooting

### Problem: Backup failed

**Check:**
1. Do you have enough disk space? (`df -h`)
2. Is your server running? (can't backup offline server)
3. Are there permission errors? (check logs)

**Fix:**
- Free up disk space
- Restart server
- Contact support if persistent

### Problem: Restore taking too long

**Normal:**
- Small backups (< 100MB): 1-2 minutes
- Medium backups (100MB-1GB): 3-5 minutes
- Large backups (> 1GB): 5-15 minutes

**If it's stuck > 20 minutes:**
- Refresh the page
- Check Settings → Backups for status
- Contact support

### Problem: Restored but files are missing

**Possible causes:**
1. Files were in `/tmp` (not backed up)
2. Files were outside `~/workspace`
3. Backup was corrupted

**Fix:**
- Check backup manifest (download and inspect)
- Try an earlier backup
- Contact support with backup ID

---

## Backup vs Git vs Snapshots

| Method | Use Case | Speed | Cost |
|--------|----------|-------|------|
| **Genie Backup** | Full system state | Medium | Included in plan |
| **Git** | Code version control | Fast | Free |
| **Server Snapshot** (Pro) | Instant server clone | Instant | $0.05/GB/month |

**Use all three for maximum safety:**
- Git for code
- Genie backups for system state
- Snapshots for instant recovery (Pro plan)

---

## Compliance & Data Retention

**For regulated industries:**
- HIPAA: Keep backups encrypted, retain 7 years
- PCI DSS: Encrypted backups required
- GDPR: Automatic data deletion after retention period

**Genie supports:**
- ✅ Encrypted backups (AES-256)
- ✅ Configurable retention (7-90 days or custom)
- ✅ Automatic deletion after retention period
- ✅ Audit logs (Enterprise)

---

## What's Next?

- [Secrets Management →](secrets.md)
- [Advanced Settings →](advanced.md)
- [Server Settings →](server.md)
- [Security Overview →](../security.md)

---

**Remember:** The best backup is the one you have before you need it. Enable automatic backups today.
