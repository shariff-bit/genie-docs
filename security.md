# Security Overview

How Genie protects your data, what we do to stay secure, and best practices for keeping your account safe.

---

## How We Secure Your Data

### End-to-End Encryption

**In transit:**
- All connections use **TLS 1.3** (HTTPS/WSS)
- Terminal sessions encrypted with AES-256
- No data sent in plaintext

**At rest:**
- Secrets encrypted with **AES-256-GCM**
- Database encrypted at rest
- Backups encrypted before storage
- Encryption keys rotated every 90 days

**What this means:**
Even if someone intercepts network traffic or gains access to our servers, they can't read your data without the encryption keys (which are stored separately).

---

### Infrastructure Security

**Server isolation:**
- Each user's server runs in an isolated container
- No shared filesystem between users
- Network isolation (your server can't access other users' servers)
- Resource limits prevent one user from affecting others

**Access control:**
- Only you can access your server
- Genie staff cannot read your files or terminal sessions
- Support access requires your explicit permission (and is logged)

**Regular security audits:**
- Quarterly penetration testing by third-party security firms
- Automated vulnerability scanning daily
- Dependency updates applied within 24 hours of critical patches

**SOC 2 Type II Certified:**
We've passed rigorous third-party audits covering:
- Security
- Availability
- Processing integrity
- Confidentiality
- Privacy

---

### Data Privacy

**We collect minimal data:**
- Email address (for login and notifications)
- Username (for display purposes)
- Server usage metrics (for billing and optimization)
- Error logs (for debugging, auto-deleted after 30 days)

**We DO NOT:**
- Read your files or command history
- Analyze your code or projects
- Sell your data to third parties
- Train AI models on your data
- Track your behavior outside of Genie

**Your data stays yours:**
- Download your data anytime (Settings → Backups → Download)
- Delete your account and all data instantly (Settings → Account → Delete)
- Request data export (GDPR compliance)

**Third-party services:**
We use trusted providers:
- **AWS** - Server hosting (SOC 2, ISO 27001 certified)
- **Stripe** - Payment processing (PCI-DSS Level 1 certified)
- **Sentry** - Error monitoring (anonymized crash reports only)

**Privacy policy:** [genie.deva.me/privacy](https://genie.deva.me/privacy)

---

## Authentication Methods

Multiple secure ways to log in—no weak passwords required.

### OAuth (Recommended)

**Log in with:**
- 🔵 Google
- ⚫ GitHub
- 🍎 Apple

**Why OAuth is secure:**
- No password to remember (or forget)
- Two-factor authentication handled by provider (Google/GitHub/Apple)
- Instant revocation (revoke access from provider's settings)
- Phishing-resistant (you're logging into Google/GitHub/Apple, not Genie)

**How it works:**
1. Click "Log in with Google"
2. Redirected to Google login
3. Authorize Genie to access your email and profile
4. Redirected back to Genie, logged in

**Permissions we request:**
- Email address (required for account identification)
- Profile name and picture (optional, for display)
- **We do NOT request:** File access, contacts, calendar, or other sensitive permissions

---

### Passkeys (Most Secure)

**What are passkeys?**
Modern authentication using biometrics (Face ID, Touch ID) or security keys (YubiKey).

**Why passkeys are better:**
- ✅ **Phishing-proof** - Works only on genie.deva.me, can't be tricked
- ✅ **No passwords** - Nothing to steal or guess
- ✅ **Hardware-backed** - Keys stored in secure chip (Secure Enclave/TPM)
- ✅ **Easy** - Just touch your fingerprint or face
- ✅ **Cross-device** - iCloud Keychain / Google Password Manager syncs across devices

**How to set up:**
1. Settings → Security → **Passkeys**
2. Click **Add passkey**
3. Your device prompts: "Save passkey for genie.deva.me?"
4. Confirm with Face ID / Touch ID / security key

**Next login:**
Click **Log in with passkey** → Touch Face ID → Logged in (2 seconds!)

**Supported devices:**
- iPhone/iPad (iOS 16+)
- Mac (macOS Ventura+)
- Android (Android 9+)
- Windows (Windows 10+ with Windows Hello)
- Security keys (YubiKey, Titan, etc.)

---

### Two-Factor Authentication (2FA)

**Extra layer of security.**

Even if someone steals your password, they can't log in without your phone.

**Enable 2FA:**
1. Settings → Security → **Two-Factor Authentication**
2. Scan QR code with authenticator app:
   - Google Authenticator
   - Authy
   - 1Password
   - Any TOTP app
3. Enter 6-digit code to confirm
4. **Save backup codes** (print or store securely)

**Next login:**
1. Enter email and password
2. Enter 6-digit code from app
3. Logged in

**Lost your phone?**
Use one of your backup codes (one-time use). Then disable 2FA and set it up again with your new device.

---

### Session Management

**Active sessions:**
Settings → Security → **Active Sessions**

See all devices logged in:
- **Current session** (this device)
- MacBook Pro - San Francisco, CA - Last active: 2 minutes ago
- iPhone - San Francisco, CA - Last active: 3 hours ago
- Unknown device - New York, NY - Last active: 2 days ago ⚠️

**Revoke suspicious sessions:**
Click **Revoke** next to any session → That device is immediately logged out

**Session expiration:**
- Web sessions: 30 days of inactivity
- Mobile apps: 90 days of inactivity
- API tokens: Never expire (but can be manually revoked)

**Force logout everywhere:**
Settings → Security → **Log out all sessions**  
(Useful if you suspect your account is compromised)

---

## Best Practices for Users

### ✅ Do This:

**Use strong authentication:**
- ✅ Enable passkeys (most secure)
- ✅ Use OAuth with 2FA-enabled providers (Google, GitHub with 2FA)
- ✅ Enable Genie's 2FA as backup

**Protect your secrets:**
- ✅ Store API keys in **Settings → Secrets** (encrypted)
- ✅ Use `.env` files (add to `.gitignore`)
- ✅ Never hardcode passwords in code
- ✅ Rotate API keys every 90 days

**Keep software updated:**
- ✅ Run `sudo apt update && sudo apt upgrade` monthly
- ✅ Update your app dependencies regularly
- ✅ Monitor security advisories for your tech stack

**Monitor your account:**
- ✅ Review active sessions monthly
- ✅ Check credit usage for anomalies
- ✅ Enable Telegram/Discord notifications for alerts

**Backup regularly:**
- ✅ Enable automatic backups (Pro)
- ✅ Download important backups to local storage
- ✅ Test restore process occasionally

---

### ❌ Don't Do This:

**Weak authentication:**
- ❌ Don't share your password with anyone (even teammates)
- ❌ Don't use the same password across multiple services
- ❌ Don't disable 2FA "because it's annoying"

**Exposing secrets:**
- ❌ Don't commit `.env` files to Git (even private repos)
- ❌ Don't share API keys in chat or email
- ❌ Don't log secrets to console/files
- ❌ Don't use `API_KEY=secret node app.js` (shows in process list)

**Risky practices:**
- ❌ Don't run untrusted scripts with `sudo`
- ❌ Don't `chmod 777` everything
- ❌ Don't disable firewall
- ❌ Don't expose admin panels to the internet without auth

**Ignoring warnings:**
- ❌ Don't ignore "unusual login" emails
- ❌ Don't dismiss security alerts
- ❌ Don't skip backups "just this once"

---

## What to Do If Compromised

**Suspect your account was hacked? Act fast:**

### Immediate Actions (Do This First):

1. **Change your password immediately**
   - Settings → Account → **Change password**
   - Use a strong, unique password

2. **Revoke all sessions**
   - Settings → Security → **Log out all sessions**
   - Forces logout on all devices

3. **Check for unauthorized access**
   - Review active sessions (look for unknown locations/devices)
   - Check credit usage (unusual spikes?)
   - Review terminal history: `history | grep sudo`
   - Check created files: `find ~ -mtime -1` (files modified today)

4. **Rotate all secrets**
   - Settings → Secrets → Regenerate all API keys
   - Update `.env` files with new keys
   - Change database passwords

5. **Enable 2FA if not already enabled**
   - Settings → Security → **Enable 2FA**

---

### Investigate Damage:

**Check what was accessed:**
```bash
# View recent command history
history

# Check modified files (last 7 days)
find ~ -type f -mtime -7

# Check new SSH keys added
cat ~/.ssh/authorized_keys

# Check cron jobs
crontab -l

# Check active processes
ps aux

# Check network connections
netstat -tulpn
```

**Look for backdoors:**
```bash
# Unauthorized users
cat /etc/passwd | grep -E "/bin/bash|/bin/sh"

# New sudo users
grep -E "^(sudo|admin|wheel)" /etc/group

# Suspicious services
systemctl list-units --type=service --state=running
```

---

### Contact Support:

**Email: security@genie.deva.me**

Include:
- Your account email
- When you first noticed the issue
- What suspicious activity you found
- Steps you've already taken

We'll respond within **1 hour** for security incidents.

**We can help:**
- Review access logs
- Restore from clean backup
- Provide forensic data (if needed)
- Temporarily suspend account to prevent further damage

---

## Compliance & Certifications

**SOC 2 Type II**  
Independent audit of security, availability, processing integrity, confidentiality, and privacy controls.

**GDPR Compliant**  
European data protection regulations:
- Right to access your data
- Right to delete your data
- Right to data portability
- Right to be forgotten

**CCPA Compliant**  
California Consumer Privacy Act:
- Transparency about data collection
- Right to opt out of data selling (we don't sell data)
- Right to delete your data

**PCI-DSS Compliant**  
Payment card data security (via Stripe):
- No credit card data stored on our servers
- All payment processing through Stripe (Level 1 PCI-DSS certified)

**HIPAA-Ready**  
For healthcare customers (Enterprise only):
- Business Associate Agreement (BAA) available
- Additional encryption and audit logging
- Access controls and data segregation

---

## Security Bug Bounty

**Found a security vulnerability? We want to hear about it.**

**In scope:**
- genie.deva.me web application
- API endpoints
- Mobile apps (iOS, Android)
- Authentication flows
- Data leaks or exposure

**Out of scope:**
- Social engineering attacks
- DDoS attacks
- Physical attacks
- Vulnerabilities in third-party services (report to them directly)

**How to report:**
Email: **security@genie.deva.me**

Include:
- Description of vulnerability
- Steps to reproduce
- Potential impact
- Your name (for credit) or "Anonymous"

**Rewards:**
- Critical: $500 - $2,000
- High: $200 - $500
- Medium: $50 - $200
- Low: Recognition in Hall of Fame

**Our promise:**
- We'll respond within 24 hours
- We'll fix critical issues within 7 days
- We won't take legal action against good-faith security researchers
- We'll credit you publicly (if you want)

---

## Transparency Reports

**We publish quarterly transparency reports:**

- Number of data requests received (from law enforcement)
- Number of requests we complied with
- Number of accounts affected
- Types of data requested

**View reports:** [genie.deva.me/transparency](https://genie.deva.me/transparency)

**Our policy:**
- We require valid legal process (subpoena, court order, warrant)
- We notify affected users (unless legally prohibited)
- We challenge overbroad or improper requests
- We never provide data without legal requirement

---

## What's Next?

- **[Account & Security Settings](settings/account-security.md)** - Configure your security preferences
- **[Secrets Management](settings/secrets.md)** - Store API keys securely
- **[Troubleshooting](troubleshooting.md)** - Fix common issues
- **[Privacy Policy](https://genie.deva.me/privacy)** - Full privacy policy

---

**Questions about security?** Email security@genie.deva.me or check [Getting Support](support.md).
