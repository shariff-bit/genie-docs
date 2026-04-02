# Connect Telegram Bot

Control your Genie server from your phone using Telegram. Deploy code, check logs, and run commands—all from your favorite messaging app.

---

## Why Connect Telegram?

**Work from anywhere:**
- 📱 Run terminal commands from your phone
- 📊 Check server status on the go
- 🚨 Get alerts when something breaks
- 📁 Upload/download files via chat
- 🤖 Chat with your AI assistant without opening a browser

**Example use cases:**
- "Show me the last 50 lines of error.log"
- "Restart the nginx service"
- "What's my server's disk usage?"
- "Deploy the latest commit from main branch"

---

## Setup Option 1: @genie_deva_bot (Recommended)

**Fastest way.** Uses the official Genie bot. No token needed.

### Step-by-Step:

**1. Go to Settings → Channels**

Open Genie web app → **Settings** → **Channels** tab

**2. Click "Connect Telegram"**

Choose **Option 1: Use @genie_deva_bot**

**3. Scan the QR code**

- Open **Telegram** on your phone
- Go to **Settings** → **Devices** → **Scan QR Code**
- Point camera at the QR code on Genie's screen
- Confirm the login

**4. Authorize the bot**

Telegram will ask: "Allow Genie to access your account?"  
Click **Accept**

**5. Start chatting**

A new chat with `@genie_deva_bot` will appear in Telegram.  
Type: `/start`

**Done!** 🎉 You're connected.

---

## Setup Option 2: Telegram Login Widget

**No QR code needed.** Log in via browser button.

### Step-by-Step:

**1. Go to Settings → Channels**

Open Genie web app → **Settings** → **Channels** tab

**2. Click "Connect Telegram"**

Choose **Option 2: Telegram Login Widget**

**3. Click "Log in with Telegram"**

A Telegram authorization popup opens in your browser

**4. Confirm your phone number**

If you're already logged into Telegram Web, you'll see:
- "Log in as [Your Name]?"
- Click **Accept**

If not logged in:
- Enter your phone number
- Enter the code sent to your Telegram app
- Click **Accept**

**5. Start chatting**

Go to Telegram → Search for `@genie_deva_bot` → Type `/start`

**Done!** You're connected.

---

## Setup Option 3: Custom Bot (Advanced)

**Bring your own bot.** Full control over bot name and behavior.

### Why use a custom bot?

- Custom bot name (e.g., `@my_personal_genie_bot`)
- Privacy (bot token stays with you)
- Use the same bot for multiple services

### Step-by-Step:

**1. Create a bot with BotFather**

Open Telegram → Search for `@BotFather` → Start a chat

Send: `/newbot`

**BotFather asks:**
- "Alright, a new bot. How are we going to call it?"
- Reply: `My Personal Genie` (or any name)

- "Good. Now let's choose a username for your bot."
- Reply: `my_personal_genie_bot` (must end in `_bot`)

**BotFather replies with:**
```
Done! Congratulations on your new bot.
...
Use this token to access the HTTP API:
1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
```

**Copy that token!** You'll need it in the next step.

**2. Configure bot settings (Optional but recommended)**

Still in BotFather chat, send:
- `/setdescription` → Choose your bot → Enter: "My personal Genie assistant"
- `/setabouttext` → Choose your bot → Enter: "Genie cloud server assistant"
- `/setuserpic` → Choose your bot → Upload a profile picture

**3. Add bot token to Genie**

Go to Genie → **Settings** → **Channels** → **Option 3: Custom Bot**

Paste your token: `1234567890:ABCdefGHIjklMNOpqrsTUVwxyz`

Click **Connect**

**4. Start your bot**

Go to Telegram → Search for your bot (`@my_personal_genie_bot`)  
Click **Start** → Type: `/start`

**Done!** Your custom bot is connected.

---

## First Commands to Try

Once connected, try these:

### Basic Commands:

```
/start
→ Activates the bot, shows welcome message

/help
→ Lists available commands

/status
→ Shows server status (CPU, RAM, disk usage)

/whoami
→ Shows your current user and server info
```

### Terminal Commands:

```
/run ls -la
→ Lists files in home directory

/run uptime
→ Shows how long server has been running

/run df -h
→ Shows disk space usage

/run ps aux
→ Shows running processes
```

### AI Chat:

```
What's using all my CPU?
→ AI analyzes and explains

Show me the last 100 lines of /var/log/syslog
→ AI fetches and sends the log

Restart nginx
→ AI runs: sudo systemctl restart nginx
```

---

## Testing the Connection

### Send a test message:

**In Telegram, type:**
```
Hello Genie, can you hear me?
```

**Genie should reply:**
```
Hey! Yes, I'm here. 
Your server is connected: My Genie Server
How can I help?
```

### Run a test command:

**In Telegram, type:**
```
/run echo "Testing from Telegram!"
```

**Genie should reply:**
```
$ echo "Testing from Telegram!"
Testing from Telegram!
```

**✅ If you see these responses, you're connected!**

---

## Troubleshooting

### "Bot is not responding"

**Check connection status:**
1. Go to Genie → **Settings** → **Channels**
2. Look for **Telegram** section
3. Should say: "✅ Connected"

If not connected:
- Reconnect using one of the methods above
- Make sure you clicked **Start** in the Telegram chat

### "Unauthorized" error

Your session expired. Reconnect:
1. Settings → Channels → **Disconnect Telegram**
2. Follow setup steps again

### "Bot says 'I don't have access to that'"

Permission issue. Make sure:
- You're the account owner
- Bot is connected to the right Genie account
- Try: `/whoami` to verify

### Commands not working

**Slash commands like `/run` not recognized?**

Make sure you're chatting with the bot in a **direct message**, not in a group chat. Genie bots only work in DMs.

### "Rate limit exceeded"

You're sending too many requests. Wait 60 seconds and try again.

**Rate limits:**
- Go plan: 10 requests/minute
- Plus plan: 30 requests/minute
- Pro plan: 100 requests/minute

---

## Security & Privacy

### What can the bot access?

**The bot CAN:**
- Read messages you send to it
- Execute commands on your server (with your permission)
- Access files on your server (via commands you run)
- Send you server status and alerts

**The bot CANNOT:**
- Read your other Telegram chats
- Access your Telegram contacts
- Send messages to others without your permission
- Execute commands you didn't authorize

### Revoking access

**To disconnect:**
1. Genie → **Settings** → **Channels** → **Disconnect Telegram**
2. Telegram → Search for bot → **Block** or **Delete** chat

**To revoke app authorization:**
1. Telegram → **Settings** → **Privacy & Security** → **Active Sessions**
2. Find "Genie" → **Terminate**

---

## Advanced: Custom Commands

You can create shortcuts for frequently used commands.

### Example: Add a `/deploy` command

**In Genie web app:**
1. Settings → **Your AI** → **Rules**
2. Add this rule:
```
When I say "/deploy", run these commands:
1. cd ~/my-app
2. git pull origin main
3. npm install
4. pm2 restart my-app
```

**Now in Telegram:**
```
/deploy
→ Genie automatically runs all 4 commands
```

### More custom command ideas:

```
/backup
→ Creates a backup of important files

/logs
→ Shows last 100 lines of app logs

/restart
→ Restarts your app server
```

---

## Notifications & Alerts

Want Genie to notify you when things happen?

### Enable alerts:

**In Genie web app:**
1. Settings → **Channels** → **Telegram Notifications**
2. Enable:
   - 🚨 Server errors
   - 💾 Low disk space (< 10% free)
   - 🔋 High CPU usage (> 90% for 5 min)
   - 📊 Daily usage summary

**You'll get messages like:**
```
🚨 Alert: CPU usage is 95%
Process 'node' is using 2.3 GB RAM

Would you like me to:
• Show top processes
• Restart the app
• Ignore for 1 hour
```

---

## Using Multiple Servers

Have multiple Genie servers? Control them all from Telegram.

### Switch servers:

```
/servers
→ Lists all your servers:
1. Production Server
2. Development Server
3. Testing Server

/use 2
→ Switches to Development Server

/run hostname
→ Runs command on Development Server
```

### Run commands on specific servers:

```
/run --server production git pull
→ Runs git pull on production only

/status --all
→ Shows status of all servers
```

---

## What's Next?

- **[Telegram Integration](../integrations/telegram.md)** - Full Telegram integration guide
- **[Discord Integration](../integrations/discord.md)** - Connect Discord too
- **[Advanced Usage](advanced-usage.md)** - Custom rules and automation

---

**Having trouble?** Check [Troubleshooting](../troubleshooting.md) or email support@genie.deva.me.
