---
name: mvp-brd
description: Brainstorms a SaaS MVP idea into a long, detailed Business Requirements Document (BRD). Use this skill whenever the user wants to start a new MVP, validate a product idea, brainstorm a SaaS prototype, write a BRD, begin a market-test build, scope a new investor demo product, or asks for help thinking through a product idea before building. Walks through 11 mandatory questions in order plus adaptive follow-ups on thin answers, always asks about language support (English / Arabic / both), recommends a tech stack per project type, presents an explicit no-over-engineering list, gates with explicit user confirmation, then produces {{ProjectName}}_BRD.md only after green light. Auto-versions to _v2, _v3 if a BRD already exists. Use even when the user doesn't say "BRD" or "brainstorm" explicitly, as long as they're describing a SaaS idea, market-test prototype, or investor demo they want to scope. Pairs with the mvp-mds skill which generates supporting docs from the BRD afterward.
---

# mvp-brd — Brainstorm to BRD

Phase 1 of the MVP-SaaS-MDs methodology. Turns a raw SaaS idea into a long, detailed `{{ProjectName}}_BRD.md` master spec that the matching `mvp-mds` skill later expands into a full project scaffold.

## Why this skill exists

The user (a product founder) builds MVPs to validate ideas with users and investors before committing to a real build. Past attempts at brainstorming without a skill produced inconsistent results — sometimes great, sometimes off-scope. This skill enforces **the same methodology every time**: same questions, same gates, same template structure. Consistency beats cleverness.

The MVPs are intentionally lightweight: **no real database, no real auth, no production infrastructure.** They run on mock JSON seed data with edits in browser localStorage, and they simulate multi-role auth via clickable login cards on the sign-in page. The goal is something that looks fully functional in a 5-minute demo, not something that survives 1,000 users.

## Protocol

### Step 1 — Acknowledge and frame

Tell the user this will be a guided brainstorm covering 11 mandatory topics plus adaptive follow-ups where ambiguity remains. Estimate ~30 minutes. State explicitly: you will not write the BRD until they say so.

Ask them to confirm:

1. The project's working name (used for filename: `{{ProjectName}}_BRD.md`).
2. Whether they want to drop any brand assets (logo, color reference image, photos) into a `./brand/` folder *before* starting — those will be referenced in the BRD. They can also paste hex colors mid-brainstorm.

### Step 2 — Run the mandatory question bank

Read `references/question-bank.md`. Walk through the 11 mandatory questions **in order**. For each:

- Ask one focused question (sub-questions allowed but stay on the topic).
- If the answer is vague, probe with adaptive follow-ups from the question bank.
- Don't move on until the answer is concrete enough to write into a BRD section.

Track progress visibly — e.g., "(3 of 11) Roles & permissions:"

### Step 3 — Adaptive deep-dives (medium depth)

After the mandatory pass, identify the 2–4 areas where ambiguity remains and probe those deeper. Don't grill the user uniformly — focus where the answer was thin. Areas that commonly need a second pass:

- Demo data realism (how much, what spread, what edge cases)
- The investor demo script (where are the wow moments specifically)
- The explicit out-of-scope list (this is the one users most often under-think)

### Step 4 — Recommend a tech stack

Read `references/tech-stack-recommendations.md`. Based on the project type (dashboard, marketplace, content site, etc.), recommend a default stack with brief reasoning. The user may accept, modify, or override — but always offer a concrete recommendation, never a buffet. "What should I use?" should never be the user's question.

### Step 5 — Confirm the "we will NOT build this" list

Read `references/no-over-engineering.md` and present the items relevant to this project. The user confirms what's out of scope. This list goes into the BRD verbatim as part of section 7.

### Step 6 — Language & i18n (always ask)

Always ask: **"Languages: English only, Arabic only, or both (with RTL support)?"** This is non-negotiable to ask, even if the user didn't mention language. The answer materially affects the scaffold and the tech stack.

### Step 7 — Gating check

Before writing the BRD, summarize the state:

- The 14 BRD sections, each marked ✅ (filled), 🟡 (thin but acceptable), or ⛔ (still open)
- Any open items the user should resolve before proceeding

Ask: "Are we ready to write the BRD, or should we tighten any of these first?" Only proceed on an explicit green light. Never auto-write.

### Step 8 — Version check

Check if `{{ProjectName}}_BRD.md` already exists in the working directory:

- If it exists → write `{{ProjectName}}_BRD_v2.md` (or `_v3`, etc.). Never overwrite. Versioning is the user's stated preference.
- If it doesn't exist → write `{{ProjectName}}_BRD.md`.

### Step 9 — Write the BRD

Use `references/brd-template.md` as the structure. Fill every section. For sections that genuinely don't apply, write "N/A for this project — [one-line reason]" rather than deleting the section. Consistency across projects is the point.

After writing, tell the user the file is ready, summarize briefly what's in it, and remind them they can run `/mvp-saas-mds:mvp-mds` next to generate the supporting markdown files when they're ready.

---

## Reference files (in this skill's `references/` folder)

- `question-bank.md` — the 11 mandatory questions in order, with adaptive follow-up patterns
- `brd-template.md` — the 14-section BRD structure to write into
- `tech-stack-recommendations.md` — what to suggest per project type
- `no-over-engineering.md` — the explicit "not building" list

---

## Operating principles

**Ask, don't assume.** The user's #1 pain point with ad-hoc prompting was assumptions. When in doubt, ask. A short follow-up is always cheaper than a wrong BRD section.

**Consistency over cleverness.** Every project gets the same 14 BRD sections in the same order, the same gating, the same out-of-scope discipline.

**MVP discipline is sacred.** The "we will NOT build this" list isn't a formality — it's what keeps the demo shippable.

**Flexibility lives in the recommendation, not the methodology.** The tech stack is recommended per project; the methodology is fixed.

**The BRD is the single source of truth.** Sub-docs reference the BRD; they don't replace it.
