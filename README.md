# MVP-SaaS-MDs

A Claude Code plugin for building SaaS MVP websites with a consistent two-phase methodology.

- 🧠 **`/mvp-saas-mds:mvp-brd`** — Brainstorm an idea into a long, detailed Business Requirements Document
- 🛠️ **`/mvp-saas-mds:mvp-mds`** — Generate the working markdown files (CLAUDE.md, README.md, ARCHITECTURE.md, DECISIONS.md, ROADMAP.md) from that BRD

The MVPs this skill helps you build are intentionally lightweight: **mock JSON data + browser localStorage + role-switching login cards**. No real backend, no real auth, no production infrastructure. The goal is something that looks fully functional in a 5-minute demo to users or investors.

---

## Install

In Claude Code, run:

```
/plugin marketplace add diax7/mvp-saas-mds
/plugin install mvp-saas-mds@mvp-saas-mds
```

That's it. Two commands. Restart your Claude Code session (or run `/reload-plugins`) and the two skills are available.

To update later, run `/plugin marketplace update mvp-saas-mds`.

---

## Use

### Phase 1 — Brainstorm an idea into a BRD

In a fresh project directory:

```bash
mkdir my-new-mvp && cd my-new-mvp

# Optional: drop brand assets in BEFORE starting
mkdir brand
cp /path/to/logo.svg brand/
```

In Claude Code, run:

```
/mvp-saas-mds:mvp-brd
```

Claude walks you through **11 mandatory questions** in order — identity, pain, users, market, roles, pages, features, demo data, brand, demo script, languages — plus adaptive follow-ups where your answers are thin. It recommends a tech stack based on the project type. It confirms the explicit "we will NOT build this" list. It gates with a 14-section checklist and only writes the BRD on your explicit green light.

Output: `{{ProjectName}}_BRD.md`. If a BRD already exists, the next one auto-versions to `_v2`, `_v3`, etc. — your existing BRD is never overwritten.

### Phase 2 — Generate the supporting docs

When the BRD is ready, run:

```
/mvp-saas-mds:mvp-mds
```

Claude reads the BRD and generates:

| File | What it's for |
|---|---|
| `CLAUDE.md` | Claude Code auto-loads this in every future session on this project — sets the rules for how to work in the codebase |
| `README.md` | Project orientation for humans |
| `ARCHITECTURE.md` | Folder layout, state flow, the JSON+localStorage pattern |
| `DECISIONS.md` | ADR-style log of key choices and why |
| `ROADMAP.md` | Phased feature build order |

Optional based on BRD depth: `DEMO-DATA.md`, `BRAND.md`.

### Autonomous invocation

You don't have to type the slash commands. The skills also activate based on intent — e.g., saying *"let's brainstorm a new MVP"* triggers `mvp-brd` automatically; *"now let's scaffold the project docs"* triggers `mvp-mds`. Slash commands are useful when you want to be explicit.

---

## How it works (the methodology)

The skill is opinionated by design. The user's #1 problem before having this was inconsistency — ad-hoc brainstorming worked sometimes and went off-scope other times. This plugin enforces **the same methodology every time**:

- Same 11 mandatory questions, in order, every brainstorm
- Same 14-section BRD structure, every project
- Same explicit "we will NOT build this" list as a protected guardrail
- Same 5–7 markdown files generated for every project
- Same architectural pattern: mock JSON + localStorage + role-switching login cards

Two projects scoped with this skill should be browsable in the same way — same section numbers, same patterns, same discipline. That's the point.

---

## Customizing

The templates and question banks are in:

- `plugins/mvp-saas-mds/skills/mvp-brd/references/` (Phase 1 templates)
- `plugins/mvp-saas-mds/skills/mvp-mds/references/` (Phase 2 templates)

Fork this repo, edit any file in `references/`, push, and run `/plugin marketplace update mvp-saas-mds` to pull your changes. Common edits as your taste evolves:

- `references/question-bank.md` — add or remove mandatory questions
- `references/brd-template.md` — adjust the 14-section structure
- `references/tech-stack-recommendations.md` — update defaults as the ecosystem changes
- `references/no-over-engineering.md` — add things to your "we don't build this for MVPs" list
- `references/claude-md-template.md` — refine how Claude Code behaves in MVP projects

The skill's `SKILL.md` itself rarely needs editing — most adjustments live in the references.

---

## Folder structure

```
mvp-saas-mds/                              # This repo (also the marketplace)
├── .claude-plugin/
│   └── marketplace.json                   # Marketplace catalog
├── plugins/
│   └── mvp-saas-mds/                      # The plugin
│       ├── .claude-plugin/
│       │   └── plugin.json                # Plugin manifest
│       └── skills/
│           ├── mvp-brd/                   # Phase 1 skill
│           │   ├── SKILL.md
│           │   └── references/
│           │       ├── question-bank.md
│           │       ├── brd-template.md
│           │       ├── tech-stack-recommendations.md
│           │       └── no-over-engineering.md
│           └── mvp-mds/                   # Phase 2 skill
│               ├── SKILL.md
│               └── references/
│                   ├── claude-md-template.md
│                   ├── readme-template.md
│                   ├── architecture-template.md
│                   ├── decisions-template.md
│                   └── roadmap-template.md
└── README.md                              # This file
```

---

## License

MIT
