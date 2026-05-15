# DECISIONS.md Template

This is the template for the `DECISIONS.md` file generated in each MVP project. It's a lightweight ADR (Architecture Decision Record) log.

**How to use this template:** Read this file. Everything below the horizontal rule is the content to write. Seed the initial rows from BRD section 14 + the tech stack choices in BRD section 10.

---

# Decisions — {{ProjectName}}

A running log of meaningful choices. One row per decision. When a future maintainer (including future-you) might second-guess a choice, it belongs here with its reasoning.

## Active decisions

| # | Decision | Reasoning | Date | Status |
|---|---|---|---|---|
| 1 | Mock data (`data/seed.json`) + `localStorage` overlay instead of a real DB | This is an MVP for market testing. A real DB adds weeks for zero demo benefit. The mock pattern is local enough to swap later. | {{date}} | Active |
| 2 | Role-switching via clickable login cards instead of real auth | Fastest path to demoing multi-role scenarios. No auth library, no tokens, no sessions. Cards on `/login` set `demo:currentUser` in localStorage. | {{date}} | Active |
| 3 | {{Framework: e.g., Next.js 14 App Router}} | {{Why: e.g., file-based routing maps cleanly to the BRD's pages-by-role structure; Vercel preview URLs make sharing demos one-click}} | {{date}} | Active |
| 4 | {{Styling: e.g., Tailwind + shadcn/ui}} | {{Why: e.g., designed look without weeks of CSS; shadcn components owned by the project so we can edit freely}} | {{date}} | Active |
| 5 | {{Language: TypeScript}} | {{Why: catches the bugs that ruin live demos; the friction is worth it even for an MVP}} | {{date}} | Active |
| 6 | {{Deploy: Vercel}} | {{Why: free tier covers MVP traffic; auto preview URLs are how demos actually get shared}} | {{date}} | Active |
| 7 | {{i18n: pull from BRD section 4}} | {{Why: matches the target market}} | {{date}} | Active |
| 8 | {{Project-specific decision from BRD section 14}} | {{...}} | {{...}} | Active |

## When to add a row

- A technology choice the next maintainer (or future-you) might second-guess.
- A trade-off where the other option was reasonable.
- A scope cut that someone might be tempted to re-litigate ("should we add Stripe?" → there should be a row saying why we haven't).
- A non-obvious code pattern (e.g., why state lives where it lives).

## When to mark a row Superseded

When a later decision overrides this one:

1. Change the row's `Status` from `Active` to `Superseded by #N`.
2. Add the new row with its own reasoning.
3. Don't delete the old row — the history matters.

## Format tips

- **Decision** column: one sentence, what you did, not what you considered.
- **Reasoning** column: 1–2 sentences, why this over the alternatives. If the alternative is interesting, name it.
- **Date** column: ISO format (YYYY-MM-DD).
- Keep the file flat — if it grows past ~30 rows, that's probably fine for an MVP; if it grows past 80, consider splitting into "Active" and "Historical" tables.
