# About Genie

Everything you need to know about Genie in one place.

---

## What is Genie?

Genie is your **AI assistant in the cloud**. Think of it as a personal dev environment that lives in your browser—no setup, no SSH keys, no config files.

You get:
- 🖥️ **Full terminal** - Real bash/zsh shell, right in your browser
- 📁 **File manager** - Browse, edit, upload files without leaving the web
- 💬 **AI chat** - Talk to your assistant via web, Telegram, or Discord
- 🔧 **Multi-server** - Manage multiple servers from one dashboard
- 🔐 **Secure by default** - OAuth login, encrypted secrets, automatic backups

**Who it's for:**
- Developers who want a cloud workspace without Kubernetes complexity
- Teams who need shared dev environments
- Anyone tired of "works on my machine" problems
- People who code from phones, tablets, or borrowed laptops

**What makes it different:**
Unlike traditional cloud platforms, Genie feels like a local terminal but with cloud benefits. No Docker knowledge required. No YAML files. Just log in and start typing commands.

---

## Why Choose Genie?

### ✅ Zero Setup

**Traditional cloud hosting:**
1. Sign up
2. Install CLI tools
3. Configure SSH keys
4. Learn Docker
5. Write deployment configs
6. Debug networking issues
7. Finally deploy (2 hours later)

**With Genie:**
1. Sign up
2. Start coding (2 minutes later)

No SSH keys. No Docker. No YAML. Just a terminal that works.

---

### ✅ Work from Anywhere

Your laptop broke? Phone is all you have? At a friend's house with their iPad?

**No problem.** Genie runs in any browser:
- Full terminal on mobile (yes, really)
- File editing on tablets
- SSH-free access (just log in with Google/GitHub)
- Connect via Telegram bot (code from your messaging app)

Your workspace follows you. No syncing. No setup. Just log in.

---

### ✅ AI That Actually Helps

Your AI assistant knows your server:
- "Show me the error logs" → Gets the last 100 lines
- "Restart nginx" → Runs the command
- "What's using all my disk space?" → Analyzes and explains

It's not just a chatbot—it has access to your actual server (with your permission).

**Connect it to Telegram:**
- Get alerts when your server goes down
- Check logs from your phone
- Deploy code with a text message

---

### ✅ Pay for What You Use

**No surprise bills:**
- Daily credit allowance (spend a little each day)
- Hard limits (never accidentally spend $1000)
- Free tier for trying it out
- Clear pricing (no hidden fees)

**Compare to AWS:**
- AWS: "You used 0.003 TB-seconds of Lambda invocation" → ???
- Genie: "You used $2.50 today" → ✅

---

### ✅ Secure Without the Hassle

**Built-in security:**
- OAuth login (Google, GitHub, Apple)
- 2FA available
- Passkeys supported (Face ID/Touch ID)
- Secrets encrypted at rest
- Automatic backups
- Private networking (servers talk to each other securely)

You get enterprise-grade security without hiring a security engineer.

---

## How It Works

### The Simple Version

```
You → Browser → Genie Server (in the cloud) → Your Files/Apps
```

1. You type commands in the browser terminal
2. They run on your Genie server (Ubuntu in the cloud)
3. Results show up in your terminal
4. Your files live on the server (persistent disk)

### The Technical Version

**Architecture:**

```
┌─────────────────┐
│  Your Browser   │  (Terminal UI, File Browser, Chat)
└────────┬────────┘
         │ WebSocket (secure)
         ▼
┌─────────────────┐
│  Genie Gateway  │  (Authentication, Routing)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Your Server    │  (Ubuntu 22.04 LTS)
│  - Terminal     │  (bash/zsh shell)
│  - Filesystem   │  (60-160GB persistent disk)
│  - AI Agent     │  (Claude/Gemini integration)
└─────────────────┘
```

**Key Components:**

1. **Terminal Emulator (xterm.js)**
   - Full VT100 terminal in your browser
   - Copy/paste works
   - Multiple tabs supported (Pro Mode)

2. **File System**
   - Persistent disk (survives restarts)
   - `/home/ubuntu/workspace` is your home
   - Install anything with `apt`, `npm`, `pip`, etc.

3. **WebSocket Gateway**
   - Real-time bidirectional communication
   - Secure (WSS/TLS)
   - Low latency (feels instant)

4. **AI Integration**
   - Chat interface talks to Claude/Gemini
   - Can run commands on your server (with permission)
   - Learns your project context

**Under the Hood:**

- **Server:** Ubuntu 22.04 LTS on AWS/GCP (varies by plan)
- **Regions:** US-East, US-West, EU-West, Asia-Pacific
- **Networking:** Private networking between your servers
- **Backups:** Automatic snapshots (if enabled)
- **Storage:** SSD persistent disks
- **Compute:** Shared or dedicated CPU (depends on plan)

---

## Frequently Asked Questions

### General

**Q: Is Genie like AWS/GCP/Azure?**  
A: No. Those are infrastructure providers. Genie is a **developer environment**. Think of it as "VS Code in the cloud" meets "your personal Linux server."

**Q: Do I need to know Docker/Kubernetes?**  
A: Nope. Genie is simpler. You get a Linux server. Install things with `apt`, `npm`, `pip` like normal. No containers required (though you can use Docker if you want).

**Q: Can I run databases?**  
A: Yes. Install PostgreSQL, MySQL, MongoDB, Redis—anything that runs on Ubuntu. Or use external services (Supabase, PlanetScale, etc.).

**Q: Is my data safe?**  
A: Yes. Encrypted in transit (TLS). Encrypted at rest (AES-256). Automatic backups available. SOC 2 Type 2 compliant (Enterprise plans).

**Q: What if my server crashes?**  
A: Your files are on a persistent disk—they're safe. Restart your server from Settings → Server → Restart. Takes 30 seconds.

---

### Pricing & Billing

**Q: How much does it cost?**  
A: Plans start at $20/month (Go plan). See [Subscription Plans](../credits/plans.md) for details.

**Q: What's the free tier?**  
A: Free tier includes:
- 1 server (512MB RAM, 1 vCPU)
- 20GB disk
- $0.10 daily credit allowance
- Access to all features (limited by resources)

**Q: What are credits?**  
A: Credits are how you pay for AI usage (chat, enhancements, analysis). Think of it like pre-paid minutes. See [How Credits Work](../credits/how-credits-work.md).

**Q: Can I get a refund?**  
A: Yes, within 14 days of first charge (no questions asked). After that, pro-rated refunds for annual plans only.

---

### Features & Limits

**Q: How many servers can I have?**  
A: Depends on your plan:
- Go: 1 server
- Plus: 3 servers
- Pro: 10 servers
- Enterprise: Unlimited

**Q: Can my team use it together?**  
A: Yes. Add team members in Settings → Workspaces → Members. Everyone gets their own login but can see shared servers.

**Q: Can I use my own domain?**  
A: Yes (Pro plan and above). Point `dev.yourcompany.com` to your Genie server.

**Q: Does it work on mobile?**  
A: Yes! The terminal works on phones/tablets. Not ideal for heavy coding, but great for quick fixes and monitoring.

**Q: Can I SSH into my server?**  
A: Yes (Pro plan and above). Generate SSH keys in Settings → Advanced → SSH Keys.

---

### Integrations

**Q: Can I connect GitHub?**  
A: Yes. Install git, add your SSH key to GitHub, clone repos like normal. Or use [Deploy Your First Project](../guides/deploy-project.md) guide.

**Q: Does it integrate with VS Code?**  
A: Not directly. But you can SSH into your server from VS Code (Pro plan). Or use the built-in code editor (CodeMirror).

**Q: Can I get notifications?**  
A: Yes. Connect Telegram or Discord in Settings → Channels. Get alerts for server issues, deployment completions, etc.

**Q: Can I use it with CI/CD?**  
A: Yes. Trigger deploys via webhooks, Deploy Hooks, or the API. See [Advanced Settings](../settings/advanced.md).

---

### Technical

**Q: What OS do I get?**  
A: Ubuntu 22.04 LTS (latest stable). Updated regularly (you control when).

**Q: Can I install custom software?**  
A: Yes. You have `sudo` access. Install anything from `apt`, or compile from source.

**Q: What shell do I get?**  
A: Bash by default. Install zsh, fish, or any shell you want.

**Q: Is root access available?**  
A: Yes, via `sudo`. You're the admin of your server.

**Q: Can I use GPU workloads?**  
A: Not yet. Genie is optimized for web apps, APIs, and general development. GPU plans coming 2026.

**Q: What about IPv6?**  
A: Supported (all servers have both IPv4 and IPv6).

---

### Security & Privacy

**Q: Who can see my files?**  
A: Only you (and team members you invite). Genie staff **cannot** access your files without explicit permission (required for support requests).

**Q: Is my code private?**  
A: Yes. Even if you use AI chat, we don't train models on your code. See [Security Overview](../security.md).

**Q: What happens if I delete my account?**  
A: All your data is permanently deleted within 30 days. Backups are wiped. No recovery possible.

**Q: Is 2FA supported?**  
A: Yes. Enable in Settings → Security → Two-Factor Authentication.

**Q: Can I use passkeys?**  
A: Yes (Face ID, Touch ID, Windows Hello, YubiKey). See Settings → Security → Passkeys.

---

### Troubleshooting

**Q: My terminal is blank/frozen**  
A: Try:
1. Hard refresh (Ctrl+Shift+R)
2. Restart your server (Settings → Server → Restart)
3. Check [Troubleshooting](../troubleshooting.md)

**Q: I can't log in**  
A: Check:
1. Are you using the right OAuth provider? (Google/GitHub/Apple)
2. Is your account active? (check email for suspension notice)
3. Try incognito mode (clears cached sessions)

**Q: My server is slow**  
A: Check:
1. `htop` - What's using CPU/memory?
2. `df -h` - Disk full?
3. Upgrade your plan if you've outgrown your resources

---

## What's Next?

- [Create Your Account →](../getting-started/creating-account.md)
- [Take the Quick Tour →](../getting-started/quick-tour.md)
- [See Subscription Plans →](../credits/plans.md)
- [Join the Community →](../support.md)

---

**Ready to start?** → [Sign Up](https://genie.deva.me)
