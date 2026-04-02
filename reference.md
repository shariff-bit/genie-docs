# Quick Reference Guide

Everything you need at a glance: keyboard shortcuts, terminal commands, terminology, and quick links.

---

## Keyboard Shortcuts

### Global Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘ + K` (Mac) / `Ctrl + K` (Win) | Open command palette |
| `⌘ + Enter` | Send message in chat |
| `Ctrl + `` | Toggle terminal |
| `⌘ + ,` | Open settings |
| `⌘ + Shift + F` | Search files |
| `Esc` | Close modal / Cancel action |

---

### Terminal Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + C` | Kill current process |
| `Ctrl + D` | Exit / Logout |
| `Ctrl + L` | Clear screen |
| `Ctrl + A` | Move cursor to start of line |
| `Ctrl + E` | Move cursor to end of line |
| `Ctrl + U` | Delete line before cursor |
| `Ctrl + K` | Delete line after cursor |
| `Ctrl + W` | Delete word before cursor |
| `Ctrl + R` | Reverse search command history |
| `Ctrl + Z` | Suspend current process (background) |
| `Tab` | Auto-complete file/command names |
| `↑` / `↓` | Navigate command history |
| `⌘ + C` (Mac) / `Ctrl + Shift + C` (Win) | Copy selected text |
| `⌘ + V` (Mac) / `Ctrl + Shift + V` (Win) | Paste text |

**Selecting text:**
- `Shift + Drag` to select text
- Double-click to select word
- Triple-click to select line

---

### File Browser Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘ + N` | Create new file |
| `⌘ + Shift + N` | Create new folder |
| `⌘ + O` | Open selected file |
| `Delete` or `Backspace` | Delete selected file/folder |
| `⌘ + D` | Download selected file |
| `⌘ + U` | Upload files |
| `Enter` | Rename file/folder |
| `Space` | Preview file (quick look) |
| `⌘ + A` | Select all items |
| `⌘ + Click` | Select multiple items |
| `Shift + Click` | Select range of items |

---

### Code Editor Shortcuts (CodeMirror)

| Shortcut | Action |
|----------|--------|
| `⌘ + S` | Save file |
| `⌘ + F` | Find in file |
| `⌘ + G` | Find next |
| `⌘ + Shift + G` | Find previous |
| `⌘ + H` | Find and replace |
| `⌘ + /` | Toggle line comment |
| `⌘ + ]` | Indent line |
| `⌘ + [` | Outdent line |
| `Tab` | Indent selection |
| `Shift + Tab` | Outdent selection |
| `⌘ + D` | Select next occurrence |
| `⌘ + U` | Undo selection |
| `⌘ + Z` | Undo |
| `⌘ + Shift + Z` | Redo |
| `Alt + ↑` / `Alt + ↓` | Move line up/down |
| `⌘ + Alt + ↑` / `⌘ + Alt + ↓` | Duplicate line up/down |

---

## Common Terminal Commands

### Navigation

```bash
pwd                  # Print working directory
ls                   # List files
ls -la               # List all files (including hidden) with details
cd /path/to/dir      # Change directory
cd ..                # Go up one directory
cd ~                 # Go to home directory
cd -                 # Go to previous directory
```

### File Operations

```bash
cat file.txt         # Display file contents
less file.txt        # View file (paginated, use q to quit)
head file.txt        # Show first 10 lines
tail file.txt        # Show last 10 lines
tail -f file.log     # Follow file (live updates)

touch newfile.txt    # Create empty file
mkdir myfolder       # Create directory
mkdir -p a/b/c       # Create nested directories

cp file.txt copy.txt        # Copy file
cp -r folder/ copy/         # Copy directory (recursive)
mv oldname.txt newname.txt  # Rename file
mv file.txt /path/to/       # Move file
rm file.txt                 # Delete file
rm -rf folder/              # Delete directory (force, recursive)
```

### Search & Find

```bash
grep "error" file.log       # Search for "error" in file
grep -r "TODO" .            # Search recursively in current directory
grep -i "warning" file.log  # Case-insensitive search

find . -name "*.js"         # Find all .js files
find . -type f -mtime -7    # Find files modified in last 7 days
find . -size +10M           # Find files larger than 10MB
```

### Process Management

```bash
ps aux                      # List all running processes
ps aux | grep node          # Find Node.js processes
top                         # Interactive process viewer (press q to quit)
htop                        # Better process viewer (if installed)

kill 1234                   # Kill process with PID 1234
kill -9 1234                # Force kill process
killall node                # Kill all Node.js processes

bg                          # Resume suspended process in background
fg                          # Bring background process to foreground
jobs                        # List background jobs
```

### System Information

```bash
uptime                      # How long system has been running
df -h                       # Disk space usage (human-readable)
du -sh *                    # Size of each item in current directory
free -h                     # Memory usage
uname -a                    # System information
lsb_release -a              # Ubuntu version info
whoami                      # Current username
hostname                    # Server hostname
```

### Network

```bash
curl https://example.com    # Fetch URL
wget https://file.com/x.zip # Download file
ping google.com             # Test connectivity
netstat -tulpn              # Show listening ports
ss -tulpn                   # Show listening ports (modern)
ifconfig                    # Network interface configuration
ip addr                     # Show IP addresses
```

### Package Management (Ubuntu)

```bash
sudo apt update             # Update package lists
sudo apt upgrade            # Upgrade installed packages
sudo apt install package    # Install package
sudo apt remove package     # Remove package
sudo apt search keyword     # Search for package
```

### Git Commands

```bash
git clone https://...       # Clone repository
git status                  # Check status
git add .                   # Stage all changes
git commit -m "message"     # Commit with message
git push origin main        # Push to remote
git pull origin main        # Pull from remote
git log                     # View commit history
git diff                    # Show changes
git branch                  # List branches
git checkout -b newbranch   # Create and switch to branch
```

### Permissions

```bash
chmod +x script.sh          # Make file executable
chmod 644 file.txt          # Set read/write for owner, read for others
chmod 755 folder/           # Set rwx for owner, rx for others
chown user:group file.txt   # Change owner and group
```

---

## Glossary of Terms

### Credits

**Credit** - Virtual currency used to pay for AI interactions and server compute time. 1 credit ≈ $0.01 USD.

**Daily Allowance** - Maximum credits you can spend per day. Resets at midnight UTC. Prevents surprise bills.

**Credit Balance** - Total credits available in your account. Used when daily allowance runs out.

**Promotional Credits** - Free credits given during signup or promotions. Expire after 90 days.

### Modes

**Vibe Mode** - Simplified interface with AI chat focus. Best for beginners and casual use.

**Pro Mode** - Full-featured interface with terminal, file browser, and advanced settings. For power users.

### Server Terms

**Server** - Your virtual machine in the cloud. Runs Ubuntu 22.04 LTS.

**Terminal** - Web-based command-line interface to your server. Uses xterm.js.

**Workspace** - Your home directory on the server (`/home/ubuntu/` or `/home/yourusername/`).

**Gateway** - WebSocket connection protocol between your browser and server. Enables real-time terminal.

**Multi-Server** - Pro feature allowing multiple isolated servers per account.

### Plans

**Go Plan** - Entry-level plan: 1GB RAM, 1 vCPU, 20GB disk, $0.10/day allowance.

**Plus Plan** - Mid-tier plan: 2GB RAM, 2 vCPUs, 50GB disk, $0.25/day allowance.

**Pro Plan** - Advanced plan: 4GB RAM, 4 vCPUs, 100GB disk, $0.50/day allowance. Includes multi-server, backups, SSH.

**Enterprise Plan** - Custom plan for teams: unlimited servers, custom resources, priority support.

### Features

**AI Chat** - Natural language interface to your server. Ask questions, run commands, get help.

**File Browser** - Web-based file manager with upload/download/edit capabilities.

**Secrets** - Encrypted storage for API keys, passwords, and sensitive environment variables.

**Backups** - Automatic or manual snapshots of your server filesystem.

**Channels** - External messaging integrations: Telegram, Discord, WhatsApp (coming soon).

**Gateway Devices** - Mobile devices (phones, tablets) connected to your Genie account.

### Technical

**SSH** - Secure Shell protocol for remote server access. Pro feature in Genie.

**Cron** - Time-based job scheduler for running commands at specific intervals.

**Environment Variables** - Configuration values stored as `KEY=value` pairs, accessible via `process.env` or `$KEY`.

**Webhook** - HTTP endpoint that triggers actions when called. Used for automation and integrations.

**API Token** - Authentication credential for programmatic access to Genie API.

### Authentication

**OAuth** - Login method using Google, GitHub, or Apple accounts. No password needed.

**2FA** - Two-Factor Authentication. Adds security code requirement during login.

**Passkey** - Modern authentication using Face ID, Touch ID, or security keys. More secure than passwords.

**Session** - Active logged-in period. Expires after 30 days of inactivity.

---

## Quick Links

### Getting Started
- [Create Account](getting-started/creating-account.md)
- [Choose Plan](getting-started/choosing-plan.md)
- [First Login](getting-started/first-login.md)
- [Quick Tour](getting-started/quick-tour.md)

### Core Features
- [Terminal](features/terminal.md)
- [File Management](features/file-management.md)
- [Chat Interface](features/chat.md)
- [Dashboard](features/dashboard.md)

### Settings
- [AI Settings](settings/ai-settings.md)
- [Channels (Telegram/Discord)](settings/channels.md)
- [Server Settings](settings/server.md)
- [Backups](settings/backups.md)
- [Secrets](settings/secrets.md)
- [Account & Security](settings/account-security.md)

### Credits & Billing
- [How Credits Work](credits/how-credits-work.md)
- [Subscription Plans](credits/plans.md)
- [Manage Your Plan](credits/manage-plan.md)

### Integrations
- [Telegram](integrations/telegram.md)
- [Discord](integrations/discord.md)
- [Gateway Devices](integrations/gateway-devices.md)

### Guides
- [Deploy Project](guides/deploy-project.md)
- [Telegram Setup](guides/telegram-setup.md)
- [Advanced Usage](guides/advanced-usage.md)

### Help
- [Troubleshooting](troubleshooting.md)
- [Get Support](support.md)
- [Security](security.md)

---

## Tips & Tricks

### 🚀 Speed Up Common Tasks

**Use command palette** (`⌘+K`):
```
Type "new file" → Create file instantly
Type "deploy" → Jump to deployment guide
Type "credits" → Open credits page
```

**Terminal aliases** (add to `~/.bashrc`):
```bash
alias ll='ls -la'
alias gs='git status'
alias gp='git pull'
alias logs='tail -f /var/log/syslog'
alias deploy='cd ~/my-app && git pull && npm install && pm2 restart all'
```

**Chat shortcuts:**
Instead of opening terminal, just ask:
```
"Show me running processes"
"What's my disk usage?"
"Restart nginx"
```

### 💡 Pro Tips

1. **Use multiple terminals** (Pro Mode): `Ctrl+`` multiple times opens new tabs
2. **Edit files in browser**: Click any text file → Opens in CodeMirror editor
3. **Upload via drag-and-drop**: Drag files into File Browser
4. **Telegram notifications**: Never miss server alerts
5. **Custom rules**: Automate repetitive tasks with AI rules
6. **Backups before experiments**: One-click restore if things break

### 🔒 Security Tips

- Enable 2FA in **Settings → Security**
- Use **Secrets** for API keys (never hardcode in files)
- Regularly review **Active Sessions** and revoke old ones
- Set strong custom rules to prevent accidental destructive commands
- Use SSH keys instead of passwords for remote access

---

**Quick reference saved!** Bookmark this page for instant access.

**Still need help?** Check [Troubleshooting](troubleshooting.md) or [Contact Support](support.md).
