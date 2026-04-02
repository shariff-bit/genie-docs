# Quick Tour

**Let's walk through Genie's interface. This'll take about 5 minutes.**

---

![Dashboard Overview](../images/dashboard-tour.png)
_Screenshot: Your Genie dashboard_

---

## The Layout

When you log in, you'll see:

### Top Bar
- **Server selector** - Switch between servers (if you have multiple)
- **Server status** - Green = running, red = stopped
- **Mode toggle** - Switch between Vibe and Pro mode
- **Quick actions** - Terminal and Chat buttons

### Left Sidebar
Main navigation:
- 🏠 **Home** - Your dashboard
- 💬 **Chats** - Message history
- 📁 **Files** - File browser
- ⚙️ **Settings** - Configuration
- 💳 **Credits** - Billing and usage
- 🏪 **App Store** - Extensions and apps

### Main Area
Where everything happens—terminal, files, chat, etc.

---

## 1. Home Dashboard

Your starting point. You'll see:

**Welcome Message**
"What's on your mind?" plus your name and time of day.

**Quick Actions**
Three big buttons:
- **Terminal** - Opens terminal panel
- **Chat** - Starts a new conversation
- **Files** - Opens file browser

**Server Status Card**
Shows if your server is running and healthy.

---

## 2. Terminal

Click the Terminal button or press the keyboard shortcut.

![Terminal Interface](../images/terminal-interface.png)
_Screenshot: Terminal Interface_

**What you'll see:**
- Full terminal emulator (like you're SSH'd in)
- Your username@server prompt
- Current directory shown

**Try this:**
```bash
pwd
# See your current directory

ls -la
# List all files

echo "Hello from Genie!"
# Print something
```

**Pro Tips:**
- Right-click to paste
- Shift+drag to select text
- ⌘C to copy (on Mac)
- Open multiple terminal tabs (Pro mode)

---

## 3. File Browser

Navigate to Files in the sidebar.

![File Browser](../images/file-browser.png)
_Screenshot: File management panel_

**What you'll see:**
- Folder tree on the left
- File list in the main area
- File actions (create, upload, delete)

**Try this:**
1. Click "File" to create a new file
2. Name it `hello.txt`
3. Double-click to open it
4. Type something
5. It auto-saves!

**Features:**
- Upload files (drag & drop or click)
- Download files (right-click)
- Create folders
- Built-in code editor with syntax highlighting

---

## 4. Chat Interface

Click Chats in the sidebar.

![Chat Interface](../images/chat-interface.png)
_Screenshot: Chat interface overview_

**What you'll see:**
- List of previous conversations
- "New Chat" button
- Message input area

**Try asking:**
- "How do I deploy a Node.js app?"
- "Explain Docker in simple terms"
- "Debug this error: [paste error message]"

The AI will respond based on your context.

---

## 5. Settings

Click Settings to explore configuration.

![Settings Overview](../images/settings-overview.png)
_Screenshot: Settings Overview_

**Key tabs:**

**Your AI**
- Set your name
- Add a bio
- Choose language
- Write custom rules (advanced)

**Channels**
- Connect Telegram
- Connect Discord  
- Manage chat requests

**Server**
- View server specs
- Check resource usage
- Manage SSH keys

---

## 6. Two Modes

Toggle between modes in the top right.

### Vibe Mode
- Simpler interface
- Guided actions
- Great for beginners
- Less overwhelming

### Pro Mode  
- All features unlocked
- Multiple terminal tabs
- Advanced file operations
- Keyboard shortcuts everywhere

**Try both!** See which you prefer. You can switch anytime.

---

## 7. Credits System

Click Credits in the sidebar.

![Credits Dashboard](../images/credits-dashboard.png)
_Screenshot: Credits Dashboard_

**What you'll see:**
- Current balance
- Daily allowance (resets every day)
- Usage stats
- Purchase button

**How it works:**
- AI interactions use credits
- You get a daily allowance with your plan
- Use it or lose it (doesn't roll over)
- Buy more if you run out

---

## 8. App Store

Check out Apps in the sidebar.

![App Store](../images/app-store.png)
_Screenshot: App marketplace_

**Currently available:**
- **Agent Budgets** - Manage AI spending limits

**Coming soon:**
- Analytics
- Notifications
- Agent Config

---

## Quick Tips

### Keyboard Shortcuts
- **Ctrl+`** (or Cmd+`) - Toggle terminal
- **⌘+K** - Open command palette
- **⌘+P** - Quick file search (Pro mode)

### Mobile Access
Everything works on mobile! The terminal is touch-friendly and the file browser adapts to smaller screens.

### Connect Messaging
Set up Telegram or Discord for mobile access:
1. Go to Settings → Channels
2. Click Telegram or Discord
3. Follow the setup wizard

---

## Next Steps

Now that you know your way around:

1. **[Deploy your first project](../guides/deploy-project.md)**
2. **[Connect Telegram](../guides/telegram-bot.md)** for mobile access
3. **[Customize your AI](../settings/ai-settings.md)** with custom rules
4. **[Explore features](../features/README.md)** in depth

---

**Questions?** Check the [FAQ](../introduction/faq.md) or [get support](../troubleshooting/support.md)
