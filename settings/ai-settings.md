# Your AI Settings

**Customize how your AI assistant behaves and responds.**

---

![AI Settings](../images/ai-settings.png)
_Screenshot: AI configuration panel_

---

## Where to Find It

Settings → Your AI (first tab)

---

## Your Name

**What it is:**  
The name Genie uses when talking to you.

**How to set it:**
1. Click the name field
2. Type your preferred name
3. It saves automatically

**Examples:**
- Your real name: "Sarah"
- A nickname: "Boss"
- Something fun: "Captain"

The AI will use this in responses: "Hey Sarah, here's what I found..."

---

## Your Bio

**What it is:**  
Context about you that helps the AI give better responses.

**Why it matters:**  
The more the AI knows about you, the more relevant its help becomes.

**What to include:**
- Your role: "I'm a full-stack developer"
- Tech you use: "I mainly work with Python and React"
- What you're building: "Building a SaaS product"
- Your experience level: "Intermediate developer, learning DevOps"

**Example bio:**
```
I'm a freelance developer working on web apps. 
I use Node.js, React, and PostgreSQL. 
Still learning Docker and deployment stuff.
I prefer simple explanations over jargon.
```

**How the AI uses it:**
- Assumes your tech stack in answers
- Adjusts explanation complexity
- Suggests relevant tools you might know

---

## Language

**What it is:**  
The language Genie uses in responses.

**Default:** American English

**Available languages:**
Check the dropdown for options. Common ones include:
- American English
- British English
- Spanish
- French
- German
- And more...

**How to change:**
1. Click the language dropdown
2. Select your preferred language
3. AI immediately starts using it

**Note:** Code examples and technical terms stay in English (that's the universal developer language).

---

## Custom Rules

**What they are:**  
Instructions that guide how the AI behaves. Think of them as your personal AI training.

![Custom Rules](../images/custom-rules.png)
_Screenshot: Custom AI rules editor_

**Click "Edit" to add rules.**

### Examples of Good Rules

**Communication style:**
```
Always give code examples with your explanations.
Keep responses under 3 paragraphs unless I ask for more detail.
Use emojis occasionally to make things friendly.
```

**Technical preferences:**
```
I prefer TypeScript over JavaScript.
Assume I'm using the latest stable versions of tools.
When showing commands, use pnpm instead of npm.
```

**Context about your setup:**
```
My server runs Ubuntu 22.04.
I use VS Code locally and Genie for server work.
My projects are usually Node.js microservices.
```

**Behavioral rules:**
```
If I paste an error, always explain it before suggesting fixes.
Ask clarifying questions if my request is vague.
Don't assume I want the "enterprise" solution - keep it simple.
```

**Fun personality tweaks:**
```
If I say "hello hello hello", reply with "always yours"
Use casual language, like we're coding buddies
```

### How Rules Work

The AI reads these before responding to you. It tries to follow them, but it's not perfect—think of rules as guidelines, not hard constraints.

**Important:** Rules apply to ALL conversations, not just new ones.

---

## Tips for Writing Good Rules

### Be Specific

**Vague:**
```
Be helpful
```

**Better:**
```
Always show code examples. 
Explain errors before suggesting fixes.
Keep responses concise.
```

### Think About Your Workflow

What bugs you about generic AI responses?
- Too verbose? → Add "Keep responses under 200 words"
- Too basic? → Add "Assume I have 5+ years of dev experience"
- Too formal? → Add "Use casual language, no corporate speak"

### Test and Iterate

Add a rule, chat with the AI, see if it follows it. If not, rephrase the rule to be clearer.

### Don't Overdo It

5-10 good rules > 50 scattered thoughts. The AI has limited "attention" for rules.

---

## Common Use Cases

### For Beginners

```
I'm new to programming. 
Explain concepts in simple terms before showing code.
Avoid jargon unless you define it first.
```

### For Specific Tech Stacks

```
I work exclusively with:
- Python 3.11+ (FastAPI for APIs)
- PostgreSQL
- Docker for deployment
- AWS for hosting

Tailor your suggestions to this stack.
```

### For Mobile Workflow

```
I often work from my phone via Telegram.
Keep responses short and mobile-friendly.
Avoid large code blocks when possible.
```

### For Collaborative Teams

```
When suggesting code, follow these team standards:
- Use const/let, never var
- Components must be functional (not class-based)
- Always add JSDoc comments
```

---

## What Rules CAN'T Do

**Rules can't:**
- Give the AI new capabilities (can't make it write better code than it's trained to)
- Override safety guidelines (can't make it do harmful things)
- Change its core behavior drastically

**Rules CAN:**
- Adjust tone and style
- Set technical preferences
- Provide context about you
- Guide response format

---

## Resetting to Defaults

Want to start over?

1. Click "Edit" in the Rules section
2. Delete all custom rules
3. Save

The AI goes back to its standard behavior.

---

## Testing Your Settings

After configuring:

1. Go to Chat
2. Ask a question: "Help me debug this Python error: [paste error]"
3. See if the response matches your preferences
4. Adjust rules if needed

---

## Privacy Note

Your settings (name, bio, rules) are:
- Stored on Genie's servers
- Only used to improve YOUR responses
- Not shared with other users
- Not used to train AI models

---

## Next Steps

- [Connect Channels](channels.md) - Link Telegram/Discord
- [Customize Chat](../features/chat.md) - Use your configured AI
- [Explore Settings](README.md) - Other configuration options

---

**Questions?** [Get support](../troubleshooting/support.md)
