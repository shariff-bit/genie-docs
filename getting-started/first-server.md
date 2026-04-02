# Setting Up Your First Server

Your first server is automatically created when you sign up. But let's make it yours.

---

## What You Get By Default

When you log in for the first time, Genie gives you:

**Default Server Name:** "My Genie Server"  
**Specs:** Based on your plan (Go/Plus/Pro)  
**Location:** Closest data center to you  
**OS:** Ubuntu (latest LTS version)  
**Workspace:** `~/workspace` directory (your home base)

Everything is ready to go. No installation, no config files, no SSH keys. Just start typing.

---

## Rename Your Server

"My Genie Server" is boring. Let's give it a real name.

### Step 1: Go to Settings
Click **Settings** in the sidebar.

### Step 2: Select "Server" Tab
Find the **Server** tab in the settings menu.

### Step 3: Change the Name
Look for **Server Name** field. Replace "My Genie Server" with something meaningful:
- "Production"
- "Dev Environment"
- "Personal Projects"
- "Work Server"

### Step 4: Save
Click **Save Changes**. Your server name updates immediately in the dashboard header.

---

## Explore Your Workspace

Your server has a workspace directory where all your files live. Let's check it out.

### Option 1: Use the Terminal

1. Click **Terminal** on the dashboard
2. Type: `pwd`  
   You'll see something like: `/home/ubuntu/workspace`
3. Type: `ls -la`  
   Lists all files (probably empty on first run)

### Option 2: Use the File Browser

1. Click **Files** in the sidebar
2. You'll see your workspace directory
3. It might have a few default files like `README.md` or `.bashrc`

---

## Create Your First File

Let's make something.

### Via Terminal:

```bash
cd ~/workspace
echo "Hello from Genie!" > hello.txt
cat hello.txt
```

You should see: `Hello from Genie!`

### Via File Browser:

1. Click **Files** in the sidebar
2. Click the **File** button (top-right)
3. Name it: `hello.txt`
4. Click into the file
5. Type: "Hello from Genie!"
6. Press **Ctrl+S** or **Cmd+S** to save

---

## Create Your First Folder

Organize your workspace.

### Via Terminal:

```bash
mkdir ~/workspace/projects
cd projects
```

### Via File Browser:

1. Click **Files** in the sidebar
2. Click the **Folder** button
3. Name it: `projects`
4. Double-click to open it

---

## Install Your First Tool

Want to install something? Your server is a full Ubuntu environment. Use `apt` like normal.

### Example: Install Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version
```

### Example: Install Python Packages

```bash
pip3 install requests flask
python3 --version
```

### Example: Install Docker

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
docker --version
```

You have sudo access. Install whatever you need.

---

## Upload Files to Your Server

Got existing projects? Upload them.

### Option 1: Via File Browser

1. Go to **Files**
2. Navigate to your target directory
3. Click **Upload** button
4. Select files or drag-and-drop

### Option 2: Via Git

```bash
cd ~/workspace
git clone https://github.com/yourusername/yourproject.git
cd yourproject
```

### Option 3: Via SCP (From Your Local Machine)

If you have SSH access configured:

```bash
scp -r ./local-project user@your-genie-server.com:~/workspace/
```

_(Note: You'll need to set up SSH keys first - see [Advanced Settings](../settings/advanced.md))_

---

## Run Your First Command

Let's do something real.

### Example: Run a Web Server

```bash
cd ~/workspace
python3 -m http.server 8000
```

Now you have a web server running on port 8000.

### Example: Run a Node.js Script

```bash
cd ~/workspace
echo 'console.log("Hello from Genie!");' > app.js
node app.js
```

### Example: Check System Info

```bash
uname -a
df -h
free -m
top
```

---

## Set Up Your Environment

Make your server feel like home.

### Install Your Favorite Shell

Prefer Zsh?

```bash
sudo apt install zsh
chsh -s $(which zsh)
```

Log out and back in. Zsh is now your default shell.

### Add Aliases

Edit `~/.bashrc` (or `~/.zshrc`):

```bash
nano ~/.bashrc
```

Add your aliases:

```bash
alias gs='git status'
alias ll='ls -lah'
alias serve='python3 -m http.server'
```

Save and reload:

```bash
source ~/.bashrc
```

### Set Up Git

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## What About Server Specs?

Your server specs depend on your plan:

| Plan | RAM | CPU | Disk |
|------|-----|-----|------|
| Go   | 2GB | 2 vCPU | 60GB |
| Plus | 4GB | 2 vCPU | 80GB |
| Pro  | 8GB | 2 vCPU | 160GB |

Need more power? Upgrade your plan in **Settings → Billing**.

---

## Managing Multiple Servers

Once you're comfortable with your first server, you can add more.

### Why Multiple Servers?

- **Separate environments** - Production vs Dev vs Staging
- **Different projects** - Client A vs Client B
- **Team collaboration** - Each team member gets their own server

### How to Add Another Server

1. Go to **Settings → Server**
2. Click **Add New Server**
3. Name it (e.g., "Production Server")
4. Choose specs (based on your plan)
5. Click **Create**

Switch between servers using the **Server Selector** dropdown in the header.

[Learn more about multi-server management →](../guides/multiple-servers.md)

---

## Server Maintenance

Your server is always-on. Here's how to keep it healthy.

### Check Disk Space

```bash
df -h
```

If you're running low, clean up:

```bash
sudo apt-get autoremove
sudo apt-get clean
```

### Check Memory Usage

```bash
free -m
```

### Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Restart Your Server

If something's acting weird, restart:

**Settings → Server → Restart Server**

_(Your files are safe. This just reboots the instance.)_

---

## Backup Your Work

Don't lose your stuff.

### Option 1: Git (Recommended)

Commit your code to GitHub/GitLab:

```bash
cd ~/workspace/yourproject
git add .
git commit -m "Save my work"
git push origin main
```

### Option 2: Genie Backups

Enable automatic backups:

**Settings → Backups → Enable Automatic Backups**

[Learn more about backups →](../settings/backups.md)

---

## Troubleshooting

**Problem: "Permission denied" errors**  
**Fix:** Use `sudo` for system-level commands:  
```bash
sudo apt install something
```

**Problem: Out of disk space**  
**Fix:** Clean up old packages:  
```bash
sudo apt-get autoremove
sudo apt-get clean
```

Or upgrade your plan for more disk space.

**Problem: Server is slow**  
**Fix:** Check what's running:  
```bash
htop
```

Kill heavy processes or upgrade your plan for more RAM/CPU.

---

## What's Next?

- [Deploy your first project →](../guides/deploy-project.md)
- [Connect Telegram to Genie →](../guides/telegram-bot.md)
- [Learn about backups →](../settings/backups.md)
- [Manage multiple servers →](../guides/multiple-servers.md)

---

**Your server is ready. Time to build.**
