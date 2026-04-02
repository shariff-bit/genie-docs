# Deploy Your First Project

Get your app live in 15 minutes. No Docker, no YAML, just code.

---

## What You'll Need

- ✅ A Genie account (any plan)
- ✅ Your code (GitHub repo, local files, or zip)
- ✅ 15 minutes

---

## Quick Deploy (5 Steps)

### Step 1: Get Your Code on the Server

**Option A: Clone from GitHub**

```bash
cd ~/workspace
git clone https://github.com/yourusername/yourproject.git
cd yourproject
```

**Option B: Upload via File Manager**

1. Zip your project locally
2. Files → Upload
3. Upload the zip
4. Terminal: `unzip yourproject.zip`

**Option C: Create from Scratch**

```bash
cd ~/workspace
mkdir myproject
cd myproject
# Start coding!
```

---

### Step 2: Install Dependencies

**Node.js:**
```bash
npm install
# or
yarn install
```

**Python:**
```bash
pip3 install -r requirements.txt
# or
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Ruby:**
```bash
bundle install
```

**Go:**
```bash
go mod download
```

---

### Step 3: Configure Environment Variables

**Store secrets securely:**

Settings → Secrets → Add Secret

**Example:**
- Name: `DATABASE_URL`
- Value: `postgresql://user:pass@host/db`

**Access in your code:**
```bash
echo $DATABASE_URL
```

Your app automatically sees all Genie Secrets as environment variables.

---

### Step 4: Run Your App

**Node.js:**
```bash
npm start
# or
node server.js
```

**Python:**
```bash
python3 app.py
# or
gunicorn app:app
```

**Ruby:**
```bash
rails server
# or
bundle exec puma
```

**Go:**
```bash
go run main.go
```

---

### Step 5: Access Your App

**Find your public URL:**
```bash
echo "https://$(hostname).genie.deva.me"
```

**Example:** `https://my-server-abc123.genie.deva.me`

**Open in browser.** Your app is live!

---

## Framework-Specific Guides

### Node.js / Express

**1. Install Node.js (if not already):**
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**2. Clone your repo:**
```bash
git clone https://github.com/yourusername/express-app.git
cd express-app
npm install
```

**3. Start the server:**
```bash
PORT=8080 node server.js
```

**4. Make it accessible:**
Your Express app should listen on `0.0.0.0`:
```javascript
app.listen(8080, '0.0.0.0', () => {
  console.log('Server running on port 8080');
});
```

**5. Access:** `https://your-server.genie.deva.me:8080`

---

### Python / Django

**1. Install Python 3:**
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

**2. Clone and set up:**
```bash
git clone https://github.com/yourusername/django-app.git
cd django-app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**3. Run migrations:**
```bash
python manage.py migrate
```

**4. Create superuser (optional):**
```bash
python manage.py createsuperuser
```

**5. Run server:**
```bash
python manage.py runserver 0.0.0.0:8000
```

**6. Access:** `https://your-server.genie.deva.me:8000`

---

### Python / Flask

**1. Set up:**
```bash
git clone https://github.com/yourusername/flask-app.git
cd flask-app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**2. Run with Gunicorn (production):**
```bash
gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

**3. Access:** `https://your-server.genie.deva.me:8000`

---

### Ruby on Rails

**1. Install Ruby (if needed):**
```bash
sudo apt install ruby-full
gem install bundler
```

**2. Clone and set up:**
```bash
git clone https://github.com/yourusername/rails-app.git
cd rails-app
bundle install
```

**3. Set up database:**
```bash
rails db:create
rails db:migrate
```

**4. Run server:**
```bash
rails server -b 0.0.0.0 -p 3000
```

**5. Access:** `https://your-server.genie.deva.me:3000`

---

### Next.js

**1. Clone:**
```bash
git clone https://github.com/yourusername/nextjs-app.git
cd nextjs-app
npm install
```

**2. Build:**
```bash
npm run build
```

**3. Start:**
```bash
npm start
```

**4. Access:** `https://your-server.genie.deva.me:3000`

---

### Static Sites (HTML/CSS/JS)

**1. Upload your files:**
```bash
cd ~/workspace
mkdir mysite
cd mysite
# Upload index.html, style.css, etc via File Manager
```

**2. Serve with Python:**
```bash
python3 -m http.server 8080
```

**3. Access:** `https://your-server.genie.deva.me:8080`

**Better: Use nginx:**
```bash
sudo apt install nginx
sudo cp -r ~/workspace/mysite/* /var/www/html/
sudo systemctl restart nginx
```

**Access:** `https://your-server.genie.deva.me` (port 80)

---

## Keep Your App Running

### Option 1: `screen` (Quick)

```bash
screen -S myapp
npm start
# Press Ctrl+A then D to detach
```

**Reattach later:**
```bash
screen -r myapp
```

---

### Option 2: `pm2` (Better for Node.js)

**Install:**
```bash
npm install -g pm2
```

**Start app:**
```bash
pm2 start server.js --name myapp
```

**Auto-restart on reboot:**
```bash
pm2 startup
pm2 save
```

**Monitor:**
```bash
pm2 status
pm2 logs myapp
```

---

### Option 3: `systemd` (Production)

**Create service file:**
```bash
sudo nano /etc/systemd/system/myapp.service
```

**Add:**
```ini
[Unit]
Description=My App
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/workspace/myapp
ExecStart=/usr/bin/node server.js
Restart=always

[Install]
WantedBy=multi-user.target
```

**Enable and start:**
```bash
sudo systemctl enable myapp
sudo systemctl start myapp
```

**Check status:**
```bash
sudo systemctl status myapp
```

---

## Set Up a Database

### PostgreSQL

**Install:**
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

**Create database:**
```bash
sudo -u postgres psql
CREATE DATABASE myapp;
CREATE USER myuser WITH PASSWORD 'mypassword';
GRANT ALL PRIVILEGES ON DATABASE myapp TO myuser;
\q
```

**Connect from your app:**
```bash
DATABASE_URL=postgresql://myuser:mypassword@localhost/myapp
```

**Store in Secrets:**
Settings → Secrets → Add Secret (`DATABASE_URL`)

---

### Redis (for caching, queues)

**Install:**
```bash
sudo apt install redis-server
```

**Start:**
```bash
sudo systemctl start redis
```

**Test:**
```bash
redis-cli ping
# Should return: PONG
```

---

## Expose Your App to the Internet

**Default:** Apps on non-standard ports aren't publicly accessible.

**Solutions:**

### Option 1: Reverse Proxy (nginx)

**Install nginx:**
```bash
sudo apt install nginx
```

**Configure:**
```bash
sudo nano /etc/nginx/sites-available/myapp
```

**Add:**
```nginx
server {
    listen 80;
    server_name your-server.genie.deva.me;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Enable:**
```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

**Now:** `https://your-server.genie.deva.me` → your app on port 8080

---

### Option 2: Port Forwarding (Quick Test)

**For quick testing only:**
```bash
ssh -L 8080:localhost:8080 ubuntu@your-server.genie.deva.me
```

**Then access:** `http://localhost:8080` on your local machine

---

## Continuous Deployment

### GitHub Actions Example

**`.github/workflows/deploy.yml`:**
```yaml
name: Deploy to Genie

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@master
        with:
          host: your-server.genie.deva.me
          username: ubuntu
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd ~/workspace/myapp
            git pull origin main
            npm install
            pm2 restart myapp
```

**Add SSH key to GitHub:**
1. Generate key: `ssh-keygen -t ed25519`
2. Add public key to Genie (Settings → Advanced → SSH)
3. Add private key to GitHub Secrets

---

## Troubleshooting

### App won't start

**Check logs:**
```bash
# For pm2
pm2 logs myapp

# For systemd
sudo journalctl -u myapp -f

# Generic
tail -f ~/workspace/myapp/logs/error.log
```

**Common issues:**
- Wrong port (use 0.0.0.0, not 127.0.0.1)
- Missing environment variables
- Dependencies not installed

---

### Can't access app

**Check if it's running:**
```bash
curl http://localhost:8080
```

**If that works but public URL doesn't:**
- Set up nginx reverse proxy
- Check firewall: `sudo ufw status`
- Verify app listens on `0.0.0.0`, not `localhost`

---

### Out of memory

**Check usage:**
```bash
free -m
```

**Solutions:**
- Reduce workers/threads
- Upgrade plan (more RAM)
- Add swap: `sudo fallocate -l 2G /swapfile`

---

## Best Practices

### ✅ Use Environment Variables

**Never hardcode:**
```javascript
// ❌ Bad
const apiKey = "sk-abc123...";

// ✅ Good
const apiKey = process.env.API_KEY;
```

### ✅ Use a Process Manager

**pm2, systemd, or supervisor** - Don't rely on `screen`

### ✅ Set Up Logging

```javascript
// Log to file
const fs = require('fs');
const logStream = fs.createWriteStream('app.log', { flags: 'a' });
console.log = msg => logStream.write(msg + '\n');
```

### ✅ Enable Auto-Restart

```bash
pm2 startup
pm2 save
```

### ✅ Use Git

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/user/repo.git
git push -u origin main
```

**Deploy updates:**
```bash
git pull origin main
pm2 restart myapp
```

---

## What's Next?

- [Connect Telegram Bot →](telegram-setup.md)
- [Set Up Backups →](../settings/backups.md)
- [Advanced Usage →](advanced-usage.md)
- [Custom Domains →](../settings/advanced.md)

---

**Your app is live! Now keep building.** 🚀
