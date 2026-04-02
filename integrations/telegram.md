# Telegram Integration

**Chat with your Genie AI from anywhere using Telegram.**

---

![Telegram Setup](../images/telegram-setup.png)
_Screenshot: Telegram integration_

---

## Why Use Telegram?

- 📱 **Mobile-first** - Chat from your phone
- 🔔 **Notifications** - Get alerts when AI responds
- 💬 **Familiar interface** - Use an app you know
- ⚡ **Fast** - Quick questions on the go
- 🌍 **Works anywhere** - Even when traveling

---

## Quick Setup (2 Minutes)

### Option 1: Use @genie_deva_bot (Recommended)

The fastest way:

**Step 1: Connect in Genie**
1. Open Genie web dashboard
2. Go to Settings → Channels
3. Find the Telegram section
4. Click **"Use @genie_deva_bot"**

**Step 2: Start Chat**
1. Telegram opens automatically
2. Or search for `@genie_deva_bot` manually
3. Click "Start" at the bottom
4. Send your first message!

**That's it!** Your AI is now accessible via Telegram.

---

## Advanced Setup

### Option 2: Telegram Login Widget

Uses Telegram's official OAuth:

1. Settings → Channels → Telegram
2. Click **"Or link via Telegram Login Widget"**
3. Telegram asks for permission
4. Approve it
5. You're connected

### Option 3: Bring Your Own Bot

Want a custom bot with your own name?

**Create your bot:**
1. Open Telegram
2. Message [@BotFather](https://t.me/botfather)
3. Send `/newbot`
4. Choose a name: "My Genie Assistant"
5. Choose a username: `my_genie_bot` (must end in `bot`)
6. BotFather gives you a **token** - copy it!

**Connect it to Genie:**
1. Settings → Channels → Telegram
2. Click **"Bring your own bot"**
3. Paste your bot token
4. Click "Connect"
5. Done!

Now your custom bot is powered by Genie.

![Custom Bot](../images/custom-telegram-bot.png)
_Screenshot: Custom Bot_

---

## Using Telegram Chat

### Starting a Conversation

Just message the bot like you'd message a friend:

```
Hey, how do I install Node.js on Ubuntu?
```

The AI responds based on your Genie settings (name, bio, rules).

### Commands

**Built-in commands:**
```
/start - Wake up the bot (first time)
/help - See what you can do
```

**Everything else:**  
Just type normally. No special syntax needed.

### What You Can Do

Same things as web chat:

**Ask questions:**
```
What's the difference between TCP and UDP?
```

**Get code help:**
```
Write a Python function to reverse a string
```

**Debug errors:**
```
I'm getting "Module not found" when I import pandas
```

**Quick lookups:**
```
Remind me what the git rebase command does
```

---

## Mobile Best Practices

### Keep Messages Short

On mobile, shorter exchanges work better:

**Instead of:**
```
I need help with a React component that manages state 
for a complex form with validation, API calls, and 
error handling. Can you show me the full implementation?
```

**Try:**
```
Show me a React component with form state management

[AI responds]

Now add validation

[AI adds it]

How about error handling?
```

Break it into chunks.

### Use Voice Messages

Telegram supports voice!

1. Hold the mic button
2. Talk your question
3. Send it
4. AI transcribes and responds

Great for when you're walking or can't type.

### Save Useful Responses

Telegram lets you:
- Star messages (tap and hold → Star)
- Forward to "Saved Messages"
- Copy code blocks easily

Build your personal code snippet library.

---

## Notifications

### Getting Alerted

By default, you get a notification when your Genie AI responds.

### Managing Notifications

**Too noisy?**

In Telegram:
1. Open chat with bot
2. Tap top bar → profile
3. Tap "Notifications"
4. Mute for 1 hour / 8 hours / always

**Want sound for important replies?**
- Keep notifications on
- Use custom notification tone for this bot

---

## Multiple Devices

Telegram syncs across devices. Start a chat on your phone, continue on desktop:

1. Phone: Ask a question while walking
2. Desktop: See the response, continue the convo
3. Tablet: Review the full thread later

All perfectly synced.

---

## Privacy & Security

### What the Bot Sees

**The bot sees:**
- Messages you send it
- Your Telegram user ID
- Your Telegram username (if public)

**The bot does NOT see:**
- Other Telegram chats
- Your contacts
- Messages to other bots

### Who Has Access

If using `@genie_deva_bot`:
- Only you can chat with it (tied to your Genie account)
- Others can't use your AI

If using a custom bot:
- Anyone with the bot username can find it
- But you control who can actually use it (via Settings → Pending Requests)

### Data Storage

Chat history is stored:
- In Telegram (their servers)
- In Genie (our servers)

Both encrypted in transit. Messages aren't used to train AI models.

---

## Sharing Your Bot

### With Friends

You CAN give friends your bot username. They'll send a chat request.

**You control access:**
1. Settings → Channels → Pending Chat Requests
2. See who wants access
3. Approve or deny

**Important:** Approved users share your credit pool. Their usage counts against YOUR daily allowance.

### For Teams

Want team access? Better approach:
- Each team member gets their own Genie account
- Each has their own bot
- No shared credits, cleaner separation

---

## Troubleshooting

### Bot Not Responding

**Check these:**

1. **Is it connected?**
   - Settings → Channels → Telegram
   - Should show "Connected"

2. **Are you approved?**
   - Check Pending Chat Requests
   - Approve yourself if needed

3. **Out of credits?**
   - Settings → Credits
   - Check daily allowance / balance

4. **Telegram down?**
   - Rare, but check [Telegram status](https://downdetector.com/status/telegram/)

**Still not working?**
- Try `/start` command
- Disconnect and reconnect bot in Settings
- Create a new bot and try that

### Wrong Bot Responding

Make sure you're messaging:
- The bot you set up in Genie
- Not a different bot with similar name

**Check bot username carefully!**

### Messages Delayed

Could be:
- Slow internet connection
- High server load (rare)
- Complex query taking time to process

Usually AI responds within 2-10 seconds.

### Can't Find Bot

If you used custom bot:
1. Make sure username ends in `bot`
2. Search exact username in Telegram
3. Username is case-sensitive

---

## Advanced Tips

### Inline Queries (Coming Soon)

Future feature: Type `@yourbot query here` in ANY chat to get quick AI help without leaving that conversation.

### Bot Commands

You can add custom commands to your bot via BotFather:

```
/deploy - Quick deployment guide
/logs - How to check logs
/help - General help
```

Set these up in BotFather, then message your bot with them.

### Integrations

Combine Telegram + other tools:

**Telegram + IFTTT:**
- Get weather alerts, trigger bot responses
- Automate workflows

**Telegram + Shortcuts (iOS):**
- Siri trigger to message bot
- "Hey Siri, ask Genie to explain Docker"

---

## Switching Bots

Want to change bots?

**Steps:**
1. Settings → Channels → Telegram
2. Click "Disconnect"
3. Set up new bot
4. Old bot stops working for Genie

**Note:** Chat history from old bot stays in Telegram, but won't show in Genie's web chat.

---

## Credits Usage

Every message via Telegram uses credits:
- Each AI response costs based on length
- Same pricing as web chat
- Counts against daily allowance
- Can buy more if needed

**Tip:** Use Telegram for quick questions. Use web chat for longer coding sessions (easier to copy/paste code).

[More on credits →](../credits/understanding-credits.md)

---

## Comparison: Official Bot vs Custom Bot

### @genie_deva_bot (Official)

**Pros:**
- ✅ Zero setup
- ✅ Works instantly
- ✅ No tokens to manage

**Cons:**
- ❌ Shared name (everyone uses same bot username)
- ❌ Can't customize bot profile picture

### Custom Bot

**Pros:**
- ✅ Your own bot name
- ✅ Custom profile picture
- ✅ Feels more personal

**Cons:**
- ❌ Extra setup (BotFather, tokens)
- ❌ You manage the bot token

**Recommendation:** Start with official bot. Switch to custom if you want personalization.

---

## Next Steps

- [Discord Integration](discord.md) - Team access via Discord
- [Chat Best Practices](../features/chat.md) - Get the most from AI
- [Mobile Workflow](../use-cases/development.md) - Code from your phone

---

**Need help?** [Chat troubleshooting](../troubleshooting/chat.md)
