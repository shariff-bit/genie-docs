# Integrations Overview

Genie doesn't live in isolation. Connect it to the tools you already use.

---

## Available Integrations

### 💬 Telegram
Talk to your Genie from Telegram. Get notifications, run commands, and chat with your AI—all from your phone.

**Status:** ✅ Live  
**Setup time:** 2 minutes  
[Connect Telegram →](telegram.md)

---

### 🎮 Discord
Bring Genie into your Discord server. Chat with your AI in channels, get server status updates, and manage your Genie from Discord.

**Status:** ✅ Live  
**Setup time:** 3 minutes  
[Connect Discord →](discord.md)

---

### 💚 WhatsApp
Use Genie from WhatsApp. Send messages, get alerts, and control your server via WhatsApp chat.

**Status:** 🚧 Coming Soon  
**Expected:** Q2 2026

---

### 📱 Gateway Devices
Connect your phone, tablet, or local machine as a gateway device. Enables mobile commands, local file sync, and device-to-server tunneling.

**Status:** ✅ Beta  
**Setup time:** 5 minutes  
[Learn about Gateway Devices →](gateway-devices.md)

---

## Why Integrate?

### Work from Anywhere
Connect Telegram or Discord and you can control your Genie server from your phone while you're away from your laptop.

### Get Notifications
Set up alerts for:
- Server errors
- Credit limits
- Deployment completions
- Security events

### Team Collaboration
Add Genie to your team's Discord server. Everyone can interact with the same AI assistant.

### Mobile-First Workflows
Use Telegram on your phone to:
- Check server status
- View log files
- Restart services
- Deploy code

---

## Quick Comparison

| Feature | Telegram | Discord | WhatsApp | Gateway Devices |
|---------|----------|---------|----------|-----------------|
| Chat with AI | ✅ | ✅ | 🚧 | ✅ |
| Run commands | ✅ | ✅ | 🚧 | ✅ |
| Get notifications | ✅ | ✅ | 🚧 | ✅ |
| File uploads | ✅ | ✅ | 🚧 | ✅ |
| Team collaboration | ⚠️ (limited) | ✅ | 🚧 | ❌ |
| Mobile app | ✅ | ✅ | ✅ | ✅ |
| Voice messages | ✅ | ✅ | 🚧 | ❌ |
| Setup difficulty | Easy | Medium | - | Advanced |

---

## How Integrations Work

When you connect an integration:

1. **You link accounts** - Genie connects to your Telegram/Discord
2. **Authentication happens** - OAuth or bot tokens
3. **Channels open** - Genie can send/receive messages
4. **You control access** - Choose what Genie can do (read, write, execute)

All integrations respect your security settings. You can disconnect anytime.

---

## Security & Privacy

### What Genie Can See
- Messages you send to Genie (on connected channels)
- Files you upload via integrations
- Commands you run through chat

### What Genie Cannot See
- Your private DMs (unless you message Genie directly)
- Channels Genie isn't added to
- Other people's conversations

### Data Handling
- Messages are processed and stored according to [Privacy Policy](../security/privacy.md)
- Sensitive data (passwords, tokens) is encrypted
- You control data retention in Settings

[Read more about security →](../security/data-security.md)

---

## Common Use Cases

### Use Case 1: DevOps on the Go
**Setup:** Telegram + Genie  
**Workflow:**
- Server alert comes in via Telegram
- You check logs via Telegram chat: "Show me the error logs"
- Genie responds with the last 50 lines
- You fix the issue via Telegram: "Restart the nginx service"

### Use Case 2: Team Development
**Setup:** Discord + Genie  
**Workflow:**
- Add Genie bot to your team's Discord server
- Team members can ask Genie questions in a dedicated channel
- Genie answers dev questions, deploys code, checks server status
- Everyone sees the same context

### Use Case 3: Personal Projects
**Setup:** Telegram + Gateway Device  
**Workflow:**
- Use Telegram for quick checks ("Is my server running?")
- Use Gateway Device to sync files between local machine and Genie server
- Work seamlessly across devices

---

## Choosing the Right Integration

**Pick Telegram if:**
- You want the simplest setup
- You work solo or with a small team
- You're on mobile often
- You want voice message support

**Pick Discord if:**
- You have a team Discord server
- You want rich formatting (code blocks, embeds)
- You need multiple channels for different projects
- You want team collaboration features

**Pick Gateway Devices if:**
- You have a local machine you want connected
- You need file sync between local and cloud
- You want to run commands locally via Genie
- You're comfortable with advanced setup

---

## Troubleshooting

**Problem: Integration disconnects randomly**  
**Fix:** Check Settings → Channels and reconnect. This can happen if:
- You revoked permissions
- Token expired
- Service was down temporarily

**Problem: Genie doesn't respond on Telegram/Discord**  
**Fix:**
1. Check if bot is online (status indicator in Settings → Channels)
2. Make sure you messaged the bot directly or mentioned it in a channel
3. Check credit balance (no credits = no responses)

**Problem: "Not authorized" error**  
**Fix:** Disconnect and reconnect the integration. The auth token may have expired.

---

## Need Help?

- [Telegram setup guide →](telegram.md)
- [Discord setup guide →](discord.md)
- [Gateway Devices guide →](gateway-devices.md)
- [Get support →](../troubleshooting/support.md)

---

**Integrate once. Work from anywhere.**
