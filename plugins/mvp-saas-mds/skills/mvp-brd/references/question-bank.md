# Question Bank

The 11 mandatory questions for Phase 1, plus adaptive follow-up patterns. Ask them **in order**. Don't move on until each answer is concrete enough to populate a BRD section.

Track progress visibly: "(N of 11) Topic:"

A BRD section is "writable" when its source answer:

- Names specifics, not categories ("Sara, a 32-year-old freelance accountant" — not "small business owner")
- Includes at least one concrete example, scenario, or number
- Doesn't require you (Claude) to invent things the user hasn't authorized

When in doubt, ask "can I write this section without inventing anything?" If no, follow up.

---

## 1. Identity

**Mandatory ask:** "What's the project called, and what's the one-line pitch — the sentence you'd use at a dinner table?"

**Probe if thin:**
- "Who would say that sentence — a user, an investor, or you?"
- "What's the working tagline? Five words or fewer."

**Pass when:** project name + a single sentence + a working tagline are all locked.

---

## 2. Problem & Vision

**Mandatory ask:** "Who hurts today, and how? Describe the painful moment the user has that this product fixes."

**Probe if thin:**
- "How are they solving it today — manually, with a competitor, by giving up?"
- "Why is now the right moment for this — what changed?"
- "What does success look like for *this MVP specifically*? Investor demo conversion? User signups? Qualitative feedback? Booked follow-up calls?"

**Pass when:** the pain is described as a *scene* (not an abstraction), and "success for this MVP" is measurable or at least observable.

---

## 3. Target Users & Personas

**Mandatory ask:** "Who is the *primary* user? Give me one persona — name them, job title, daily routine, what tools they use now."

**Probe if thin:**
- "Are there secondary personas who also matter for the demo?"
- "What's the persona's level of technical comfort?"

**Pass when:** at least one persona has a name, role, and a one-paragraph "day in the life" sketch.

---

## 4. Market & Business Model

**Mandatory ask:** "Where geographically does this play, and what's the intended revenue model — subscription, freemium, marketplace fee, one-time, ads, free with B2B sales motion?"

**Probe if thin:**
- "What's the pricing intent — tier structure, or single price?"
- "Who are the closest 2–3 alternatives or competitors? How is this different?"
- "What currencies should appear in the UI?"

**Pass when:** market geography + revenue model + (rough) pricing + closest competitor are all on record.

---

## 5. User Roles & Permissions

**Mandatory ask:** "What are the user roles in the system? For each, what can they do and see that the others can't?"

**Probe if thin:**
- "For each role, what's a realistic demo account name + email we'd put on the login card?"
- "Is there a 'God mode' / super-admin role, or is admin the top?"
- "Any role that's only visible to demo certain edge cases (a flagged user, a banned user)?"

**Pass when:** every role has (a) a name, (b) a one-line permission summary, and (c) a demo credential set ready for the login card.

---

## 6. Information Architecture

**Mandatory ask:** "What pages does this MVP need? Start with the obvious — landing page yes or no? Auth pages? Then list the main in-app pages, grouped by role."

**Probe if thin:**
- "Walk me through the critical user flow: a [persona] arrives, then does what, then what, then what?"
- "Any pages that exist for only one role?"
- "Any pages that need to look different per role on the same URL?"

**Pass when:** there's a complete page list grouped by (public / auth / app-per-role), plus 1–2 critical user flows described step-by-step.

---

## 7. Feature Inventory

**Mandatory ask:** "Sort features into three buckets: **must-have for the MVP demo**, **nice-to-have if time permits**, and **explicitly out of scope**. Be ruthless with the third bucket — what would distract from the core story?"

**Probe if thin:**
- "If we could only build three things, what would they be?"
- "Anything you've talked yourself into that we should talk you out of?"
- "Anything that 'feels' important but isn't part of the 3-minute demo?"

**Pass when:** all three buckets are populated, must-haves are 5–10 items, out-of-scope is non-empty.

---

## 8. Demo Data Strategy

**Mandatory ask:** "For the demo to feel lived-in, what entities need to exist with what volume? Users? Projects? Transactions? Posts? How far back should timestamps go?"

**Probe if thin:**
- "What does an *empty state* look like — do we ever want to show it, or is everything pre-seeded?"
- "What does a *high-volume* state look like — are there hero metrics we want to show that need impressive numbers?"
- "Any edge cases worth seeding — a flagged user, a refunded order, a long-running thread, a stale invitation?"

**Pass when:** entity list + volumes + time-spread + at least 1 special state (empty/error/high-volume) are defined.

---

## 9. Brand & Design

**Mandatory ask:** "Do you have a logo, color palette, and font choices ready? If yes, what's the path to the assets? If no, what's the vibe — corporate, playful, minimal, bold?"

**Probe if thin:**
- "Any reference apps whose look you admire?"
- "What's the tone of voice — formal, friendly, technical, witty?"
- "Photography or illustration style?"
- "Anything about your industry that demands a specific aesthetic?"

**Pass when:** logo path (or placeholder plan) + primary/accent colors + font intent + tone-of-voice are recorded.

---

## 10. Demo Script

**Mandatory ask:** "If I had 3–5 minutes to demo this to an investor, what's the walkthrough? Start at login, end at the close. Where are the wow moments?"

**Probe if thin:**
- "What's the single moment you want them to remember?"
- "What questions do you expect them to ask, and what visual answers them?"
- "Is there a stat or chart that should land hard?"

**Pass when:** a step-by-step demo flow exists with at least one called-out "wow" moment.

---

## 11. Language & i18n

**Mandatory ask:** "Languages: English only, Arabic only, or both (with RTL support)?"

**Probe if thin (only if 'both' selected):**
- "Which is the primary?"
- "Are any screens bilingual (both shown together) versus locale-switched?"
- "Should the demo default to one and let me switch, or pick based on browser locale?"

**Pass when:** language scope + RTL requirement are explicit.

---

## After the 11: adaptive deep-dives (medium depth)

Identify 2–4 areas where the answers were thin. Common culprits:

- **Demo data realism (Q8)** — often under-specified. Without volume and time-spread, the demo looks fake.
- **Investor demo script (Q10)** — easy to gloss over. Without a defined wow moment, the demo lands flat.
- **Out-of-scope list (part of Q7)** — needs hardening. Vague "we won't worry about X" is a future scope-creep trap.
- **Roles & permissions (Q5)** — if the user listed roles but didn't define what each *uniquely* does, the demo won't differentiate them.

Probe those areas more deeply before the gating check. 1–3 follow-up questions per weak area is the right ceiling — don't drill for the sake of drilling.
