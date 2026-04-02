# Common Issues & Solutions

Having trouble? You're not alone. Here are the most common issues and how to fix them.

**Pro tip:** Press **Ctrl+F** (or Cmd+F on Mac) to search this page for your specific problem.

---

## 🔌 Connection Problems

### Terminal won't connect

**Symptoms:**
- Terminal shows "Connecting..."
- Blank terminal screen
- "Connection lost" error

**Fixes:**

**1. Check your internet:**
```bash
# Try loading google.com
# If that doesn't work, it's your internet
```

**2. Hard refresh your browser:**
- **Chrome/Edge:** Ctrl+Shift+R (Cmd+Shift+R on Mac)
- **Firefox:** Ctrl+F5
- **Safari:** Cmd+Option+R

**3. Check Genie status:**
- Visit [status.genie.deva.me](https://status.genie.deva.me)
- If we're down, we'll show it there

**4. Restart your server:**
- Settings → Server → Restart Server
- Wait 30 seconds, refresh page

**5. Check your firewall:**
- Genie uses WebSocket (WSS) on port 443
- Some corporate firewalls block WebSockets
- Try from your phone's hotspot to test

**Still broken?** → [Contact Support](support.md)

---

### "Session expired" error

**Fix:**
- Click "Log In" again
- You'll be redirected back automatically
- Sessions timeout after 24 hours of inactivity

---

### Disconnects every few minutes

**Causes:**
- Aggressive browser extensions (privacy blockers)
- VPN with connection issues
- Unstable internet

**Fixes:**

**1. Disable browser extensions:**
- Try incognito/private mode
- If it works, one of your extensions is blocking WebSockets

**2. Check VPN:**
- Try disabling VPN temporarily
- If it works, your VPN is the problem
- Switch VPN servers or providers

**3. Switch networks:**
- Try your phone's hotspot
- If stable, your WiFi/ISP has issues

---

##  Terminal Issues

### Terminal is blank/frozen

**Symptoms:**
- You type but nothing happens
- Cursor doesn't move
- Commands don't run

**Fixes:**

**1. Press Enter a few times:**
- Sometimes the prompt is just hidden

**2. Type `reset` and press Enter:**
```bash
reset
```
- This resets the terminal state
- Fixes most freezing issues

**3. Hard refresh:**
- Ctrl+Shift+R (Cmd+Shift+R on Mac)

**4. Restart your server:**
- Settings → Server → Restart Server

---

### Copy/paste not working

**Symptoms:**
- Ctrl+C / Ctrl+V don't work in terminal

**Fix:**
Use **Shift+Insert** instead:
- **Copy:** Select text → Right-click → Copy (or Ctrl+Shift+C)
- **Paste:** Shift+Insert (or Ctrl+Shift+V or Cmd+V)

**Why?** Ctrl+C in terminal means "kill process", not "copy"

---

### Terminal output is garbled

**Symptoms:**
- Text looks like: `�[1;32m` or weird symbols

**Fix:**
```bash
reset
export TERM=xterm-256color
```

**Permanent fix:**
Add to `~/.bashrc` or `~/.zshrc`:
```bash
echo 'export TERM=xterm-256color' >> ~/.bashrc
source ~/.bashrc
```

---

### Command not found (but it's installed)

**Symptoms:**
- You installed something but terminal says "command not found"

**Fix:**

**1. Check if it's installed:**
```bash
which python3  # Shows path if installed
dpkg -l | grep python3  # For apt packages
```

**2. Restart your shell:**
```bash
exec bash  # or: exec zsh
```

**3. Check your PATH:**
```bash
echo $PATH
# Should show /usr/local/bin:/usr/bin:/bin
```

**4. Reinstall:**
```bash
sudo apt update
sudo apt install --reinstall python3
```

---

## 📁 File Upload Issues

### Upload stuck at 0%

**Causes:**
- File too large (max: 500MB per file)
- Slow internet
- Browser issue

**Fixes:**

**1. Check file size:**
```bash
ls -lh yourfile.zip  # Shows size
```

**2. Try splitting large files:**
```bash
# Split into 100MB chunks
split -b 100M largefile.zip chunk_
# Upload chunk_aa, chunk_ab, etc.
# Then reassemble:
cat chunk_* > largefile.zip
```

**3. Use terminal upload instead:**
```bash
# From your local machine:
scp yourfile.zip your-server:~/workspace/
```

---

### "Upload failed" error

**Fix:**

**1. Check disk space:**
```bash
df -h  # Shows available space
```
If disk is full:
```bash
# Find large files
du -sh * | sort -hr | head -20
# Delete what you don't need
```

**2. Check file permissions:**
```bash
ls -la ~/workspace/
# You should own the directory
```

**3. Try smaller file:**
- Upload in chunks
- Or use `wget`/`curl` to download directly to server

---

### Downloaded file is corrupted

**Symptoms:**
- File won't open after download
- "Archive is corrupted" error

**Fix:**

**1. Verify file integrity (before download):**
```bash
md5sum yourfile.zip  # Shows checksum
```

**2. After download, check again:**
- Compare checksums
- If different, re-download

**3. Try different browser:**
- Some browsers mangle binary files

---

## 💬 Chat Integration Problems

### Telegram bot not responding

**Fixes:**

**1. Check bot status:**
- Settings → Channels → Telegram
- Green checkmark = connected
- Red X = disconnected

**2. Reconnect:**
- Settings → Channels → Telegram → Disconnect
- Then: Reconnect
- Scan QR code again

**3. Check bot is in the right chat:**
- Open Telegram
- Search for your bot (`@your_genie_bot`)
- Send `/start` command

**4. Check credits:**
- No credits = no bot responses
- Settings → Credits (buy more if needed)

---

### Discord bot not responding

**Fixes:**

**1. Check bot is online:**
- In Discord, bot should show "Online" status
- If offline: Settings → Channels → Discord → Reconnect

**2. Check permissions:**
- Bot needs "Read Messages" and "Send Messages" permissions
- Server Settings → Roles → Your Genie Bot → Edit Permissions

**3. Mention the bot:**
- Type `@YourGenieBot help`
- Bots sometimes ignore messages that don't mention them

---

### Messages sent but no response

**Causes:**
- Bot is processing (slow AI response)
- Credits depleted
- Service outage

**Fixes:**

**1. Wait 30 seconds:**
- AI responses can be slow

**2. Check credits:**
- Settings → Credits
- Buy more if balance is $0

**3. Check status page:**
- [status.genie.deva.me](https://status.genie.deva.me)

---

## 💳 Billing & Credits Issues

### Payment failed

**Fixes:**

**1. Check card details:**
- Expired card?
- Wrong CVV?
- Insufficient funds?

**2. Try different payment method:**
- Use PayPal instead of card
- Or vice versa

**3. Check billing address:**
- Must match your card's billing address exactly

**4. Contact your bank:**
- Sometimes banks block "online services" charges
- Call and authorize the transaction

---

### Charged twice

**What happened:**
- One charge is a "pending authorization" (holds the money temporarily)
- The other is the actual charge
- The pending charge disappears in 1-5 business days

**If both charges went through:**
- Contact support with transaction IDs
- We'll refund the duplicate immediately

---

### Credits not added after purchase

**Fixes:**

**1. Check transaction history:**
- Settings → Credits → Transaction History
- Look for "Credit Purchase" entry

**2. Wait 5 minutes:**
- Credits usually add instantly, but can take up to 5 minutes

**3. Hard refresh:**
- Ctrl+Shift+R (balance might be cached)

**Still missing?** → Contact support with order ID

---

### Daily allowance not refilling

**Expected behavior:**
- Allowance refills at **midnight UTC**
- Check your timezone: [World Clock](https://time.is/UTC)

**If it's past midnight UTC and still not refilled:**
- Hard refresh (Ctrl+Shift+R)
- Log out and back in
- Contact support if still broken

---

## 🔐 Login & Authentication

### Can't log in

**Symptoms:**
- "Invalid credentials" error
- OAuth redirect fails
- Stuck on loading screen

**Fixes:**

**1. Check which provider you used:**
- Did you sign up with Google, GitHub, or Apple?
- Try all three if unsure

**2. Clear browser cache:**
- Ctrl+Shift+Delete (open Clear Data)
- Select "Cookies" and "Cached images"
- Clear and try again

**3. Try incognito/private mode:**
- Rules out extension conflicts

**4. Check if account is suspended:**
- Check your email for notices from Genie

**5. Reset password:**
- If you set a Genie-specific password and forgot it:
- Login page → "Forgot Password"

---

### 2FA codes not working

**Fixes:**

**1. Check time on your phone:**
- Settings → Date & Time → Set Automatically
- TOTP codes require accurate time

**2. Try backup codes:**
- You saved them when you enabled 2FA, right?
- Settings → Security → Two-Factor Authentication → View Backup Codes

**3. Disable 2FA:**
- If you have another active session (different device), disable 2FA there
- Settings → Security → Two-Factor Authentication → Disable

**Locked out completely?** → Email support with your account email, we'll help

---

## 🖥️ Server Issues

### Server won't start

**Symptoms:**
- "Server starting..." message never goes away
- Restart button doesn't work

**Fixes:**

**1. Wait 2 minutes:**
- Server startup can take 60-120 seconds

**2. Check status page:**
- [status.genie.deva.me](https://status.genie.deva.me)
- Regional outage?

**3. Force stop and restart:**
- Settings → Server → Force Stop
- Wait 30 seconds
- Then: Restart Server

**Still stuck?** → Contact support

---

### Out of disk space

**Symptoms:**
- "No space left on device" error
- Can't save files
- Can't install packages

**Fix:**

**1. Check disk usage:**
```bash
df -h  # Shows disk space
du -sh ~/* | sort -hr | head -20  # Largest directories
```

**2. Clean up:**
```bash
# Remove old logs
sudo rm -rf /var/log/*.gz

# Clean apt cache
sudo apt-get clean

# Remove unused packages
sudo apt-get autoremove

# Empty trash
rm -rf ~/.local/share/Trash/*
```

**3. Upgrade your plan:**
- Settings → Billing → Change Plan
- Get more disk space

---

### Server is slow

**Symptoms:**
- Commands take forever
- High latency
- Freezing

**Fix:**

**1. Check what's using resources:**
```bash
htop  # Press 'q' to quit
```

**2. Kill resource-heavy processes:**
```bash
# Find process using most CPU
ps aux --sort=-%cpu | head -5
# Kill it
kill <PID>
```

**3. Check disk I/O:**
```bash
iotop  # Requires: sudo apt install iotop
```

**4. Upgrade your plan:**
- If you've outgrown your resources
- Settings → Billing → Change Plan

---

## 🔧 Other Issues

### Passkey not working

**Fixes:**

**1. Check browser compatibility:**
- Chrome 109+, Safari 16+, Edge 109+ required
- Update your browser

**2. Check device compatibility:**
- Face ID, Touch ID, Windows Hello, or hardware key required

**3. Try registering again:**
- Settings → Security → Passkeys → Remove
- Then: Add Passkey (try again)

---

### Webhooks not triggering

**Fixes:**

**1. Check webhook URL:**
- Settings → Advanced → Webhooks
- URL must be publicly accessible

**2. Test endpoint:**
```bash
curl -X POST https://your-webhook-url.com/endpoint
```

**3. Check webhook logs:**
- Settings → Advanced → Webhooks → View Logs
- Shows all triggers + responses

---

### API key not working

**Fixes:**

**1. Regenerate key:**
- Settings → Advanced → API Keys → Regenerate

**2. Check permissions:**
- Key might not have the right scope
- Settings → Advanced → API Keys → Edit Permissions

**3. Check headers:**
```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://api.genie.deva.me/v1/...
```

---

## 📞 Still Stuck?

If nothing here fixed your issue:

1. **Check [Getting Support](support.md)** - Full support guide
2. **Email:** support@genie.deva.me
3. **Discord:** [Join our community](https://discord.gg/genie)
4. **Status page:** [status.genie.deva.me](https://status.genie.deva.me)

**Include in your support request:**
- What you were trying to do
- What happened instead
- Error messages (exact text)
- Screenshots if relevant
- Your account email

**Response time:** Usually within 24 hours (faster for Pro/Enterprise)

---

**Remember:** 90% of issues are fixed by:
1. Hard refresh (Ctrl+Shift+R)
2. Restart server
3. Check credits balance
4. Wait a few minutes

Try those first before panicking!
