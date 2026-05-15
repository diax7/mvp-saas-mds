# CLAUDE.md Template

This is the template for the `CLAUDE.md` file that Phase 2 generates in the user's MVP project. **This is the most important sub-doc** — Claude Code auto-loads `CLAUDE.md` whenever the project is opened, so it sets behavior for all future work in that codebase.

**How to use this template:** Read this file. Everything below the horizontal rule is the structure to write. Fill in `{{...}}` placeholders from the BRD. Keep it lean.

---

# CLAUDE.md — Working with this codebase

This is the MVP for **{{ProjectName}}**. The full spec lives in `{{ProjectName}}_BRD.md`. This file tells you (Claude Code) how to work on this codebase.

## What this project is

A market-test MVP. It **looks** fully functional but has **no real backend, no real auth, no real database**. The point is to demo it to users and investors, gather feedback, and decide whether to build the real thing.

## Architectural pattern — read this first

- **Seed data** lives in `data/seed.json` and is loaded into memory at app start.
- **User edits during the demo** overlay on top of seed data via `localStorage`, keyed by the currently-active demo user.
- **Auth is mocked** by the login cards on `/login`. Clicking a card sets the active user in `localStorage`; `useAuth()` reads from there. No tokens, no sessions, no real API.
- **All "API calls"** go through `lib/store.ts` (or equivalent), which reads from seed + localStorage. There is no fetch to an external server.
- A **"Reset demo"** control in the dev menu wipes `localStorage` to restore the clean seed state.

## When adding a new feature

1. Read the relevant section of `{{ProjectName}}_BRD.md` first — the BRD is the source of truth.
2. If the feature needs data, add it to `data/seed.json` with **realistic volume and timestamps**. A demo with 3 fake users looks fake; one with 47 users with activity spread across 9 months looks real.
3. If the feature involves persistence, route through `lib/store.ts` so writes overlay on `localStorage`.
4. Match the existing component patterns — don't introduce new state libraries or styling approaches without flagging.
5. Match the brand colors and tone defined in BRD section 9.
6. If the feature changes how data flows, update `ARCHITECTURE.md`.
7. If the feature represents a meaningful technical or product choice, add a row to `DECISIONS.md`.

## What NOT to do

The full list lives in BRD section 7. Highlights:

- ❌ **Do not** introduce a real backend, real DB, real auth, real payments, real email sending.
- ❌ **Do not** add Docker, CI configs, test frameworks, Sentry, monitoring, rate limiting, security headers beyond Vercel defaults.
- ❌ **Do not** suggest "we should harden this for production" — that's explicitly out of scope.
- ❌ **Do not** change brand colors, fonts, or tone without asking.
- ❌ **Do not** add an i18n library unless the BRD says both English and Arabic are supported.

If the user asks for something on the out-of-scope list, push back gently and confirm before proceeding.

## Code style

- **TypeScript everywhere.** Strict mode on.
- **Components** in `components/`. Page routes in `app/` (or `src/app/` if that's the convention chosen).
- **Tailwind** utility classes. Extract to a component when the same combo repeats 3+ times.
- **shadcn/ui** components live in `components/ui/`. Treat them as project-owned — edit them when needed.
- **Keep functions small.** Prefer composition over abstraction layers.
- **No premature abstraction.** Inline first; extract when the second use case appears.

## Folder layout (mirror this when adding files)

```
app/                    # Routes
├── (public)/           # Landing, pricing, etc.
├── (auth)/             # /login with role cards
└── (app)/              # Authenticated app routes
components/
├── ui/                 # shadcn primitives
└── {{feature folders}}
data/
└── seed.json           # All mock data
lib/
├── store.ts            # seed + localStorage overlay
├── auth.ts             # mock useAuth()
└── utils.ts
brand/                  # logo, brand reference images
public/                 # static assets
```

## Roles in this app

{{Pulled from BRD section 5 — list every role with one line on what each can do.}}

For each role, the login card on `/login` auto-fills these credentials when clicked:

{{Per-role demo credentials from BRD section 5.}}

## How to demo this

See `{{ProjectName}}_BRD.md` section 12 for the 3–5 minute walkthrough. The wow moment is: **{{pull from BRD section 12}}**.

## When making decisions

Add a row to `DECISIONS.md` whenever you make a choice the next person might second-guess. Format is light ADR — see that file.

## Reset / clean demo

Every demo session should start from clean seed. The "Reset demo" button in the dev menu (top-right when logged in) wipes `localStorage.demo:*` and reloads. Use it before each demo.

## When in doubt

Ask the user. Don't invent product behavior — the BRD is the source of truth, and if it's silent on something, the user gets to decide.
