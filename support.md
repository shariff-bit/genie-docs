# Getting Support

Need help? We've got multiple ways to get answers fast—from self-service docs to live support.

---

## Self-Service Resources (Start Here)

**90% of questions are answered in these docs.**

### Quick Links:

**Getting Started:**
- [Create Account](getting-started/creating-account.md) - Sign up and login
- [First Login](getting-started/first-login.md) - What to do after logging in
- [Quick Tour](getting-started/quick-tour.md) - 5-minute walkthrough
- [Choose Your Plan](getting-started/choosing-plan.md) - Which plan is right for you?

**Common Issues:**
- [Troubleshooting Guide](troubleshooting.md) - Fixes for most problems
- [Terminal not connecting?](troubleshooting.md#terminal-issues)
- [Can't upload files?](troubleshooting.md#file-upload-issues)
- [Credits not working?](troubleshooting.md#credit-issues)
- [Telegram bot not responding?](troubleshooting.md#telegram-issues)

**How-To Guides:**
- [Deploy Your First Project](guides/deploy-project.md)
- [Connect Telegram Bot](guides/telegram-setup.md)
- [Advanced Usage](guides/advanced-usage.md) - Multi-server, SSH, webhooks

**Reference:**
- [Quick Reference](reference.md) - Keyboard shortcuts, commands, glossary
- [Modes Comparison](modes.md) - Vibe vs Pro Mode

**Security & Billing:**
- [How Credits Work](credits/how-credits-work.md)
- [Manage Your Plan](credits/manage-plan.md)
- [Security Overview](security.md)

---

## Email Support

**When docs don't answer your question, email us.**

### Primary Support Email:

📧 **support@genie.deva.me**

**What to include in your email:**
1. **Your account email** - So we can look up your account
2. **Clear description of the problem** - What's not working?
3. **Steps to reproduce** - What did you do before the error?
4. **Screenshots or error messages** - Visual context helps!
5. **What you've already tried** - So we don't suggest duplicate solutions

**Example good support request:**
```
Subject: Terminal won't connect on Firefox

Account: john@example.com
Plan: Plus

Problem: When I click "Open Terminal", nothing happens. 
The button grays out for a second, then returns to normal.

Browser: Firefox 115.0 on macOS 13.4

Steps to reproduce:
1. Log in to Genie
2. Go to Dashboard
3. Click "Terminal"
4. Nothing opens

What I tried:
- Refreshing the page
- Clearing cache
- Trying in incognito mode
- Works fine in Chrome

Screenshot attached.
```

This gives us everything we need to help you quickly!

---

### Response Time Expectations:

| Plan | Response Time | Support Hours |
|------|---------------|---------------|
| **Go** | 24-48 hours | Business days only (Mon-Fri) |
| **Plus** | 12-24 hours | 7 days/week |
| **Pro** | 4-12 hours | 7 days/week, priority queue |
| **Enterprise** | 1-4 hours | 24/7, dedicated Slack channel |

**Business hours:** 9 AM - 6 PM Pacific Time (Mon-Fri)

**Holidays:** Response times may be slower during major US holidays.

**🚨 Security/Critical Issues:** Email **security@genie.deva.me** for faster response (within 1 hour).

---

### Specialized Support Emails:

**Security issues:**
📧 **security@genie.deva.me**
- Account compromised
- Suspicious activity
- Security vulnerabilities
- Data breach concerns

**Billing issues:**
📧 **billing@genie.deva.me**
- Payment failures
- Refund requests
- Invoice questions
- Plan changes

**Enterprise sales:**
📧 **enterprise@genie.deva.me**
- Custom plans
- Volume discounts
- Team features
- Compliance requirements

**Partnerships & integrations:**
📧 **partners@genie.deva.me**
- White-label solutions
- API partnerships
- Reseller inquiries

---

## Discord Community

**Chat with other Genie users and get help from the community.**

### Join Discord:
🔗 **[discord.gg/genie](https://discord.gg/genie)**

### Channels:
- **#general** - General discussion
- **#help** - Ask questions, get help from community
- **#show-and-tell** - Share what you built
- **#feature-requests** - Suggest new features
- **#announcements** - Official updates from Genie team

### Community Guidelines:
- ✅ Be respectful and helpful
- ✅ Search before asking (your question might be answered)
- ✅ Share solutions when you figure things out
- ❌ No spam, advertising, or self-promotion
- ❌ No sharing of private data or API keys

**Genie staff are active in Discord** but for guaranteed responses, use email support.

---

## Status Page

**Check if Genie is experiencing issues.**

### Status Dashboard:
🔗 **[status.genie.deva.me](https://status.genie.deva.me)**

**What you'll see:**
- ✅ **Operational** - All systems working
- ⚠️ **Degraded Performance** - Slower than usual
- 🚨 **Partial Outage** - Some features down
- 🔴 **Major Outage** - Service unavailable

**Systems monitored:**
- Web Application
- Terminal Gateway
- API
- File Browser
- AI Chat
- Telegram Bot
- Discord Bot

**Subscribe to updates:**
- Email notifications
- SMS alerts (Pro/Enterprise)
- Slack webhook
- RSS feed

**Incident history:**
View past incidents, root cause analyses, and resolutions.

**Is Genie down or just me?**
If status page says "Operational" but you're having issues, it's likely your local network/browser. Try:
1. Different browser
2. Incognito/private mode
3. Different network (mobile hotspot)

---

## Feature Requests & Bug Reports

### Vote on Feature Requests:

🔗 **[feedback.genie.deva.me](https://feedback.genie.deva.me)**

**Browse popular requests:**
- New integrations (WhatsApp, Slack, iMessage)
- Advanced features (GPU support, Kubernetes, custom OS)
- UI improvements (dark mode variants, mobile app)

**Submit your own:**
1. Search to see if already requested
2. If not, click **New request**
3. Describe the feature
4. Explain your use case (why do you need this?)
5. Vote and comment on other requests

**How we prioritize:**
- Number of votes
- Alignment with product vision
- Technical feasibility
- Business impact

**Top-voted features usually ship within 3-6 months.**

---

### Report Bugs:

**Minor bugs:**
📧 support@genie.deva.me

**Critical bugs (service disruption):**
📧 security@genie.deva.me

**What makes a good bug report:**
```
Title: File upload fails for files >10MB

Description: 
Uploading files larger than 10MB fails with error 
"Request entity too large"

Steps to reproduce:
1. Go to Files page
2. Click Upload
3. Select file larger than 10MB
4. Upload starts, then fails at ~50%

Expected behavior: File should upload successfully
Actual behavior: Error message appears

Environment:
- Browser: Chrome 115 on Windows 11
- Plan: Plus
- Server region: US East

Screenshot attached.
```

---

## Documentation Feedback

**Found a mistake in the docs? Something unclear?**

### How to help improve docs:

**Option 1: Email**
📧 docs@genie.deva.me
- Specify the page URL
- Describe what's wrong or confusing
- Suggest improvement (if you have one)

**Option 2: GitHub** (if docs are open-source)
🔗 github.com/genie-labs/docs
- Fork the repo
- Edit the file
- Submit pull request

**Option 3: Inline feedback** (if available)
Look for "Was this helpful? 👍 👎" at bottom of pages.

---

## Live Chat (Enterprise Only)

**Enterprise customers get real-time support.**

### Features:
- 💬 Live chat widget in Genie dashboard
- 🔔 Proactive notifications for account issues
- 📞 Scheduled video calls for onboarding
- 💼 Dedicated account manager
- 🛠️ Technical architect support

**To upgrade to Enterprise:**
📧 enterprise@genie.deva.me

---

## Support During Incidents

**When Genie is down, here's how we communicate:**

### Priority 1: Status Page
🔗 status.genie.deva.me
- Updated in real-time
- Incident timeline
- Estimated resolution time

### Priority 2: Email Notifications
If you subscribed to status page updates, you'll get emails:
- **Incident detected** - We're investigating
- **Identified** - We know the cause
- **Monitoring** - Fix deployed, monitoring stability
- **Resolved** - Incident closed

### Priority 3: Discord Announcement
We post updates in #announcements channel.

### Priority 4: Twitter/Social Media
@genie_updates - Real-time incident updates

**⚠️ Don't email support during major incidents** - We're focused on fixing the issue. Status page has the latest info.

---

## Escalation Process

**Not getting the help you need?**

### Level 1: Initial Support
Email support@genie.deva.me → Response within 24-48 hours

### Level 2: Escalation
Reply to support email: "Please escalate to a senior engineer"
→ Escalated to Level 2 support within 8 hours

### Level 3: Management Review
Email support@genie.deva.me with subject: "[ESCALATION] Your issue"
→ Reviewed by support manager within 4 hours

### Level 4: Executive Contact
For unresolved critical issues:
📧 founders@genie.deva.me
→ Direct line to Genie founders (use sparingly!)

---

## What We Need From You

**To help you faster, please provide:**

### For technical issues:
- [ ] Account email
- [ ] Detailed description of problem
- [ ] Steps to reproduce
- [ ] Browser/OS version
- [ ] Screenshots or error messages
- [ ] Console errors (press F12 → Console tab)
- [ ] What you've already tried

### For billing issues:
- [ ] Account email
- [ ] Transaction ID or invoice number
- [ ] Date of transaction
- [ ] Amount charged
- [ ] Description of issue

### For feature requests:
- [ ] What you're trying to accomplish
- [ ] Why current features don't work
- [ ] Example use case or workflow
- [ ] Similar features in other products (if any)

---

## Response Time SLA (Service Level Agreement)

**Guaranteed response times by plan and severity:**

| Severity | Go Plan | Plus Plan | Pro Plan | Enterprise |
|----------|---------|-----------|----------|------------|
| **Critical** (service down) | 24 hours | 8 hours | 2 hours | 30 minutes |
| **High** (major feature broken) | 48 hours | 16 hours | 4 hours | 1 hour |
| **Medium** (minor issue) | 72 hours | 24 hours | 8 hours | 2 hours |
| **Low** (question/enhancement) | 5 days | 48 hours | 12 hours | 4 hours |

**Resolution time:**
We aim to resolve issues within:
- Critical: 4-24 hours
- High: 1-3 days
- Medium: 3-7 days
- Low: 1-4 weeks

*Resolution times depend on issue complexity and may vary.*

---

## Tips for Getting Help Faster

### ✅ Do This:

1. **Search docs first** - Saves you time waiting for email response
2. **Be specific** - "Terminal won't open" > "Genie is broken"
3. **Include details** - Browser, OS, account email, screenshots
4. **One issue per email** - Don't combine multiple problems
5. **Check status page** - Might be a known issue being fixed
6. **Be patient** - We respond as fast as possible within SLA

### ❌ Avoid This:

1. ❌ Multiple emails for same issue (creates confusion)
2. ❌ ALL CAPS or aggressive language (doesn't help)
3. ❌ Demanding instant fixes (we work as fast as we can)
4. ❌ Vague descriptions ("It doesn't work")
5. ❌ Emailing multiple support addresses (pick one)
6. ❌ Demanding features without explaining use case

**We're here to help!** Polite, detailed requests get faster, better responses.

---

## What's Next?

- **[Troubleshooting Guide](troubleshooting.md)** - Fix common issues yourself
- **[Quick Reference](reference.md)** - Shortcuts, commands, glossary
- **[Security](security.md)** - Report security issues
- **[Feature Requests](https://feedback.genie.deva.me)** - Vote on upcoming features

---

**Still have questions?** We're here to help: **support@genie.deva.me** 📧
