# Chat Interface

**Talk to your AI assistant. Get help, brainstorm, debug—all through chat.**

---

![Chat Interface](../images/chat-interface-full.png)
_Screenshot: Chat conversation_

---

## What Is It?

Genie's chat lets you have conversations with your AI assistant. Ask questions, get code help, brainstorm ideas, or debug errors. It works in the web app, Telegram, and Discord.

## Opening Chat

**Three ways:**

1. **Sidebar** - Click "Chats" to see all conversations
2. **Home screen** - Click the "Chat" quick action
3. **New chat** - Click "New Chat" button to start fresh

---

## Interface Tour

![Chat Layout](../images/chat-layout.png)
_Screenshot: Chat Layout_

### Chat List (Left)
Shows all your conversations:
- Preview of the last message
- Timestamp ("25m ago", "4d ago")
- Click to open that conversation

### Message Area (Center)
- Your messages on the right
- AI responses on the left
- Timestamps for each message
- Code blocks are syntax highlighted

### Input Box (Bottom)
- Type your message here
- Press Enter to send (or ⌘+Enter)
- Supports markdown formatting

---

## Basic Usage

### Starting a Conversation

1. Click "New Chat" or just start typing
2. Type your question or request
3. Press Enter
4. AI responds in a few seconds

**Example questions:**
```
How do I deploy a Node.js app on this server?

Explain what this error means: ImportError: No module named 'flask'

Help me write a function that validates email addresses

What's the difference between npm and yarn?
```

### Continuing a Thread

The AI remembers context within a conversation. You can:
- Ask follow-up questions
- Reference previous messages ("Can you elaborate on that?")
- Build on earlier topics

### Starting a New Topic

When switching topics, start a new chat:
1. Click "New Chat" button
2. This gives the AI a fresh context

---

## What the AI Can Help With

### Code Help

**Writing code:**
```
Write a Python function that:
- Takes a list of numbers
- Returns only the even numbers
- Include error handling
```

**Explaining code:**
```
What does this regex do: ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
```

**Debugging:**
```
I'm getting this error when I run npm install:
[paste error]

What's wrong?
```

### System Administration

```
How do I check if nginx is running?

Set up a cron job to run a script every hour

Why is my disk almost full? Show me how to find large files
```

### Deployment & DevOps

```
Walk me through deploying a Django app with Gunicorn

How do I set up SSL with Let's Encrypt?

Create a docker-compose file for:
- Node.js app
- PostgreSQL database
- Redis cache
```

### Learning

```
Explain webhooks like I'm 5

What's the difference between SQL and NoSQL?

Teach me the basics of Git branching
```

---

## Advanced Features

### Code Blocks in Responses

The AI formats code nicely with syntax highlighting:

\`\`\`python
def hello(name):
    return f"Hello, {name}!"
\`\`\`

Click the copy button to grab the code.

### Markdown Support

**In your messages:**
- \*\*bold\*\* for **bold**
- \*italic\* for *italic*
- \`code\` for `inline code`
- Lists with - or 1.

**In AI responses:**
All markdown is rendered nicely.

### Context Awareness

The AI can see (with your permission):
- What directory you're in
- Recent terminal commands
- Files you're working on

This makes responses more relevant.

---

## Chat via Messaging Apps

### Telegram Integration

Connect your Telegram account to chat with Genie from your phone.

**Setup:**
1. Go to Settings → Channels → Telegram
2. Click "Use @genie_deva_bot"
3. Open Telegram
4. Message the bot
5. Start chatting!

**Usage:**
Just message the bot like you'd message a friend. Same AI, different interface.

**Benefits:**
- Chat from anywhere (no browser needed)
- Get notifications when AI responds
- Mobile-native experience

[Full Telegram guide →](../integrations/telegram.md)

### Discord Integration

Connect Discord for team access.

**Setup:**
1. Settings → Channels → Discord
2. Follow the bot setup wizard
3. Invite bot to your server
4. Chat in a channel or DM

**Benefits:**
- Share AI with your team
- Keep conversations in Discord
- Works alongside other bots

[Full Discord guide →](../integrations/discord.md)

---

## Best Practices

### Be Specific

**Vague:**
```
Help with Python
```

**Better:**
```
I'm getting a "list index out of range" error 
in my Python script when I try to access mylist[5]. 
How do I fix this?
```

### Provide Context

**Not enough:**
```
This doesn't work [paste code]
```

**Much better:**
```
I'm trying to connect to a PostgreSQL database.
This code gives an authentication error:

[paste code]

Error message: [paste error]

I'm running Python 3.9 and psycopg2 version 2.9
```

### Break Down Complex Questions

**Instead of this:**
```
How do I build a full e-commerce site with user auth, 
payment processing, inventory management, and email notifications?
```

**Try this:**
```
I want to build an e-commerce site. Let's start with 
user authentication. What's the best approach for a 
Node.js/Express app?
```

Then ask follow-ups as you build each piece.

### Use Follow-Ups

```
You: How do I install Redis?
AI: [gives instructions]

You: Got it installed. Now how do I configure it to start on boot?
AI: [explains systemd service]

You: Perfect. How do I check if it's running?
AI: [shows commands]
```

The AI remembers the context.

---

## Common Use Cases

### Quick Lookups

```
What's the syntax for a Python list comprehension?

Remind me how to create a git branch

What port does MySQL use by default?
```

### Debugging Sessions

```
I deployed my app but it's returning 500 errors.
Let me paste the error logs...

[paste logs]

What's causing this?
```

### Learning New Tech

```
I've never used Docker before. Explain containers 
in simple terms, then show me how to run a simple 
Node.js app in a container.
```

### Code Review

```
Review this function and suggest improvements:

[paste code]
```

---

## Tips & Tricks

### Save Good Responses

Copy helpful responses to a notes file for future reference. The AI might give slightly different answers each time.

### Experiment with Phrasing

If you don't get a good answer:
- Rephrase your question
- Add more context
- Break it into smaller questions

### Use Chat History

Scroll through old conversations to find:
- Solutions to past problems
- Code snippets you've used before
- Explanations you've forgotten

### Credits Awareness

Each message uses credits. For simple lookups, sometimes Google is free. Save AI for when you need:
- Complex explanations
- Custom code generation
- Interactive debugging

---

## Limitations

### Not Always Perfect

The AI can:
- Make mistakes in code
- Misunderstand vague questions
- Give outdated info (if its training data is old)

**Always test code before using it in production.**

### Context Limits

Long conversations can hit context limits. If the AI seems to "forget" earlier parts of the chat, start a new conversation.

### No File Access (Yet)

The AI can't directly:
- Read your files
- Execute commands on your server
- Make changes to your code

You have to copy/paste content to share it.

---

## Troubleshooting

### AI Not Responding
- Check your internet connection
- Look at your credits balance (Settings → Credits)
- Try refreshing the page
- Start a new chat

### Strange Responses
- AI might be confused—try rephrasing
- Start a new conversation for fresh context
- Be more specific with your question

### Telegram Bot Not Working
- Make sure you've connected it (Settings → Channels)
- Check you're messaging the right bot
- See [Telegram integration troubleshooting](../troubleshooting/chat.md)

---

## Privacy & Security

### What the AI Sees

Only what you explicitly send in messages. It doesn't:
- Scan your files automatically
- Monitor your terminal commands
- Access your passwords or secrets

### Message Storage

Conversations are stored on Genie's servers to maintain chat history. You can:
- Delete individual chats
- Clear all history

### Sharing Sensitive Info

**Never paste:**
- API keys or passwords
- Private keys
- Credit card numbers
- Personal data you want to keep private

---

## Next Steps

- [Connect Telegram](../integrations/telegram.md) - Chat from your phone
- [Set up Discord](../integrations/discord.md) - Team AI access
- [Understanding Credits](../credits/understanding-credits.md) - How chat usage is billed

---

**Questions?** [Chat troubleshooting guide](../troubleshooting/chat.md)
