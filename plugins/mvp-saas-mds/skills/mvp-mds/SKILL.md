---
name: mvp-mds
description: Generates the working markdown documentation files for an MVP project (CLAUDE.md, README.md, ARCHITECTURE.md, DECISIONS.md, ROADMAP.md, plus optional DEMO-DATA.md and BRAND.md) from an existing {{ProjectName}}_BRD.md file in the working directory. Use this skill whenever the user wants to set up project documentation for an MVP, scaffold the working markdowns, generate CLAUDE.md, create the project docs from a BRD, or set up Claude Code for a new MVP project. Requires a *_BRD*.md file in the current directory; uses the highest-numbered version if multiple exist. Pairs with the mvp-brd skill which produces the BRD that this skill consumes. Use even when the user doesn't explicitly say "scaffold" or "mds" — phrases like "now let's set up the project files," "generate the docs," or "make the CLAUDE.md" should trigger this.
---

# mvp-mds — BRD to Scaffold Markdowns

Phase 2 of the MVP-SaaS-MDs methodology. Reads an existing `{{ProjectName}}_BRD.md` (produced by the `mvp-brd` skill) and generates the working markdown files that Claude Code uses day-to-day on the project.

## What this skill produces

| File | Purpose | Always? |
|---|---|---|
| `README.md` | Human-facing project orientation | ✅ Always |
| `CLAUDE.md` | Claude Code's auto-loaded behavior guide for the project | ✅ Always |
| `ARCHITECTURE.md` | Folder layout, state flow, the JSON+localStorage pattern | ✅ Always |
| `DECISIONS.md` | ADR-style log of key technical/product choices | ✅ Always |
| `ROADMAP.md` | Phased feature plan derived from the BRD | ✅ Always |
| `DEMO-DATA.md` | Detailed demo data spec | 🟡 If BRD section 8 is rich |
| `BRAND.md` | Brand system | 🟡 If BRD section 9 is rich |

Each file is **lean** — these are working docs, not the BRD repeated. They cross-reference the BRD instead of duplicating it.

## Protocol

### Step 1 — Locate the BRD

Look for `*_BRD*.md` files in the current working directory. If multiple versions exist (`_v2`, `_v3`, etc.), use the highest-numbered one unless the user specifies otherwise. If no BRD exists, tell the user the `mvp-brd` skill (`/mvp-saas-mds:mvp-brd`) must run first.

### Step 2 — Read the BRD in full

Read every section. The BRD is the single source of truth — don't invent anything not present in it. If you find gaps where information is needed for a sub-doc but isn't in the BRD, ask the user before filling it in.

### Step 3 — Decide which optional files are warranted

- **`DEMO-DATA.md`** → generate if BRD section 8 is detailed enough to deserve its own file (complex entity relationships, specific seeded scenarios, edge cases worth documenting).
- **`BRAND.md`** → generate if BRD section 9 has a rich color/typography/voice system worth a dedicated home.

If neither qualifies, just produce the 5 core files.

### Step 4 — Confirm with the user

Before writing anything, show the user the list of files about to be generated and get an explicit green light. Don't auto-write.

### Step 5 — Generate the files

Use the templates in this skill's `references/` folder. Generate in this order (each has a corresponding template):

1. `README.md` — uses `references/readme-template.md`
2. `CLAUDE.md` — uses `references/claude-md-template.md` (**most important** — Claude Code auto-loads this in every future session on this project, so it sets behavior for all future work)
3. `ARCHITECTURE.md` — uses `references/architecture-template.md`
4. `DECISIONS.md` — uses `references/decisions-template.md`
5. `ROADMAP.md` — uses `references/roadmap-template.md`
6. `DEMO-DATA.md` — generate only if warranted (no template — derive structure from BRD section 8)
7. `BRAND.md` — generate only if warranted (no template — derive structure from BRD section 9)

For each template:
- Read the template file
- Everything below the horizontal rule (`---`) is the structure to write
- Fill all `{{...}}` placeholders from the BRD
- Don't leave placeholders unfilled — if information is missing, ask the user

### Step 6 — Present the generated files

List what was generated. Give a one-line note for each on what it's for and when to consult it during day-to-day work. Highlight that `CLAUDE.md` auto-loads in Claude Code, so future sessions on this project already know the rules.

---

## Reference files (in this skill's `references/` folder)

- `claude-md-template.md` — generates the project's CLAUDE.md
- `readme-template.md` — generates the project's README.md
- `architecture-template.md` — generates ARCHITECTURE.md
- `decisions-template.md` — generates DECISIONS.md
- `roadmap-template.md` — generates ROADMAP.md

---

## Operating principles

**The BRD wins.** If the BRD says something, that's what goes in the sub-docs. If it's silent, ask the user — don't invent.

**Lean over comprehensive.** Sub-docs aren't BRD copies. Cross-reference the BRD ("see section 7") rather than duplicating its content.

**Consistency over cleverness.** Every project gets the same 5 (or 7) files in the same order with the same structure. Future-the-user should be able to look at any MVP project and find the same information in the same place.

**Don't auto-write.** Always confirm with the user before generating files.
