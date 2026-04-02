# Terminal Access

**A real terminal, in your browser. No SSH client needed.**

---

![Terminal Interface](../images/terminal-full.png)
_Screenshot: Terminal in action_

---

## What Is It?

Genie's terminal is a full-featured terminal emulator powered by xterm.js. It's like having a direct SSH connection to your server, but it runs entirely in your web browser.

## Opening the Terminal

**Three ways:**

1. **Dashboard button** - Click "Terminal" on your home screen
2. **Keyboard shortcut** - Press `Ctrl+`` (or `Cmd+`` on Mac)
3. **Top bar** - Click the Terminal icon

The terminal opens as a panel at the bottom of your screen.

---

## Interface Tour

![Terminal Controls](../images/terminal-controls.png)
_Screenshot: Terminal Controls_

### Panel Controls (Top Right)
- **Minimize** - Hide terminal (keyboard shortcut still works)
- **New Tab** - Open additional terminal tab (Pro mode)
- **Maximize** - Full-screen terminal
- **Close** - Close terminal panel

### Status Bar (Bottom)
Shows:
- Active terminal tab number
- Connection status
- Current directory
- Time and date

### Tab Bar
In Pro mode, see all your open terminals. Click to switch between them.

---

## Basic Usage

### Running Commands

Just type and press Enter. Works exactly like a regular terminal:

```bash
# Navigate directories
cd my-project
ls -la

# Install packages
npm install

# Start servers
python manage.py runserver

# Check logs
tail -f /var/log/app.log
```

### Copy and Paste

**To copy:**
- Shift+drag to select text
- Press ⌘C (Mac) or Ctrl+C (Linux/Windows)
- Or right-click and select Copy

**To paste:**
- Press ⌘V (Mac) or Ctrl+V (elsewhere)
- Or right-click and select Paste
- Or middle-click (if your mouse has it)

### Clear the Screen

```bash
clear
# Or press Ctrl+L
```

---

## Multiple Terminal Tabs (Pro Mode)

In Pro mode, you can have multiple terminals open at once.

### Opening a New Tab
- Click the "New Tab" button (looks like a +)
- Or use the keyboard shortcut

### Switching Between Tabs
- Click the tab you want
- Or use keyboard shortcuts (if configured)

### Closing a Tab
- Click the X on the tab
- Or type `exit` in the terminal

**Use case:** Run a dev server in tab 1, watch logs in tab 2, execute commands in tab 3.

---

## Long-Running Processes

Your server runs 24/7, so long-running processes keep going even if you:
- Close your browser
- Lose internet connection
- Switch to a different tab

**Example:**
```bash
# Start a build
npm run build

# Close your laptop
# Go grab coffee
# Come back

# Process is still running!
```

**Pro tip:** Use screen or tmux for managing background processes.

---

## Working with Files

### Quick File Operations

```bash
# Create a file
touch newfile.txt

# Edit with nano
nano config.yaml

# View file contents
cat README.md

# Search in files
grep "error" logs/*.log
```

### Switching to File Browser
Prefer a visual interface? Click "Files" in the sidebar to see the same files in the file browser.

---

## Common Tasks

### Installing Software

```bash
# Update package list
sudo apt update

# Install something
sudo apt install redis-server

# Check if it's running
systemctl status redis
```

### Running a Web Server

```bash
# Node.js
npm start

# Python
python -m http.server 8000

# Your server runs on the cloud
# Access it via your server's IP or domain
```

### Git Operations

```bash
# Clone a repo
git clone https://github.com/user/repo.git

# Make changes
git add .
git commit -m "Update docs"

# Push
git push origin main
```

### Checking System Resources

```bash
# Disk usage
df -h

# Memory usage  
free -h

# CPU usage
top
# (Press 'q' to quit)
```

---

## Pro Tips

### Use Tab Completion
Start typing and press Tab to autocomplete:
```bash
cd /var/lo[Tab]
# Completes to: cd /var/log/
```

### Command History
- Press Up arrow to see previous commands
- Press Down to go forward through history
- Type part of a command and use Up to search history

### Keyboard Shortcuts

**Navigation:**
- `Ctrl+A` - Jump to start of line
- `Ctrl+E` - Jump to end of line
- `Ctrl+U` - Clear from cursor to start
- `Ctrl+K` - Clear from cursor to end

**Control:**
- `Ctrl+C` - Stop current command
- `Ctrl+Z` - Suspend current command
- `Ctrl+D` - Exit/logout
- `Ctrl+L` - Clear screen

### Screen/Tmux for Persistence
Keep processes running even if you disconnect:

```bash
# Install screen
sudo apt install screen

# Start a screen session
screen -S mysession

# Run your process
python long_running_script.py

# Detach: Press Ctrl+A then D

# Close browser, come back later

# Reattach
screen -r mysession
```

---

## Mobile Usage

The terminal works great on mobile:
- Touch to position cursor
- Long-press to paste
- Pinch to zoom text
- Landscape mode recommended

**Tip:** Connect a Bluetooth keyboard for serious mobile coding.

---

## Troubleshooting

### Terminal Won't Connect
1. Check your internet
2. Refresh the page
3. Check if your server is running (green status in top bar)
4. Try a different browser

### Commands Not Working
Make sure you're in the right directory:
```bash
pwd  # Print working directory
ls   # See what's here
```

### Can't Paste
Some browsers block clipboard access. Try:
- Right-click → Paste
- Use the browser's Edit menu
- Check browser permissions

### Terminal Looks Weird
- Try maximizing the terminal
- Adjust browser zoom (Ctrl+0 to reset)
- Switch to a different theme in Settings

---

## Advanced Features

### Custom Shell
Want to use zsh or fish instead of bash?
```bash
# Install zsh
sudo apt install zsh

# Set as default
chsh -s $(which zsh)

# Log out and back in
```

### Customize Your Prompt
Edit `~/.bashrc` (or `~/.zshrc`) to customize your prompt, aliases, etc.

### SSH to Other Servers
Your Genie server can SSH to other servers:
```bash
ssh user@other-server.com
```

---

## Next Steps

- [File Management](file-management.md) - Edit files visually
- [Chat with AI](chat.md) - Get help with terminal commands
- [Terminal Commands Reference](../reference/commands.md) - Common commands

---

**Questions?** [Get support](../troubleshooting/terminal.md)
