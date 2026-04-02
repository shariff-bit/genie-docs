# Account & Security

Protect your Genie account and keep your data safe.

---

## Profile Settings

### Your Display Name
**Path:** Settings → Accounts → Profile

This is the name Genie uses to address you in chat.

**Default:** Based on your OAuth account name  
**Example:** "Sarah" instead of "sarah.johnson.dev@gmail.com"

**Change it:**
1. Go to Settings → Accounts → Profile
2. Update "Display Name"
3. Click Save

### Your Email
**Path:** Settings → Accounts → Profile

This is your login email and where Genie sends notifications.

**Can't change primary email?** Some OAuth providers lock this. If you need to change it:
1. Add a new linked account (see below)
2. Make it primary
3. Remove the old one

---

## Linked Accounts (OAuth)

Genie supports multiple login methods. You can link:
- **Google**
- **GitHub**
- **Apple**
- **Passkeys** (WebAuthn)

**Path:** Settings → Accounts → Linked Accounts

### Why Link Multiple Accounts?

**Backup login method:**  
If one provider is down, use another to log in.

**Convenience:**  
Log in with whichever account you're already signed into.

**Team sharing:**  
Use work Google on your laptop, personal Apple ID on your phone. Same Genie account.

### How to Link a New Account

1. Go to **Settings → Accounts → Linked Accounts**
2. Click **Link New Account**
3. Choose provider (Google / GitHub / Apple / Passkey)
4. Authorize the connection
5. You'll see it listed under "Linked Accounts"

Now you can log in with any of your linked accounts.

### Remove a Linked Account

1. Go to **Settings → Accounts → Linked Accounts**
2. Find the account you want to remove
3. Click **Unlink**
4. Confirm

⚠️ **Warning:** You need at least ONE linked account to log in. Genie won't let you remove all of them.

---

## Password Management

**Does Genie have passwords?**

Not by default. Genie uses OAuth (Google, GitHub, Apple), so you log in through those providers. They handle password security.

**Can I set a Genie-specific password?**

Yes, for advanced users:
**Settings → Accounts → Password → Set Password**

This lets you log in with email + password instead of OAuth. Use a strong password (20+ characters, mix of letters/numbers/symbols).

**Forgot your password?**

If you set a Genie password and forgot it:
1. Click "Forgot Password" on the login page
2. Enter your email
3. Check your email for a reset link
4. Follow the link to set a new password

---

## Two-Factor Authentication (2FA)

Add an extra layer of security.

**Path:** Settings → Security → Two-Factor Authentication

### Enable 2FA

1. Go to **Settings → Security → Two-Factor Authentication**
2. Click **Enable 2FA**
3. Scan the QR code with your authenticator app:
   - Google Authenticator
   - Authy
   - 1Password
   - Any TOTP app
4. Enter the 6-digit code from your app
5. Save your backup codes (important!)

Now every login requires:
- Your password / OAuth
- A 6-digit code from your authenticator app

### Backup Codes

When you enable 2FA, Genie gives you **10 backup codes**.

**Save these somewhere safe:**
- Password manager (1Password, Bitwarden)
- Printed and stored securely
- NOT in a file on your computer

**Use them if:**
- You lose your phone
- Your authenticator app breaks
- You can't access your 2FA codes

Each code works once. After you use all 10, generate new ones in Settings.

### Disable 2FA

1. Go to **Settings → Security → Two-Factor Authentication**
2. Click **Disable 2FA**
3. Enter your current 6-digit code
4. Confirm

---

## Passkeys (WebAuthn)

The future of authentication. No passwords, no 2FA codes. Just biometrics (Face ID, Touch ID, fingerprint).

**Path:** Settings → Security → Passkeys

### What is a Passkey?

A passkey is a cryptographic key stored on your device (phone, laptop, hardware security key). It uses:
- Face ID / Touch ID (Apple devices)
- Windows Hello (Windows)
- Fingerprint / PIN (Android)
- Hardware security keys (YubiKey, etc.)

**Benefits:**
- ✅ No password to remember
- ✅ No 2FA codes to type
- ✅ Extremely secure (can't be phished)
- ✅ Fast login (one tap)

### Add a Passkey

**Requirements:**
- Modern browser (Chrome 109+, Safari 16+, Edge 109+)
- Device with biometric support (or hardware key)

**Steps:**
1. Go to **Settings → Security → Passkeys**
2. Click **Add Passkey**
3. Name your passkey (e.g., "MacBook Pro", "iPhone", "YubiKey")
4. Authorize with biometrics (Face ID, fingerprint, etc.)
5. Done!

Now you can log in with just a biometric scan. No password, no 2FA.

### Manage Passkeys

**Path:** Settings → Security → Passkeys

You can have multiple passkeys:
- One for your laptop
- One for your phone
- One for your hardware key

**Remove a passkey:**
1. Find it in the list
2. Click **Remove**
3. Confirm

⚠️ **Keep at least one login method:** Don't remove all passkeys unless you have another way to log in (OAuth, password).

---

## Session Management

See all active sessions and revoke access if needed.

**Path:** Settings → Security → Active Sessions

### What is a Session?

Every time you log in from a device/browser, Genie creates a session. Sessions let you stay logged in without re-entering credentials.

### View Active Sessions

You'll see:
- **Device/Browser:** "Chrome on macOS" / "Safari on iPhone"
- **IP Address:** Where you logged in from
- **Last Active:** When this session was last used
- **Current Session:** Marked with a badge

### Revoke a Session

See something you don't recognize?
1. Find the session in the list
2. Click **Revoke**
3. That device/browser gets logged out immediately

**Common reasons to revoke:**
- Lost device (phone stolen)
- Public computer (logged in at library, forgot to log out)
- Suspicious activity (session from unknown location)

### Log Out Everywhere

**Path:** Settings → Security → Active Sessions → Revoke All Sessions

This logs you out from all devices except your current one. Use if:
- You think your account was compromised
- You want to force re-authentication everywhere
- You lost access to a device

---

## Security Logs

Review account activity.

**Path:** Settings → Security → Security Logs

### What's Logged?

- Login attempts (successful and failed)
- Password changes
- 2FA enable/disable
- Linked account changes
- Passkey additions/removals
- API token creation/deletion

### How to Use Logs

Check regularly for:
- **Failed login attempts** from unknown locations → someone trying to access your account
- **Unexpected logins** → compromise indicator
- **Changes you didn't make** → red flag

If you see something suspicious, immediately:
1. Change your password
2. Revoke all sessions
3. Enable 2FA
4. Contact support

---

## Delete Your Account

**Path:** Settings → Accounts → Delete Account

### What Happens When You Delete?

- ✅ Your account is permanently deleted
- ✅ All your servers are shut down
- ✅ All your files are deleted
- ✅ All your settings are removed
- ✅ Your subscription is canceled (no refunds for partial months)
- ✅ Linked OAuth accounts are disconnected

**Cannot be undone.**

### Before You Delete

**Export your data:**
1. Download your files (Settings → Backups → Download Full Backup)
2. Save any important configuration
3. Export API keys from Secrets

**Cancel any external integrations:**
- Disconnect Telegram/Discord bots
- Remove webhook configurations
- Revoke API tokens

### How to Delete

1. Go to **Settings → Accounts → Delete Account**
2. Type your account email to confirm
3. Click **Delete My Account Permanently**
4. You'll get an email confirmation
5. Account is deleted within 24 hours

---

## Security Best Practices

### ✅ Enable 2FA
Even if you use OAuth, enable 2FA on your Google/GitHub/Apple account.

### ✅ Use Passkeys
If your device supports it, passkeys are the most secure option.

### ✅ Review Sessions Monthly
Check Settings → Security → Active Sessions once a month. Revoke anything suspicious.

### ✅ Don't Share Your Account
Each person should have their own Genie account. Don't share credentials.

### ✅ Use Secrets for API Keys
Never hardcode API keys in your code. Store them in Settings → Secrets.

### ✅ Keep Backups
Enable automatic backups (Settings → Backups) so you can recover if something goes wrong.

### ✅ Log Out on Shared Computers
If you use Genie on a public computer, ALWAYS log out when done.

### ✅ Monitor Security Logs
Check Settings → Security → Security Logs occasionally for suspicious activity.

---

## Troubleshooting

**Problem: Can't log in**  
**Fix:**
- Try a different linked account (if you have multiple)
- Use passkey if enabled
- Reset password (if you set one)
- Contact support with account email

**Problem: 2FA codes not working**  
**Fix:**
- Check your phone's time (must be accurate for TOTP)
- Use a backup code
- Disable 2FA from another session (if you have one active)

**Problem: Passkey prompt not showing**  
**Fix:**
- Update your browser
- Check device compatibility (Face ID, Windows Hello)
- Try a hardware security key

**Problem: Session keeps expiring**  
**Fix:**
- Check "Remember me" on login
- Allow cookies for genie.deva.me
- Disable aggressive privacy extensions (they might block session cookies)

---

## What's Next?

- [Manage secrets and API keys →](secrets.md)
- [Set up backups →](backups.md)
- [Security best practices →](../security/best-practices.md)
- [Privacy policy →](../security/privacy.md)

---

**Your account, your data, your control. Keep it secure.**
