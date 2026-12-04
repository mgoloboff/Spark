# Deck Copy — Spark

---

## Slide 1 — The Problem

**Headline:**
A person needs to make an important decision — in a field they don't know, with people they've never met — alone.

**Three observations:**

**No language.**
They know what they want to achieve. They don't know what it's called.

**No reference point.**
Price, quality, what to expect — no baseline to compare against.

**No one to ask.**
No mentor. No "someone who's done this before." Just an empty search bar.

*This is the moment we're designing for.*

---

## Slide 2 — Who

**Headline:**
Shira, 32. Opening a bakery next month.

She's been baking for friends for years. This is her first real business. Zero experience with freelancers.

**The journey:**

> Opens Fiverr. Empty search bar.
> "Logo? Branding? Graphic design?"
>
> Types "logo." 2,000 results. $5 to $500.
>
> Everything looks the same. No way to compare.
>
> Finds one. "Style references? Deliverables?"
>
> Closes the app. "Maybe tomorrow."

**Her job to be done:**
"Help me start looking like a real business — without feeling stupid for not knowing what to ask."

*"I didn't trust myself at first. Someone convinced me to go in a more 'gender neutral' direction, and I ended up with blue and brown business cards that didn't feel like me at all."*
— Tessa, bakery owner

---

## Slide 3 — Why Now

**Headline:**
The pattern has already been proven.

**Visual:** Three screenshots side by side
- Thumbtack (2026)
- ChatGPT Shopping (Nov 2025)
- Amazon Rufus (2024)

*"Instead of asking homeowners to turn their problem into the right keywords, we've replaced traditional search altogether."*
— Thumbtack CEO, 2026

Nobody has done it for creative services.

---

## Slide 4 — The Bet

**Headline:**
Walk in with a goal. Walk out with a plan.

**Before:**
User → empty search bar → 500 results → confusion

**After:**
"I'm opening a bakery" → AI understands → 3 people, with reasons

**Key insight:**
Most people know their goal. They don't know what it's called.

| They know | They don't know |
|---|---|
| "I want it to look professional" | "I need a brand identity designer" |

---

## Slide 5 — The Design

**Headline:**
Spark

**Sub:**
One conversation. From fuzzy to found.

**Moments in the conversation:**
1. "Tell me about your business"
2. AI maps what a business like yours needs — you check off what's still on your list
3. Preview of top matches — then 3 questions to narrow to the right one
4. One clear recommendation — with a drafted first message, ready to send
5. Seller receives a structured brief, ready to quote

---

## Slide 6 — What I Left Out

**Scope:**
Entry → Conversation → Recommendations → Committed.

**Out of scope:**
Brief writing form / Payment / Post-order (delivery, revisions, reviews)

**Why:**
The problem is "no guide." The solution is the guide — up to the moment they've committed. What comes after is a different problem.

**The tradeoffs I'm making consciously:**
- This requires the user to start a conversation. Not everyone will.
- If the first recommendation feels wrong, trust breaks fast.
- The AI has to be right enough on the first try.

**How we'd know it worked:**

| Metric | Signal |
|---|---|
| Brief send rate | Did they go from conversation → first message to a seller? (target: >35%) |
| Seller reply rate (48h) | Is Lexi sending quality leads? (target: >70%) |
| Session time | Is it too long? (guardrail: ≤4 min) |

North Star: **% of first-time buyers who send a brief in the same session they started a conversation.**

**Entry point (assumed):**
Spark lives alongside Fiverr's existing search — accessible to new users from the homepage. Existing buyers can still search directly. This isn't a replacement; it's a guided lane for people who don't know what to search for.

**Assumption:**
I assumed a registered user. Ideally, registration would happen in Gen UI too — same conversational flow, no form break. We're not there yet. For this demo, I dropped it.

---

## Slide 7 — AI's Role

**Headline:**
Where AI helps. Where it doesn't. What if it's wrong.

**AI helps when:**
The user knows their goal but not the solution. AI translates "I want it to look professional" into the right service category, maps what this business needs, and explains why each recommendation fits. Matching weights: service category, niche experience (food & beverage), project scale, and seller response history.

**AI steps back when:**
The decision is the user's. AI presents 3 options with reasons — the user chooses. After the match, it's human to human. AI doesn't negotiate, doesn't price, doesn't deliver.

**When AI is wrong:**
Every moment has an exit. "This doesn't feel right" takes the conversation back. The user can refine, redirect, or browse manually. The system doesn't double down.

---

## Slide 8 — How I Used AI

**Headline:**
I built this with AI. Here's where it helped, and where it didn't get it.

**Tools:**
Claude Code (research, copy, prototype build), Figma Make (design)

**What AI did well:**
Research synthesis, writing copy, building the prototype fast.

**Where AI kept pulling back:**
At every stage of building, AI reverted to the same thing — a bot. Structured messages, numbered steps, formal tone. The feel of a real conversation had to be re-introduced at each step.

**Where AI didn't grasp the concept:**
Gen UI didn't come naturally. AI kept returning text where I wanted interface — a list instead of a carousel, a question instead of a grid. I had to be specific each time: not "add a chip," but "here, instead of a sentence, the user sees this."

**What I didn't hand to AI:**
The emotional logic — what Shira needs to feel at each moment. That I held myself. AI can execute a step. It can't decide whether this is the right moment to slow down, or to let her breathe before showing the results.
