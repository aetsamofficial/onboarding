# LIFE ARCHITECT — ONBOARDING REBUILD PROMPT
### For: Google Antigravity (Claude Sonnet 4.6)
### Purpose: Replace existing onboarding with a new personalised, psychologically-engineered flow

---

## CONTEXT: WHAT THIS APP IS

You are building the onboarding flow for **Life Architect** — a discipline and habit-building app with an AI chatbot called "The Architect." The app's core identity is: **dark, intense, no-nonsense, teal + black aesthetic**. Think less "wellness app," more "personal operating system for high performers."

**App color palette (strictly use these):**
- Background: `#0A0A0A` (near black)
- Surface/Cards: `#0F1A1A` or `#0D1F1F` (very dark teal-black)
- Primary accent: `#2DD4BF` (bright teal / cyan)
- Secondary accent: `#14B8A6` (slightly darker teal)
- Text primary: `#FFFFFF`
- Text secondary: `#94A3B8`
- Text muted: `#475569`
- Error / miss: `#EF4444` (red ×)
- Success / done: `#22C55E` (green ✓)
- Warning / streak: `#F59E0B` (amber flame 🔥)
- Card border: `#1E3A3A` or `rgba(45, 212, 191, 0.15)`

**Typography:**
- Headlines: Bold, large, impactful. Mix WHITE and TEAL for emphasis (teal on key power words)
- Body: Regular weight, `#94A3B8` (secondary) or white
- Labels/tags: Uppercase, letter-spaced, small, teal
- Font family: Use a clean sans-serif (Inter, SF Pro, or system-ui)

**UI Language:**
- Dark cards with subtle teal border glow
- Rounded corners (12–16px radius)
- Minimal, clean, no clutter
- Bot/AI always labeled "ARCHITECT INTERFACE" or "ARCHITECT'S ANALYSIS" in uppercase teal
- Robot icon for the AI (small square robot, teal, as seen in the app)

---

## WHAT YOU ARE REPLACING

I already have an onboarding flow built. **Replace it entirely** with the flow described below. Do not keep any screens from the old flow. The new flow has **17 screens across 5 phases.**

---

## THE NEW ONBOARDING FLOW — FULL SPECIFICATION

### PHASE 1: THE MIRROR — Emotional Entry (Screens 1–3)
**Goal: Make the user feel understood before they've done anything.**

---

#### SCREEN 1 — "The Confrontation"

**Layout:** Full screen, dark background. Center-aligned text. No app logo yet. Single "tap to continue" at bottom.

**Headline (large, white + teal mix):**
```
"You know exactly what
you should be doing
right now."
```
*(white text)*

```
"Why aren't you doing it?"
```
*(teal text, slightly larger or bolder)*

**Sub-text (small, muted, below):**
```
"Let's find out."
```

**Animation:** Text fades in word by word, 0.8s delay between lines. No logo. No progress bar yet. The user cannot skip this screen — there is only one button: **[TAP TO CONTINUE]** at the bottom in a minimal teal outline button.

**Psychology note:** Pattern interrupt. Opens with confrontation, not a pitch. Forces self-reflection before product introduction.

---

#### SCREEN 2 — "The Mirror" (Multi-select question)

**Progress bar:** Show step 1 of ~8 diagnostic steps (thin teal line at top)

**Top label (small, teal, uppercase):**
```
THE MIRROR
```

**Headline:**
```
"Pick the ones that
hurt most to read."
```
*(white, large)*

**Sub-label (muted):**
```
Select all that apply
```

**6 selectable cards** (each is a dark card, teal border on selection, checkmark appears):

```
Card 1: "I start strong every week — then fall apart by Wednesday."
Card 2: "I spend hours feeling busy but nothing important actually gets done."
Card 3: "I know my goals. I just can't make myself consistent."
Card 4: "I'm distracted all day. I pick up my phone and lose an hour without noticing."
Card 5: "I've tried 10 different apps, systems, and planners. None of them stuck."
Card 6: "I genuinely don't know what I want anymore. I'm just drifting."
```

**Card style:** Dark background `#0F1A1A`, border `#1E3A3A`, on select: border becomes `#2DD4BF`, teal checkmark appears top-right, card background lightens slightly to `#0D2A2A`.

**Button:** `[NEXT →]` — teal, full width, only active after at least 1 selection.

**Store selections as:** `user.painPoints[]` array — used in Screen 3 response.

---

#### SCREEN 3 — "The Acknowledgement" (Personalised AI response)

**Layout:** Dark screen. Teal robot icon top-left. "ARCHITECT'S ANALYSIS" label in uppercase teal. Chat-bubble style card.

**Top label:**
```
⬡  ARCHITECT'S ANALYSIS
```

**Content:** The AI responds based on what they selected in Screen 2. Generate a personalised 2–3 sentence response. Rules:

- If they selected card 4 (distracted): *"3 hours of your day are leaking. You feel it — but you can't see exactly where. That changes today."*
- If they selected card 2 (busy not productive): *"You're not lazy. You're misdirected. Busyness is the mask productivity wears when there's no system underneath."*
- If they selected card 3 (can't be consistent): *"Consistency isn't a personality trait. It's an architecture problem. You don't have the right structure yet — not a willpower problem."*
- If they selected card 6 (drifting): *"Drifting isn't failure. It's what happens when there's no compass. We're going to build yours."*
- If multiple selected: combine the most impactful theme.

**Animation:** Text types out character by character like the AI is speaking in real time (typewriter effect, ~30ms per character).

**Below the AI card (white, center):**
```
"This is what we're here to fix."
```

**Button:** `[LET'S BUILD THE SYSTEM →]`

---

### PHASE 2: THE DIAGNOSTIC — Who Are You Really? (Screens 4–8)
**Goal: Gather data to personalise goals, habits, and habit stack. Every question must feel like a diagnosis, not a survey.**

---

#### SCREEN 4 — "Identity Anchor" (Single-select)

**Top label (teal uppercase):**
```
IDENTITY SCAN · STEP 1 OF 5
```

**Headline:**
```
"Right now, which of
these is you?"
```

**Sub (muted):**
```
Be honest. No one's watching.
```

**4 large cards** (single-select, icon + title + subtitle format):

```
Card A:
🎯  The Ambitious Procrastinator
    "Big vision. Low follow-through. I know what I want — I just don't do it."

Card B:
⚡  The Scattered Performer
    "I'm capable. I just can't focus. Everything pulls my attention."

Card C:
🔄  The Restart Addict
    "I commit hard, then reset. I've 'started over' more times than I can count."

Card D:
🌀  The Drifter
    "I'm not even sure what I want anymore. I just... exist."
```

**Store as:** `user.archetype` — used in AI analysis (Screen 10) and Goal autofill (Screen 13).

---

#### SCREEN 5 — "Life Area Diagnosis" (Multi-select)

**Top label:**
```
IDENTITY SCAN · STEP 2 OF 5
```

**Headline:**
```
"Which areas feel most
out of control?"
```

**Sub:**
```
Select your top 2–3
```

**6 pill-style selectable chips** (2 columns):

```
💪 Health & Fitness          🧠 Deep Work / Career
💰 Finance & Money           🧘 Mindset & Mental Health
❤️  Relationships             📚 Learning & Reading
```

**Store as:** `user.lifeAreas[]`
**Autofill logic:**
- First selected area → North Star Goal 1 identity + behaviour
- Second selected area → North Star Goal 2 identity + behaviour
- Used in Screen 13 (North Star Goals)

---

#### SCREEN 6 — "The Biggest Villain" (Multi-select)

**Top label:**
```
IDENTITY SCAN · STEP 3 OF 5
```

**Headline:**
```
"What actually kills
your focus? Pick up to 3."
```

**6 selectable cards** (2 columns, icon + label):

```
📱 Phone / social media        😴 Low energy / poor sleep
🗓 No structure or plan        🤯 Mental overwhelm / anxiety
👥 Other people's urgency      🎮 Entertainment rabbit holes
```

**Store as:** `user.distractions[]`
**Autofill logic:** Top distraction → used in Habit Stack action (Screen 14) as what the habit combats.

---

#### SCREEN 7 — "Commitment Level" (Single-select)

**Top label:**
```
IDENTITY SCAN · STEP 4 OF 5
```

**Headline:**
```
"How serious are you —
actually?"
```

**Sub (muted, important):**
```
This changes how your Architect speaks to you.
No wrong answer.
```

**3 cards:**

```
Card A: 🔥  "All in. I'm done drifting. I need this to work."
Card B: 🧪  "Curious. I want to see if this actually works first."
Card C: 😩  "Desperate. Things need to change — I don't know how much longer I can go on like this."
```

**Store as:** `user.commitmentLevel` (`high` / `curious` / `desperate`)
**Used in:** Tone of AI verdict in Screen 10. High = direct + challenging. Curious = warm + inviting. Desperate = empathetic + urgent.

---

#### SCREEN 8 — "Morning Anchor" (Single-select)

**Top label:**
```
IDENTITY SCAN · STEP 5 OF 5
```

**Headline:**
```
"What's the first thing
you do after waking up?"
```

**Sub (muted):**
```
We'll attach your first new habit here.
```

**6 cards** (single-select, 2 columns):

```
☕ Make coffee / tea          📱 Check my phone
🚿 Shower                     🏃 Work out
🍳 Make breakfast             😶 Nothing consistent
```

**Store as:** `user.morningAnchor`
**Autofill logic:** This becomes the `ANCHOR` field in the Habit Stack (Screen 14).

---

### PHASE 3: THE AI ANALYSIS — The Architect Speaks (Screens 9–11)
**Goal: Make the user feel like the AI truly analysed them. Build anticipation. Then show a blurred preview of their personal system.**

---

#### SCREEN 9 — "Scanning Animation"

**Full screen animation. No button. Auto-advances after 3.5 seconds.**

**Center of screen, teal robot icon (animated, subtle pulse).**

**Text below icon:**
```
ARCHITECT INTERFACE
Analysing your profile...
```

**Below that, a list of items that appear one by one with a teal checkmark tick animation (0.6s between each):**

```
✦  Identity type detected .............. [Ambitious Procrastinator]   ✓
✦  Primary friction points mapped ............................... ✓
✦  Morning behaviour anchor identified .......................... ✓
✦  Life architecture gaps located ............................... ✓
✦  North Star trajectory calculating ............................ ✓
```

*(The identity type in brackets should dynamically match their Screen 4 answer)*

**At the bottom, after all items check:**
```
Blueprint ready.
```

*(Fades in, then auto-transitions to Screen 10)*

---

#### SCREEN 10 — "The Verdict" (Personalised AI analysis)

**Layout:** "ARCHITECT'S ANALYSIS" card — same teal border card UI as seen in app screenshots. Typewriter reveal of text.

**Top label:**
```
⬡  ARCHITECT'S ANALYSIS
```

**AI message — dynamically generated based on archetype + commitment:**

**For "Ambitious Procrastinator" + "All in":**
```
"You're not lazy. You're architecturally broken.

You have ambition without infrastructure.
You have vision without a daily system to execute it.

That's actually the easiest type of person to help —
because the drive is already there.
We just need to build the rails.

Here's your gap:
• You start every week with intention and lose the thread by Day 3.
• Your biggest threat is [top distraction from Screen 6].
• Your first move is to anchor one new behaviour to [morning anchor from Screen 8].

The system you're about to build is designed
for exactly this."
```

*(Adapt the message for each archetype. The 3 bullet points are always dynamic. This is the highest-impact personalisation moment in the entire flow.)*

**Below the AI card, in muted text:**
```
"Your blueprint is ready. Let's look at it."
```

**Button:** `[SEE MY BLUEPRINT →]`

---

#### SCREEN 11 — "Blueprint Preview" (Blurred teaser — pre-paywall)

**Headline (white):**
```
"Here's what we've built
for you."
```

**Show 3 blurred/locked preview cards:**

**Card 1 — North Star Goals (partially visible):**
```
⊙  NORTH STAR GOALS

IDENTITY: [blurred / frosted]
[blurred behaviour text]

IDENTITY: [blurred / frosted]
[blurred behaviour text]

🔒  LOCKED
```

**Card 2 — Habit Stack:**
```
⚡  HABIT STACKING PROTOCOL

Before I [blurred anchor]
I will [blurred action]

🔒  LOCKED
```

**Card 3 — Growth Ledger:**
```
📈  GROWTH LEDGER — JUNE 2026

HABIT        24   25   26   27
[blurred]   [blurred grid]

🔒  LOCKED
```

**Below all three cards, center text (teal, bold):**
```
"Your system is ready.
Activate it to see everything."
```

**Button (full width, teal, bold):**
```
[ACTIVATE MY SYSTEM →]
```

**Psychology:** The user has now spent ~3–4 minutes telling us about themselves. They've seen the AI analyse them. They've watched their goals be drafted. Walking away now feels like leaving their own blueprint behind.

---

### PHASE 4: THE OFFER — One-Time Annual Subscription (Screen 12)
**Goal: Present the offer at peak emotional investment. One-time screen. Clear value. Soft gate (free option exists).**

---

#### SCREEN 12 — "The Annual Offer"

**Top (small, teal, uppercase):**
```
ONE-TIME OFFER · THIS SCREEN APPEARS ONCE
```

**Headline (large, white + teal):**
```
"Most people drift for
another year.
```
*(white)*
```
The ones who don't
make one decision."
```
*(teal)*

---

**Offer card (prominent, teal border glow):**

```
┌─────────────────────────────────────────┐
│  ⚡  LIFE ARCHITECT — ANNUAL PLAN        │
│                                         │
│  [YOUR PRICE HERE] / year               │
│  That's [PRICE/365] per day             │
│                                         │
│  Less than a coffee.                    │
│  More than a year of excuses.           │
│                                         │
│  ✓  North Star Goals                   │
│  ✓  Habit Stacking Protocol            │
│  ✓  Growth Ledger (streak tracking)    │
│  ✓  Granular Screen Time Audit         │
│  ✓  Deep Work Hours Tracker            │
│  ✓  Captain's Log (daily reflection)   │
│  ✓  Memory Vault & Treasure Vault      │
│  ✓  The Architect AI — full access     │
│  ✓  Strategic Affirmations             │
│  ✓  Real-Time Report Card              │
│  ✓  Collectibles Library               │
│  ✓  Streak Count & Accountability      │
└─────────────────────────────────────────┘
```

---

**Below the offer card — social proof strip:**

```
⭐⭐⭐⭐⭐  Rated 4.8 by early users

"I've tried every productivity app.
This is the only one that felt like
it actually knew me."
— Early beta user
```

*(testimonial rotates based on their archetype selection — match pain point)*

---

**Trust line (muted, small):**
```
🔒  Secure payment · Cancel anytime · Your data stays yours
```

---

**Two buttons:**

```
[START BUILDING — ANNUAL PLAN]    ← primary, teal, bold, full width
```

```
[Continue with limited free access]    ← secondary, muted text, no border
```

**IMPORTANT:** The free option is real — they can continue. But features will show 🔒 throughout the app. After Day 3 streak, trigger in-app upsell with copy: *"You've shown up 3 days in a row. That's rare. Unlock the full system?"*

---

### PHASE 5: ACTIVATION — Building the System Together (Screens 13–17)
**Goal: Complete setup with autofilled personalisation. First meaningful product interaction. End with a celebration moment.**

---

#### SCREEN 13 — "North Star Goals Setup"

**Top label:**
```
⊙  NORTH STAR GOALS
Step 1 of 5 · Setup
```

**Headline:**
```
"Your Architect drafted
your first two goals.
Make them yours."
```

**Two editable goal cards (pre-filled from Screen 5 answers):**

**Autofill logic table:**
```
If Health & Fitness selected:
  IDENTITY: A Health Stoic
  BEHAVIOUR: Train 4x a week regardless of how I feel

If Deep Work / Career selected:
  IDENTITY: A Deep Worker
  BEHAVIOUR: Complete 4 hours of focused work daily

If Learning & Reading selected:
  IDENTITY: A Voracious Reader
  BEHAVIOUR: Read 20 pages before bed every night

If Finance selected:
  IDENTITY: A Financially Disciplined Builder
  BEHAVIOUR: Track every expense and save 20% this month

If Mindset selected:
  IDENTITY: A Mentally Strong Individual
  BEHAVIOUR: Journal and meditate for 15 minutes every morning

If Relationships selected:
  IDENTITY: A Present and Intentional Person
  BEHAVIOUR: Give 30 minutes of undivided attention to someone I care about daily
```

**Each card shows:**
```
┌───────────────────────────────┐
│  IDENTITY:  [editable field]  │
│  [editable behaviour field]   │
└───────────────────────────────┘
```

**Below cards:**
```
"These are yours to own. Edit freely."
```

**Button:** `[GOALS LOCKED IN ✓]` — after tapping, cards animate with a subtle "lock" confirmation.

---

#### SCREEN 14 — "Habit Stack Setup"

**Top label:**
```
⚡  HABIT STACKING PROTOCOL
Step 2 of 5 · Setup
```

**Headline:**
```
"Your morning anchor is ready.
Add one behaviour to it."
```

**Pre-filled habit stack card:**
```
Formula: Before/After I [ANCHOR], I will [NEW ACTION].

STACK 1
TARGET HABIT (WHAT TO INSTALL?)
[suggestion based on life area — editable]

ANCHOR (AFTER I...)
[morningAnchor from Screen 8 — editable]          [After ▼]

ACTION (I WILL...)
[suggestion based on distraction from Screen 6 — editable]
```

**Autofill logic for action:**
```
If phone/social distraction:
  "Meditate for 5 minutes (before touching my phone)"

If no structure:
  "Review my to-do list and pick my top 3 tasks"

If mental overwhelm:
  "Write a brain dump for 5 minutes in my journal"

If low energy:
  "Do 10 minutes of movement / light stretching"
```

**Button:** `[HABIT STACK SAVED ✓]`

---

#### SCREEN 15 — "Starter Habits"

**Top label:**
```
📈  GROWTH LEDGER
Step 3 of 5 · Setup
```

**Headline:**
```
"Two habits, pre-loaded.
Your streak starts today."
```

**Two habit rows (pre-filled, both checked by default):**
```
✓  [Habit 1 based on life area 1]     🔥 Start streak
✓  [Habit 2 based on life area 2]     🔥 Start streak
```

**Autofill:**
```
Health → "Walk 7,000 steps"
Learning → "Read 20 pages"
Deep Work → "1 hour deep work block"
Finance → "Log today's expenses"
Mindset → "10-minute morning journal"
Relationships → "Message one person I care about"
```

**Small note below (muted):**
```
"You can add more habits later. Start small. Win today."
```

**Button:** `[HABITS LOCKED IN ✓]`

---

#### SCREEN 16 — "Notification Permission"

**Top label:**
```
🔔  STAY ON TRACK
Step 4 of 5 · Setup
```

**Headline:**
```
"Your Architect needs
to reach you."
```

**Explanation card (teal border, dark bg):**
```
⬡  ARCHITECT INTERFACE

"I'll send you a maximum of 2
reminders per day.

• One habit check-in at your chosen time
• One evening audit reminder (default: 9 PM)

No spam. No noise. Just your system
keeping you accountable."
```

**Time picker (optional, 2 fields):**
```
Morning check-in:    [08:00 AM ▼]
Evening audit:       [09:00 PM ▼]
```

**Two buttons:**
```
[ALLOW NOTIFICATIONS]    ← triggers OS permission
[Skip for now]           ← muted text link
```

---

#### SCREEN 17 — "Activation Moment" (Celebration)

**Full screen celebration. Teal particle/confetti effect (brief, 2s).**

**Large teal robot icon, center.**

**Headline:**
```
"Your system is live."
```

**Sub (white, large):**
```
"The Architect is watching."
```

**Summary card:**
```
┌──────────────────────────────────┐
│  ⊙  North Star Goals      ✓     │
│  ⚡  Habit Stack           ✓     │
│  📈  Habits Loaded         ✓     │
│  🔔  Notifications         ✓     │
│  🔥  Current Streak:    Day 1   │
└──────────────────────────────────┘
```

**AI message below (teal card, typewriter):**

**Dynamically based on commitment level (Screen 7):**
- If "All in": *"Good. Now don't waste it. Every day you show up, I learn more about how you work. Every day you don't — we both know why."*
- If "Curious": *"Let's prove this works. Show up for 7 days. That's all I'm asking. The system will do the rest."*
- If "Desperate": *"You made it here. That already took more than most people ever do. Now let's build something you can actually be proud of."*

**Single CTA button (full width, teal, bold):**
```
[ENTER THE SYSTEM →]
```

---

## TECHNICAL NOTES FOR IMPLEMENTATION

### Data flow summary:
```
Screen 2  → user.painPoints[]        → Screen 3 (AI response)
Screen 4  → user.archetype           → Screen 10 (AI verdict tone), Screen 13 (goal framing)
Screen 5  → user.lifeAreas[]         → Screen 13 (North Star Goal autofill), Screen 15 (habits)
Screen 6  → user.distractions[]      → Screen 14 (habit stack action autofill)
Screen 7  → user.commitmentLevel     → Screen 10 (AI verdict tone), Screen 17 (final message)
Screen 8  → user.morningAnchor       → Screen 14 (habit stack anchor autofill)
```

### Animation guidelines:
- Screen 1: Fade-in word by word, 0.8s delay
- Screen 3, 10, 17: Typewriter text reveal (AI messages)
- Screen 9: Checklist items appear one by one, 0.6s apart
- Screen 11: Blur/frosted glass effect on preview cards
- Screen 17: Particle/confetti burst on entry, then settles
- Card selections: Smooth border color transition, 200ms
- Screen transitions: Slide up or fade, 300ms

### Progress indicator:
- Screens 1–3: No progress bar (emotional hook phase)
- Screens 4–8: Show "STEP X OF 5" in teal uppercase label
- Screens 9–11: No progress bar (AI analysis feels organic)
- Screen 12: No progress bar (paywall = standalone moment)
- Screens 13–17: Show "Step X of 5 · Setup" in teal label

### Free vs. paid state:
- If user chose free (Screen 12): Show 🔒 on Growth Ledger grid cells, Captain's Log, Memory Vault, Architect AI chat
- Trigger Day 3 streak upsell notification if they're on free tier

---

## VISUAL REFERENCE GUIDE

### What the app looks like (from screenshots):

**Card style:**
```
┌─────────────────────────────────────────┐  ← border: rgba(45,212,191,0.2)
│  ⬡  SECTION TITLE              ⓘ       │  ← teal icon, uppercase label
│  ─────────────────────────────────────  │  ← thin divider
│                                         │
│  LABEL:  Value text here                │  ← "LABEL:" in teal/muted, value in white
│  Sub-text in secondary color            │  ← #94A3B8
│                                         │
└─────────────────────────────────────────┘
  background: #0F1A1A
```

**Selected card state:**
```
┌─────────────────────────────────────────┐  ← border: #2DD4BF (full teal)
│  Content                            ✓  │  ← teal checkmark top-right
│                                         │
└─────────────────────────────────────────┘
  background: #0D2A2A (slightly lighter)
```

**AI chat bubble:**
```
⬡  ARCHITECT'S ANALYSIS

"Message content here in regular
white text, typewriter reveal..."

                              ⚑ REPORT
```

**Primary button:**
```
┌─────────────────────────────────────────┐
│         BUTTON LABEL →                  │
└─────────────────────────────────────────┘
background: #2DD4BF, text: #0A0A0A (dark), bold
```

**Secondary/ghost button:**
```
Continue with limited free access
```
*(just text, muted color, no border, centered)*

---

## TONE OF VOICE GUIDE

The app speaks like a no-BS personal trainer / military strategist, not a wellness coach.

**DO use:**
- "Build." "Execute." "Lock in." "Non-negotiable."
- Direct, short sentences.
- Challenge the user. Assume they can handle it.
- "I" for the AI Architect persona.
- Urgency without panic.

**DO NOT use:**
- "Amazing!" "Great job!" "Fantastic!"
- Passive voice.
- Soft, roundabout phrasing.
- Emojis in the AI Architect's speech (it speaks in pure text).
- Long explanations — be punchy.

---

## FINAL CHECKLIST

Before considering this complete, verify:
- [ ] All 17 screens are implemented in order
- [ ] User data from questions flows correctly into autofilled screens (13, 14, 15)
- [ ] AI messages on Screens 3, 10, 17 are genuinely dynamic (not hardcoded single strings)
- [ ] Screen 9 scanning animation plays correctly
- [ ] Screen 11 blur/lock effect works on preview cards
- [ ] Screen 12 paywall is shown only once (flag: `onboardingOfferShown = true`)
- [ ] Free tier path continues to Screen 13 after Screen 12
- [ ] Notification permission screen triggers OS native prompt
- [ ] All colors match the palette above
- [ ] Progress indicators show correctly per phase
- [ ] Screen 17 celebration animation triggers on entry
- [ ] The old onboarding flow is fully removed / replaced

---

*End of prompt. Feed this entire document into the AI and ask it to implement the onboarding flow as described.*
