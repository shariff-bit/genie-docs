# How Credits Work

Genie uses **credits** to pay for AI usage. Here's everything you need to know.

---

## What Are Credits?

**Credits = AI currency.**

Think of credits like pre-paid minutes on a phone plan. You buy credits, then spend them on:
- AI chat messages
- Code analysis
- AI-enhanced features
- Automated tasks

**Why credits?**  
AI costs vary wildly (a simple question costs $0.001, a code review costs $0.50). Credits let you control spending without surprise bills.

---

## How Much Do Things Cost?

### Typical Costs (in credits)

| Action | Cost | Example |
|--------|------|---------|
| Simple chat message | $0.001 | "What's my server IP?" |
| Code explanation | $0.01 | "Explain this function" |
| File analysis | $0.05 | Analyze a 500-line file |
| Full codebase review | $0.50 | Scan entire project |
| AI-generated guide | $0.10 | "Write deployment docs" |

**Average usage:** $2-5/month for casual use, $10-30/month for heavy use

---

## Daily Allowance System

Instead of spending your entire credit balance in one day, Genie uses a **daily allowance**.

### How It Works

**You have two balances:**

1. **Total Credits** - Your full account balance (e.g., $50)
2. **Daily Allowance** - How much you can spend today (e.g., $0.25)

**Why?**  
Prevents accidental overspending. You can't blow $50 on AI in one sitting.

### Example

**Your account:**
- Total credits: $50.00
- Daily allowance: $0.25
- Used today: $0.10

**What this means:**
- ✅ You can spend $0.15 more today
- ⏰ Tomorrow you get a fresh $0.25 allowance
- 🔒 Your $50 balance is protected

**Tomorrow:**
- Used today resets to $0.00
- Daily allowance refills to $0.25
- Unused allowance doesn't roll over

---

## What Happens When You Run Out?

### Option 1: Wait Until Tomorrow
Your daily allowance refills at **midnight UTC**.

**Example:**
- You used $0.25/$0.25 at 3pm
- At midnight UTC, you get a fresh $0.25
- No action needed

### Option 2: Purchase More Credits
Buy credits anytime to increase your balance.

**Settings → Credits → Purchase Credits**

**Pricing:**
- $10 = $10 credits (no markup)
- $50 = $50 credits
- $100 = $100 credits

### Option 3: Upgrade Your Plan
Higher plans have larger daily allowances:
- **Go ($20/mo):** $0.10/day allowance
- **Plus ($40/mo):** $0.25/day allowance
- **Pro ($65/mo):** $1.00/day allowance
- **Enterprise:** Custom allowances

---

## Checking Your Balance

### Dashboard Widget
**Home screen shows:**
- 💰 Credits remaining: $12.50
- 📊 Used today: $0.08 / $0.25
- 📈 Usage bar (visual)

### Detailed View
**Settings → Credits:**
- Total credit balance
- Daily allowance limit
- Today's usage breakdown
- Transaction history (last 30 days)
- Projected monthly spend

---

## Understanding Your Usage

### Transaction History

**Settings → Credits → Transaction History**

**What you see:**
- Date/time of each transaction
- Action performed ("Chat message", "Code analysis", etc.)
- Cost (e.g., -$0.01)
- Remaining balance after transaction

**Example log:**
```
Mar 25, 4:30pm  | Chat message        | -$0.001 | Balance: $12.50
Mar 25, 4:32pm  | Code analysis       | -$0.05  | Balance: $12.45
Mar 25, 4:35pm  | AI guide generation | -$0.10  | Balance: $12.35
```

---

## How to Save Credits

### 1. Be Specific with AI Queries
**Expensive:**  
"Analyze my entire project and write comprehensive documentation."  
Cost: $5.00

**Cheaper:**  
"Explain what this function does" (paste 20 lines)  
Cost: $0.01

**Tip:** Break big tasks into small queries.

---

### 2. Use Built-In Tools First
**Before asking AI:**
- Read error messages yourself
- Check official docs
- Use `man` pages
- Search Stack Overflow

**Use AI when:**
- Error message is cryptic
- Documentation is unclear
- You're stuck after trying

---

### 3. Limit Code Analysis Scope
**Instead of:**  
"Analyze my entire 10,000-line codebase"  
Cost: $2.00

**Do this:**  
"Analyze just the authentication module (300 lines)"  
Cost: $0.15

**Tip:** Target specific files or functions.

---

### 4. Use Terminal Commands
**Expensive AI way:**  
You: "What's using all my disk space?"  
AI: Runs `du -sh * | sort -hr`, explains output  
Cost: $0.02

**Free way:**  
You: `du -sh * | sort -hr`  
Cost: $0.00

**When to use AI:** When you don't know the command or need help interpreting output.

---

## Purchasing Credits

### How to Buy

**Step 1:** Go to Settings → Credits → Purchase  
**Step 2:** Choose amount ($10, $25, $50, $100, custom)  
**Step 3:** Payment method (credit card, PayPal, etc.)  
**Step 4:** Confirm purchase  
**Step 5:** Credits added instantly

### Payment Methods
- Credit/debit card (Visa, Mastercard, Amex)
- PayPal
- Apple Pay
- Google Pay
- Bank transfer (Enterprise only)

### Refunds
**Within 7 days:** Full refund on unused credits  
**After 7 days:** No refunds (credits don't expire)  
**Exception:** System error or unauthorized charge

---

## Credits vs Subscription

**What's the difference?**

**Subscription ($20-65/mo):**
- Pays for server resources (CPU, RAM, disk)
- Includes a base daily allowance
- Recurring monthly charge

**Credits:**
- Pay for AI usage only
- Purchase as needed (one-time)
- No recurring charge
- Never expire

**Example:**

**Plan:** Plus ($40/month)  
**Includes:**
- 4GB RAM server
- $0.25 daily AI allowance (=$7.50/month worth)

**If you use more AI:**
- Buy $10 extra credits
- Total: $40 plan + $10 credits = $50/month

---

## Credit Expiration

**Good news: Credits never expire.**

- Buy $50 in credits
- Use $10 this month
- $40 carries forward forever
- Use it at your own pace

**Exception:** If you delete your account, unused credits are forfeited (no refunds after 7 days).

---

## Daily Allowance by Plan

| Plan | Monthly Cost | Daily AI Allowance | Monthly AI Value |
|------|-------------|-------------------|-----------------|
| Free | $0 | $0.05 | ~$1.50 |
| Go | $20 | $0.10 | ~$3.00 |
| Plus | $40 | $0.25 | ~$7.50 |
| Pro | $65 | $1.00 | ~$30.00 |
| Enterprise | Custom | Custom | Negotiable |

**Unused allowance does NOT roll over.** Use it or lose it each day.

---

## Shared vs Personal Credits

**Personal credits:** Tied to your account, only you use them

**Team credits (Enterprise):**
- Shared pool for your team
- Admin controls who can spend
- Set per-user limits
- Centralized billing

**Most users:** Personal credits (simpler)  
**Large teams:** Team credits (better control)

---

## Troubleshooting

### Problem: "Insufficient credits" error
**Fix:**
1. Check Settings → Credits (do you have credits?)
2. Check daily allowance (did you hit today's limit?)
3. Wait until midnight UTC (allowance refills) OR buy more credits

### Problem: Credits deducted but action didn't work
**Fix:**
- Check transaction history (Settings → Credits)
- If charged but no result, contact support
- Refund processed within 24 hours

### Problem: Why did my credits decrease?
**Answer:** Check transaction history. Every AI interaction costs credits. Common culprits:
- Chat messages
- Code analysis requests
- Automated background tasks (if enabled)

### Problem: Can I get free credits?
**Answer:** Yes!
- New users: $2 welcome bonus
- Referrals: $5 per friend who signs up
- Occasional promotions (follow @genie_deva on Twitter)

---

## Credit Management Tips

### 1. Monitor Daily Usage
Check your dashboard daily:
- Are you hitting your allowance limit?
- What's costing the most?
- Adjust behavior if needed

### 2. Set Spending Alerts
**Settings → Credits → Alerts:**
- Notify when balance drops below $5
- Notify when daily limit is 80% used
- Weekly usage summary email

### 3. Budget for AI Usage
**Light user:** $5-10/month extra  
**Medium user:** $10-30/month extra  
**Heavy user:** $30-100/month extra

**Tip:** Start low, increase if needed. Credits never expire.

### 4. Take Advantage of Allowance
**Use your daily allowance!** It doesn't roll over. If you have $0.25/day:
- Use it for code reviews
- Ask complex questions
- Experiment with AI features

Don't let it go to waste.

---

## What's Next?

- [Subscription Plans →](plans.md)
- [Manage Your Plan →](manage-plan.md)
- [AI Settings →](../settings/ai-settings.md)

---

**Questions?** Check [Getting Support](../support.md) or email credits@genie.deva.me
