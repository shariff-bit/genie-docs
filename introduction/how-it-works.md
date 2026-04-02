# How Genie Works

---

![Architecture Overview](../images/how-it-works.png)
_Screenshot: Behind the scenes_

---

## The Simple Version

1. You sign up and pick a plan
2. Genie spins up a dedicated cloud server for you
3. You access it through your browser (or Telegram/Discord)
4. Everything you do is saved and synced automatically

That's it. No servers to manage, no infrastructure to worry about.

## Your Dedicated Server

When you subscribe, you get your own cloud server. Not shared, not containerized—actually yours. It runs 24/7 in the cloud.

The server comes with:
- Ubuntu Linux
- OpenClaw (the AI platform powering Genie)
- Your workspace directory  
- Full terminal access
- File storage based on your plan

## How You Access It

### Web Dashboard
Open genie.deva.me in any browser. Log in. You're in. Works on desktop, mobile, tablet—anything with a browser.

### Messaging Apps
Connect Telegram or Discord to chat with your AI assistant from your phone. Send a message, get help instantly.

### Multiple Ways In
Mix and match however you like. Use the web terminal for heavy work, ping your Telegram bot for quick questions.

## Behind the Scenes

### The Gateway
Genie uses WebSockets to keep a live connection between your browser and your server. This means:
- Terminal commands execute instantly
- File changes sync in real-time
- Chat messages arrive immediately

### File System
Your files live on your cloud server. When you edit a file in Genie's editor, it saves directly to the server. No upload/download dance.

### AI Integration
The AI has access to your server context. It can see what directory you're in, what files you're working with (if you share them), and give more relevant help.

## Two Modes Explained

### Vibe Mode
The friendly version. Simplified interface, guided actions, less overwhelming. Great if terminals aren't your thing yet.

### Pro Mode  
Full power. All the shortcuts, multiple terminal tabs, advanced file operations. For when you know what you're doing.

## Security

- All connections are encrypted (HTTPS/WSS)
- Your server is isolated—only you can access it
- Multiple authentication methods (Google, GitHub, passkeys)
- Secrets management built-in

## Credits System

Genie uses a credit-based system for AI usage:
- Each plan includes a daily allowance
- Use credits for AI chat, code help, etc.
- Buy more if you need them
- Unused allowance doesn't roll over (use it or lose it)

## What Happens When You Log In

1. **Authentication** - You log in (Google, GitHub, passkey, whatever)
2. **Server Check** - Genie checks your server status
3. **Dashboard Loads** - You see your home screen
4. **Gateway Connects** - WebSocket establishes connection
5. **Ready to Work** - Terminal, files, chat—all live

## Powered by OpenClaw

Genie is built on [OpenClaw](https://github.com/openclaw/openclaw), an open-source AI agent platform. That means:
- Proven, battle-tested tech
- Active development community
- Regular updates and improvements
- Transparency in how it works

---

**Next:** [Frequently Asked Questions](faq.md)
