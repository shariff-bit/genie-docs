# Discord Integration

**Bring your Genie AI into Discord for team collaboration.**

---

![Discord Integration](../images/discord-setup.png)
_Screenshot: Discord bot in action_

---

## Why Use Discord?

- 👥 **Team access** - Share AI with your team
- 💬 **Channel-based** - Keep conversations organized
- 🔔 **Native notifications** - See responses in Discord
- 🤖 **Bot ecosystem** - Runs alongside other bots
- 📝 **Persistent chat** - All messages logged in server

---

## Setup Guide

### What You Need

1. A Discord server (where you have admin permissions)
2. A Genie account
3. 10 minutes for setup

### Step 1: Create Discord Bot

Go to [Discord Developer Portal](https://discord.com/developers/applications):

1. Click **"New Application"**
2. Name it: "Genie AI" (or whatever you like)
3. Click **"Create"**

![Create App](../images/discord-create-app.png)
_Screenshot: Create App_

### Step 2: Add Bot to Application

In your new application:

1. Click **"Bot"** in the left sidebar
2. Click **"Add Bot"**
3. Confirm "Yes, do it!"
4. Your bot is created!

### Step 3: Get Bot Token

Still on the Bot page:

1. Under "TOKEN", click **"Reset Token"**
2. Click "Yes, do it!"
3. Copy the token (looks like: `MTAy...xyz`)
4. **SAVE THIS SOMEWHERE SAFE** - you can only see it once

![Bot Token](../images/discord-bot-token.png)
_Screenshot: Bot Token_

### Step 4: Connect to Genie

Now back to Genie:

1. Open Genie web dashboard
2. Go to **Settings → Channels → Discord**
3. Paste your bot token
4. Click **"Connect"**

You'll see "Custom bot connected (using token)" ✓

### Step 5: Invite Bot to Server

Generate invite URL:

1. Go back to Discord Developer Portal
2. Click **"OAuth2"** → **"URL Generator"**
3. Under "SCOPES", check:
   - `bot`
   - `applications.commands`
4. Under "BOT PERMISSIONS", check:
   - `Send Messages`
   - `Read Messages/View Channels`
   - `Read Message History`
   - `Attach Files` (optional, for code snippets)
5. Copy the generated URL at bottom

![OAuth2 Setup](../images/discord-oauth-setup.png)
_Screenshot: OAuth2 Setup_

6. Open URL in browser
7. Select your Discord server
8. Click **"Authorize"**
9. Complete captcha if prompted

**Your bot is now in your server!**

---

## Using Discord Bot

### In a Channel

Mention the bot to talk to it:

```
@GenieAI how do I set up a PostgreSQL database?
```

Bot responds in the same channel.

### Direct Messages

1. Find bot in server member list
2. Right-click → Message
3. Chat privately

Same AI, but responses go to DMs instead of channel.

### Multiple People

Any server member can talk to the bot:

```
Alice: @GenieAI explain React hooks
[Bot responds]

Bob: @GenieAI what about useEffect?
[Bot responds]

Charlie: @GenieAI [asks something else]
[Bot responds]
```

Everyone shares the same Genie account's AI and credits.

---

## Bot Configuration

### Permissions

**Minimum required:**
- Read Messages/View Channels
- Send Messages
- Read Message History

**Optional (nice to have):**
- Attach Files (for longer code snippets)
- Embed Links (for rich formatting)
- Use External Emojis

**To edit permissions:**
1. Server Settings → Roles
2. Find your bot's role
3. Adjust permissions

### Restricting Access

**Option 1: Channel-specific**

Make bot only work in certain channels:

1. Channel Settings → Permissions
2. Find your bot's role
3. Toggle permissions on/off

**Option 2: Role-based**

Only certain roles can use bot:

1. Create role: "AI Access"
2. Give bot permission to only respond to that role
3. Assign role to team members who should have access

### Custom Name & Avatar

**Change display name:**
1. Right-click bot in member list
2. Edit Server Profile (if you have permission)
3. Change nickname

**Change avatar:**
1. Discord Developer Portal
2. Your Application → Bot
3. Upload image under "APP ICON"

---

## Common Use Cases

### Code Reviews

```
Developer: @GenieAI review this code:
[pastes code]

Bot: Here's what I notice...
- Line 15: Consider using const instead of let
- Line 23: This could be simplified
- etc.
```

### Debug Help

```
@GenieAI I'm getting this error:
Error: Cannot find module 'express'

Bot: This error means Express isn't installed.
Try running: npm install express
```

### Team Learning

```
Junior Dev: @GenieAI what's middleware in Express?

Bot: [Explains middleware]

Senior Dev: @GenieAI give an example with JWT auth

Bot: [Shows JWT middleware example]
```

### Quick Lookups

```
@GenieAI what port does MongoDB use?

Bot: MongoDB uses port 27017 by default.
```

---

## Best Practices

### Designated Channel

Create a #genie-ai or #bot-chat channel:
- Keeps bot conversations organized
- Doesn't clutter other channels
- Easy to find old AI responses

### @Mention Required

Configure bot to only respond when mentioned:
- Prevents accidental triggers
- Makes it clear when someone's talking to AI
- Keeps channels readable

### Credit Awareness

Remember: **Every Discord message uses credits from YOUR Genie account.**

If 10 people use the bot, they're all drawing from your credit pool.

**Solutions:**
- Each team member gets their own Genie account
- Monitor usage in Settings → Credits
- Upgrade plan for higher daily allowance

---

## Managing Chat Requests

When someone first messages your bot, you might need to approve them:

**Check pending requests:**
1. Genie dashboard → Settings → Channels
2. Scroll to **"Pending Chat Requests"**
3. See who requested access
4. **Approve** or **Deny**

**Why this exists:**  
Your AI has access to your server context. You control who can use it.

**For team bots:**  
Approve your teammates once. Then they can chat freely.

---

## Troubleshooting

### Bot Shows Offline

**Possible causes:**
1. Token is wrong (check Settings → Channels)
2. Bot wasn't properly invited
3. Genie servers are having issues (rare)

**Fix:**
- Reconnect bot in Settings
- Regenerate token and paste new one
- Reinvite bot to server

### Bot Not Responding to @Mentions

**Check:**
1. Does bot have "Read Messages" permission in that channel?
2. Is bot actually online (green dot)?
3. Did you spell bot name correctly?

**Still not working?**
- Try DMing the bot directly
- Check Genie credits balance
- Verify bot is connected in Settings

### Bot Responding to Everything

Bot should only respond when mentioned. If it's replying to every message:

**Fix:**
1. Reconnect bot in Settings
2. Make sure permissions are correct
3. Bot should require @mention

### Can't Add Bot to Server

**Common issues:**
- You're not admin on the server
- Invite URL is expired
- Bot is already in server (check member list)

**Generate new invite URL** and try again.

---

## Advanced Features

### Slash Commands (Future)

Coming soon: Bot will support slash commands:

```
/genie deploy - Deployment help
/genie debug - Debug assistant
/genie explain <topic> - Explain concepts
```

Check updates for when this launches.

### Role-Based Responses

Future feature: Different responses based on Discord role.

Example:
- `@junior-dev` role gets more detailed explanations
- `@senior-dev` role gets concise, advanced answers

### Integration with Channels

Future: Bot could monitor specific channels and offer help automatically when it detects errors or questions.

---

## Multiple Bots

Want separate bots for different purposes?

**Current limitation:** One Discord bot per Genie account.

**Workaround:**
- Create multiple Genie accounts
- Each has its own Discord bot
- Each draws from its own credits

**Use case:**
- Personal bot for dev work
- Team bot for client projects
- Different bots for different teams

---

## Credits Usage

Same as other channels:
- Each AI response costs credits
- Shared across all team members using bot
- Counts against YOUR daily allowance
- Monitor in Settings → Credits

**Pro tip:** If multiple people use the bot heavily, consider:
- Upgrading to Plus or Pro plan (higher allowance)
- Everyone chips in for subscription
- Each person gets their own Genie account

[More on credits →](../credits/understanding-credits.md)

---

## Privacy & Security

### What Bot Can See

**In channels:**
- Messages in channels it has access to
- @mentions of the bot
- Replies to bot's messages

**Cannot see:**
- Private channels (unless invited)
- DMs between users
- Messages in other servers

### Token Security

**Your bot token is like a password.** Never share it publicly!

**If compromised:**
1. Go to Discord Developer Portal
2. Bot → Reset Token
3. Update token in Genie Settings

Old token stops working immediately.

### Team Data

If using for a team:
- All chat history visible to everyone in channel
- Private DMs with bot stay private
- Bot doesn't share info between users

---

## Comparison: Discord vs Telegram

|Feature|Discord|Telegram|
|---|---|---|
|**Best for**|Teams|Personal|
|**Interface**|Channels & threads|Direct chat|
|**Notifications**|Per-channel|Global|
|**Team access**|Built-in|Manual sharing|
|**Mobile**|Good|Excellent|
|**Desktop**|Excellent|Good|

**Use both!**  
Discord for team, Telegram for personal mobile access.

---

## Next Steps

- [Telegram Integration](telegram.md) - Personal mobile access
- [Settings Overview](../settings/README.md) - Other configurations
- [Team Workflows](../use-cases/collaboration.md) - Using Genie with teams

---

**Need help?** [Discord troubleshooting](../troubleshooting/chat.md)
