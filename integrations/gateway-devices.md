# Gateway Devices

Turn your phone, tablet, or local machine into a Genie gateway. Run commands locally, sync files, and bridge your cloud server with your devices.

---

## What is a Gateway Device?

A **gateway device** is any device you own (phone, laptop, Raspberry Pi) that connects directly to Genie as a bridge.

Think of it like this:
- Your Genie server lives in the cloud
- Your gateway device lives locally (in your pocket, on your desk)
- They talk to each other securely
- You can send commands through the gateway, access local files from Genie, or sync data between them

---

## Why Use a Gateway Device?

### Hybrid Workflows
- Store sensitive data locally (on your device)
- Process heavy tasks in the cloud (on Genie server)
- Move data seamlessly between them

### Mobile Power
- Run commands on your phone
- Access Genie terminal from your tablet
- Use your phone as a remote for your cloud server

### Local File Access
- Edit files locally on your laptop
- Have them instantly available on your Genie server
- Sync goes both ways

### IoT & Automation
- Connect a Raspberry Pi as a gateway
- Automate tasks between your local network and cloud
- Build hybrid cloud-local apps

---

## How It Works

```
┌─────────────────┐
│ Your Phone/     │
│ Laptop/Device   │  (Gateway Device)
│ (Local)         │
└────────┬────────┘
         │
    Secure WebSocket
    Connection (WSS)
         │
┌────────▼────────┐
│ Genie Server    │
│ (Cloud)         │
└─────────────────┘
```

1. You install the Genie Gateway app on your device
2. It connects to your Genie server via secure WebSocket
3. Commands flow bidirectionally
4. Files can sync if configured

---

## Supported Devices

| Device Type | Support | Notes |
|-------------|---------|-------|
| **iPhone/iPad** | ✅ iOS app (beta) | Requires iOS 15+ |
| **Android** | ✅ Android app (beta) | Requires Android 10+ |
| **macOS** | ✅ Desktop app | macOS 11+ |
| **Windows** | ✅ Desktop app | Windows 10+ |
| **Linux** | ✅ CLI tool | Any modern distro |
| **Raspberry Pi** | ✅ CLI tool | Tested on Pi 3B+ and newer |

---

## Setup Guide (Mobile)

### Step 1: Install the App

**iOS:**
- Download from TestFlight: [link provided in Settings → Channels]
- Or install from App Store (coming soon)

**Android:**
- Download APK from [link in Settings → Channels]
- Or install from Google Play (coming soon)

### Step 2: Connect Your Device

1. Open the Genie Gateway app
2. Tap **Connect to Genie Server**
3. You'll see a QR code scanner
4. Go to your Genie web dashboard: **Settings → Channels → Gateway Devices**
5. Click **Add New Gateway Device**
6. A QR code appears
7. Scan it with your phone

Your device is now connected.

### Step 3: Grant Permissions

The app will ask for permissions:
- **Notifications** - Get alerts from your Genie server
- **Storage** - Sync files (optional)
- **Microphone** - Voice commands (optional)

Grant what you're comfortable with. You can change these later in your phone settings.

### Step 4: Test the Connection

Send a test message from the Genie web dashboard:
**Settings → Channels → Gateway Devices → [Your Device] → Send Test Message**

You should get a notification on your phone.

---

## Setup Guide (Desktop/Linux)

### Step 1: Install the CLI

**macOS/Linux:**

```bash
curl -fsSL https://get.genie.deva.me/gateway | bash
```

**Windows:**

Download the installer from **Settings → Channels → Gateway Devices → Download for Windows**

### Step 2: Authenticate

Run:

```bash
genie-gateway auth
```

You'll see a URL. Open it in your browser. It will connect your device to your Genie account.

### Step 3: Start the Gateway

```bash
genie-gateway start
```

The gateway runs in the background. You'll see:
```
✅ Connected to Genie server
🔒 Secure WebSocket established
📡 Gateway device: "MacBook Pro" (ID: gw-abc123)
```

### Step 4: Test the Connection

From your Genie web dashboard, send a test command:
**Settings → Channels → Gateway Devices → [Your Device] → Run Test Command**

You should see output in your local terminal.

---

## What You Can Do

### 1. Run Local Commands from Genie

From your Genie web chat, type:

```
@gateway run ls -la
```

This runs `ls -la` **on your gateway device** (not the cloud server).

### 2. Sync Files

Enable file sync:

**Settings → Channels → Gateway Devices → [Device] → Enable File Sync**

Choose a directory to sync (e.g., `~/Documents/genie-sync`).

Now files in that directory sync automatically to `/gateway-sync/[device-name]/` on your Genie server.

### 3. Access Local Services

If you run a local web server on your gateway device (e.g., http://localhost:3000), you can access it from your Genie server via tunneling:

```bash
genie-gateway tunnel 3000
```

Genie creates a secure tunnel. You'll get a URL like:
`https://gw-abc123.genie.dev/proxy/3000`

Now your cloud server can access your local service.

### 4. Get Notifications

Set up alerts to go to your gateway device:

**Settings → Channels → Gateway Devices → [Device] → Notification Rules**

Examples:
- "Notify me when server CPU > 80%"
- "Alert me when credit balance < $5"
- "Ping me when deployment completes"

---

## Security

### Encryption
- All communication is over **WSS** (WebSocket Secure)
- End-to-end encryption between your device and Genie server
- Tokens are rotated every 24 hours

### Authentication
- Device pairing uses one-time codes (QR or URL)
- Each device gets a unique token
- Revoke access anytime from Settings

### Permissions
- You control what the gateway can do:
  - Read files (yes/no)
  - Write files (yes/no)
  - Execute commands (yes/no)
  - Send notifications (yes/no)

Set these in **Settings → Channels → Gateway Devices → [Device] → Permissions**

---

## Use Cases

### Use Case 1: Developer on the Go
**Setup:** iPhone as gateway + Genie server  
**Workflow:**
- Code on your laptop locally
- Files sync to Genie server
- Run tests on the cloud server (more powerful)
- Get push notifications on your phone when tests pass/fail

### Use Case 2: Raspberry Pi Home Automation
**Setup:** Raspberry Pi as gateway + Genie server  
**Workflow:**
- Pi runs sensors/cameras locally
- Genie server processes data in the cloud
- Pi sends sensor readings to Genie via gateway
- Genie triggers actions based on data

### Use Case 3: Team File Sync
**Setup:** Team laptops as gateways  
**Workflow:**
- Each team member has a gateway device
- Shared directory syncs to Genie server
- Everyone's files stay in sync
- Genie server runs CI/CD on synced files

---

## Troubleshooting

**Problem: Gateway won't connect**  
**Fix:**
1. Check your internet connection
2. Restart the gateway app/service
3. Re-scan the QR code or re-authenticate
4. Check firewall settings (WSS needs outbound port 443)

**Problem: File sync is slow**  
**Fix:**
- Large files? Sync can be slow on slow internet
- Pause sync during heavy work: `genie-gateway pause-sync`
- Resume later: `genie-gateway resume-sync`

**Problem: "Permission denied" errors**  
**Fix:**
- Check permissions in **Settings → Channels → Gateway Devices → [Device] → Permissions**
- Make sure "Execute commands" is enabled for command execution

**Problem: Gateway keeps disconnecting**  
**Fix:**
- Check if your device is going to sleep (disable sleep for the gateway app)
- Check for unstable internet connection
- Update the gateway app to the latest version

---

## Managing Multiple Gateway Devices

You can connect multiple devices:
- Your phone
- Your laptop
- Your Raspberry Pi
- Your tablet

Each device shows up in **Settings → Channels → Gateway Devices** with:
- Device name (customizable)
- Status (online/offline)
- Last seen timestamp
- Permissions

You can:
- **Rename** devices
- **Revoke** access
- **Send test messages**
- **View activity logs**

---

## Advanced: Running Gateway as a Service

### Linux (systemd)

Create a service file:

```bash
sudo nano /etc/systemd/system/genie-gateway.service
```

Add:

```ini
[Unit]
Description=Genie Gateway Service
After=network.target

[Service]
Type=simple
User=yourusername
ExecStart=/usr/local/bin/genie-gateway start
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable genie-gateway
sudo systemctl start genie-gateway
```

### macOS (launchd)

Create a plist file:

```bash
nano ~/Library/LaunchAgents/com.genie.gateway.plist
```

Add:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.genie.gateway</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/genie-gateway</string>
        <string>start</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

Load it:

```bash
launchctl load ~/Library/LaunchAgents/com.genie.gateway.plist
```

---

## What's Next?

- [Connect Telegram →](telegram.md)
- [Connect Discord →](discord.md)
- [Security best practices →](../security/best-practices.md)
- [Get support →](../troubleshooting/support.md)

---

**Your device. Your cloud. Now connected.**
