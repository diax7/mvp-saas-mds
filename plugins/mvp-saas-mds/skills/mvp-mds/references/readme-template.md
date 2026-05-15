# README.md Template

This is the template for the `README.md` generated in each MVP project. Keep it short — this is for humans glancing at the repo (collaborators, the user themselves coming back in 3 months, occasionally an investor who asked to see the code).

**How to use this template:** Read this file. Everything below the horizontal rule is the content to write into `README.md`. Fill in `{{...}}` placeholders from the BRD.

---

# {{ProjectName}}

{{One-line pitch from BRD section 1}}

> 🚧 **This is an MVP for market testing.** It uses mock JSON data, browser localStorage for edits, and role-switching demo login cards. Not a production system — see `{{ProjectName}}_BRD.md` for the full spec.

## Quick start

```bash
{{install command — e.g., npm install or pnpm install}}
{{dev command — e.g., npm run dev}}
```

Open `http://localhost:3000` (or whichever port the dev server reports).

## Try the demo

The login page at `/login` has clickable role cards. Click any card to log in as that demo user — credentials auto-fill, no real auth happening.

| Role | What you'll see |
|---|---|
| {{Role 1}} | {{One-line summary}} |
| {{Role 2}} | {{One-line summary}} |
| {{Role 3}} | {{One-line summary}} |

## Reset the demo

When logged in, the dev menu (top-right) has a **"Reset demo"** button. Clicking it wipes `localStorage` and returns the app to clean seed data. Use this before each new demo session.

## Project docs

- `{{ProjectName}}_BRD.md` — full spec (long; the source of truth)
- `CLAUDE.md` — how Claude Code should work on this codebase
- `ARCHITECTURE.md` — folder layout, state flow, the JSON+localStorage pattern
- `DECISIONS.md` — key technical and product choices, with reasoning
- `ROADMAP.md` — phased feature plan
- {{`DEMO-DATA.md` — if generated, explains the seed strategy}}
- {{`BRAND.md` — if generated, holds the brand system}}

## Deploying

Push to Vercel for a shareable preview URL. No environment variables required.

```bash
vercel
```

The preview URL is what gets shared with users and investors.

## Tech stack

{{Pull from BRD section 10 — one-line summary.}}

## License

{{Private / TBD — MVPs typically don't need this in the README until they ship publicly.}}
