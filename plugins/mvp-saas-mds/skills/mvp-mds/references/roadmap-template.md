# ROADMAP.md Template

This is the template for the `ROADMAP.md` file generated in each MVP project. It groups features into phases derived from BRD section 7 (Feature Inventory).

**How to use this template:** Read this file. Everything below the horizontal rule is the content to write. Pull features from BRD section 7 and slot them into phases.

---

# Roadmap — {{ProjectName}}

> Source: `{{ProjectName}}_BRD.md` section 7 (Feature Inventory). This file is the **build order**.

## Phase 0 — Scaffolding (Day 1)

The foundation. Nothing in Phase 1 makes sense until these are in place.

- [ ] Project init ({{framework from BRD section 10}})
- [ ] Tailwind + shadcn/ui set up
- [ ] Brand tokens wired into Tailwind config (colors, fonts) per BRD section 9
- [ ] Logo placed in `brand/` and rendered in the header
- [ ] `data/seed.json` skeleton with all entity types from BRD section 8
- [ ] `lib/store.ts` (seed loading + localStorage overlay)
- [ ] `lib/auth.ts` (mock auth + `useAuth()` hook)
- [ ] `/login` page with one card per role (data from `seed.json`)
- [ ] Role-based redirects after login
- [ ] `RoleGuard` component for route protection
- [ ] "Reset demo" control in the dev menu
- [ ] {{i18n setup if BRD section 4 calls for both languages}}
- [ ] Deploy to Vercel; verify the preview URL works

## Phase 1 — Demo-critical features (must-have from BRD section 7)

Each item should map directly to something in the BRD's must-have bucket.

- [ ] {{Feature 1}} — references BRD section {{X}}
- [ ] {{Feature 2}} — references BRD section {{X}}
- [ ] {{Feature 3}}
- [ ] {{Feature 4}}
- [ ] {{Feature 5}}
- [ ] Full demo script (BRD section 12) walkable end-to-end without dead ends

**Definition of done for Phase 1:** Someone unfamiliar with the project can open the deployed Vercel URL, click through the BRD's demo script, and reach the wow moment without getting stuck on a broken or missing screen.

## Phase 2 — Nice-to-haves (if time permits)

These shouldn't block the first demo, but they sharpen the impression.

- [ ] {{Feature A from BRD's nice-to-have bucket}}
- [ ] {{Feature B}}
- [ ] {{Feature C}}

## Phase 3 — Polish pass (the day before the demo)

- [ ] Demo data realism review — does every screen feel lived-in?
- [ ] Brand consistency review — colors, spacing, voice
- [ ] Mobile pass {{if BRD calls for responsive}}
- [ ] RTL pass {{if BRD calls for Arabic}}
- [ ] Reset demo, walk through the full demo script, fix anything that feels off
- [ ] Final Vercel deploy

## Out of scope (do not build for the MVP)

See BRD section 7's "Explicitly out of scope" list. Resist all temptation, including:

- Real authentication
- Real database / API
- Real payments
- Real email
- Test frameworks
- CI/CD beyond Vercel defaults
- Monitoring / observability

If the user asks for any of these mid-build, push back gently and confirm before deviating. The mock layer is intentional.

## After the MVP — "make it real" notes

If user/investor validation succeeds and we decide to build the production version, the work to "make it real" sits in:

- **Real backend & DB** → replace `lib/store.ts` with real API calls. Component code mostly unchanged.
- **Real auth** → replace `lib/auth.ts` with the chosen provider (NextAuth, Clerk, Supabase Auth, etc.). The login page changes from cards to a real form.
- **Real payments** → integrate Stripe in the existing checkout UI. The UI scaffolding is already there.
- **Real email** → wire your provider into the existing notification triggers.
- **Test framework** → add Vitest + Playwright once features stabilize.
- **Monitoring** → add Sentry or equivalent.

The mock layer was designed so these swaps are **local, not global**. That's the whole point.
