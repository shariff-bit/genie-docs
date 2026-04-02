# Channel Integrations

**Connect Telegram, Discord, or WhatsApp to chat with your AI from anywhere.**

---

![Channel Settings](../images/channel-settings.png)
_Screenshot: Channel integration panel_

---

## Where to Find It

Settings → Channels (second tab)

---

## What Are Channels?

Channels let you talk to your Genie AI through messaging apps you already use:
- 📱 **Telegram** - Chat from your phone
- 🎮 **Discord** - Team access via server
- 📲 **WhatsApp** - Coming soon

**Why use them?**
- Don't need to open the web dashboard
- Get AI help while mobile
- Notifications when AI responds
- More convenient for quick questions

---

## Telegram Integration

### Quick Setup (Recommended)

**Option 1: Use @genie_deva_bot**

The easiest way:

1. Click "Use @genie_deva_bot"
2. Opens Telegram automatically
3. Start chat with the bot
4. Send a message
5. Done! You're connected

**That's it.** No tokens, no config, just works.

### Advanced Setup

**Option 2: Link via Telegram Login Widget**

1. Click "Or link via Telegram Login Widget"
2. Follow Telegram's login flow
3. Authorize the connection
4. Connected!

**Option 3: Bring Your Own Bot**

Want a custom bot?

1. Click "Bring your own bot"
2. Create a bot via [@BotFather](https://t.me/botfather)
3. Get your bot token
4. Paste it into Genie
5. Your custom bot is now connected

[Full Telegram setup guide →](../integrations/telegram.md)

### Using Telegram

Once connected:
- Message the bot like a friend
- Same AI as the web chat
- Get responses via Telegram notifications
- Works anywhere you have phone service

**Commands:**
```
/start - Wake up the bot
/help - See what you can do
Just type normally - Ask questions
```

---

## Discord Integration

### Setup

1. Click "Reconnect" (or initial setup button)
2. Choose how to connect:
   - **Use official bot** (coming soon)
   - **Custom bot** (available now)

### Custom Bot Setup

For now, you'll use a custom Discord bot:

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a new application
3. Add a bot to it
4. Copy the bot token
5. Paste token into Genie
6. Invite bot to your server
7. Connected!

[Full Discord setup guide →](../integrations/discord.md)

### Using Discord

Once your bot is in a server:
- Mention it: `@YourBot help me with this code`
- DM it directly for private chats
- Multiple team members can use the same bot
- Responses appear in Discord (not web)

**Note:** Discord bots cost credits per message, same as web chat.

---

## WhatsApp Integration

**Status:** Coming Soon

We're working on WhatsApp support! Check back later or watch for announcements.

---

## Pending Chat Requests

When someone tries to chat with your AI via Telegram/Discord, they may need approval first.

![Pending Requests](../images/pending-requests.png)
_Screenshot: Device approval queue_

**Where to see them:**  
Settings → Channels → Pending Chat Requests section

**What you'll see:**
- User who requested access
- Platform (Telegram or Discord)
- When they requested

**Actions:**
- **Approve** - Let them chat with your AI
- **Deny** - Block the request

**Why this exists:**  
Privacy. Your AI has access to your server context. You control who can use it.

**If "No pending requests":**  
Nobody's trying to access your bot. You're all set.

---

## Gateway Devices

**What they are:**  
Physical devices (like your phone or laptop) connected to your Genie server gateway.

![Gateway Devices](../images/gateway-devices.png)
_Screenshot: Connected devices overview_

**Where to see them:**  
Settings → Channels → Gateway Devices section

**What you'll see:**
- Device name
- Connection status
- Last seen timestamp

**Why you'd have them:**
If you're using Genie's mobile app or desktop client (when available), they show up here.

**Currently:**  
Most users won't have any. That's normal if you only use the web interface.

---

## Multiple Channel Strategy

You can connect ALL channels at once. Here's how people use them:

### Mobile + Desktop Setup
- **Telegram** - Quick questions on the go
- **Web** - Deep work sessions at desk
- **Discord** - Team collaboration

### Solo Developer
- **Web** - Primary interface for coding
- **Telegram** - Check deployment logs from phone

### Team Setup
- **Discord** - Shared AI in team server
- **Web** - Individual deep work
- Each person has own Genie account

---

## Managing Connections

### Disconnecting a Channel

Telegram or Discord getting noisy?

1. Go to that channel's settings
2. Click "Disconnect" or "Remove"
3. Confirm
4. Bot stops responding

You can reconnect anytime.

### Switching Bots

Want a different Telegram bot?

1. Disconnect current bot
2. Click "Bring your own bot"
3. Enter new bot token
4. New bot takes over

Old bot stops working for Genie (but still exists in Telegram).

---

## Troubleshooting

### "Bot not responding" (Telegram)

**Check:**
1. Is bot connected in Settings?
2. Did you approve your own chat request?
3. Try `/start` command
4. Check credits balance (out of credits = no response)

**Still broken?**
- Disconnect and reconnect
- Try a different bot
- Contact support

### "Can't connect Discord"

**Common issues:**
- Wrong bot token (check for copy/paste errors)
- Bot not invited to server yet
- Bot permissions too restrictive

**Fix:**
1. Verify token is correct
2. Reinvite bot with proper permissions
3. Try reconnecting in Settings

### "No messages showing up"

Make sure:
- Bot is actually connected (check Settings)
- You're messaging the RIGHT bot
- Bot has permission to send messages
- Credits aren't depleted

---

## Credits & Channels

**Important:** Using AI via Telegram/Discord uses credits, same as web chat.

Each message costs a bit. Keep an eye on your balance if you're chatting heavily via phone.

[More on credits →](../credits/understanding-credits.md)

---

## Privacy & Security

### What Channels Can See

**Telegram/Discord bots can see:**
- Messages you send them
- Your user ID on that platform
- When you message them

**They CANNOT see:**
- Other chats on Telegram/Discord
- Your contacts
- Messages to other bots

### Data Flow

When you message via Telegram:
1. Message goes to Telegram servers
2. Forwarded to Genie servers
3. AI processes it
4. Response sent back through Telegram
5. You see the reply

All encrypted in transit.

### Shared Bots (Discord teams)

If multiple people use the same Discord bot:
- Everyone uses the same Genie account
- All see same conversation history
- All draw from same credit pool

**For privacy:** Each team member should have their own Genie account with own bot.

---

## Next Steps

- [Telegram Setup Guide](../integrations/telegram.md) - Detailed walkthrough
- [Discord Setup Guide](../integrations/discord.md) - Custom bot instructions
- [Chat from Phone](../features/chat.md) - Mobile best practices

---

**Need help?** [Chat troubleshooting](../troubleshooting/chat.md)
