# BRD Template

This file is the template for the `{{ProjectName}}_BRD.md` file produced at the end of Phase 1.

**How to use this template:** Read this file. Everything below the horizontal rule is the structure to write. Fill in `{{...}}` placeholders with the user's answers from the brainstorm. For sections that genuinely don't apply, write `N/A for this project — [one-line reason]` rather than deleting the section — consistency across projects is the point.

---

# {{ProjectName}} — Business Requirements Document

> Single source of truth for {{ProjectName}}. All other project docs derive from this file.  
> **Version:** {{v1 / v2 / etc.}} • **Drafted:** {{YYYY-MM-DD}} • **Status:** Draft

---

## 1. Project Identity

- **Name:** {{ProjectName}}
- **Tagline:** {{Five words or fewer}}
- **One-line pitch:** {{The dinner-table sentence}}

**Working hypothesis:** {{One paragraph: what we believe is true about the market that, if confirmed by the MVP, would justify building the real thing.}}

---

## 2. Problem & Vision

### The pain

{{Describe the painful scene the user lives through today. Not an abstraction — a moment. Example: "Every Friday, Sara opens 12 browser tabs to reconcile her clients' invoices, copies numbers into a spreadsheet, and emails the result to each client one at a time. The whole thing takes 4 hours and she dreads it."}}

### How it's solved today

{{Manual workaround, competitor product, or acceptance of the pain.}}

### Why now

{{What changed in the market, technology, regulation, or user behavior that makes this the right moment.}}

### Success criteria for THIS MVP

{{What does winning the MVP test look like? Specific and observable. Examples: "10 of 15 demoed users say they'd pay for the v1," "3 investors agree to a follow-up call," "we collect 50 email signups from a single Product Hunt launch."}}

---

## 3. Target Users

### Primary persona: {{Name}}

- **Role / title:** {{...}}
- **Day in the life:** {{One paragraph}}
- **Current tools:** {{...}}
- **Technical comfort:** {{Low / Medium / High}}
- **What they'd say about this pain if asked:** {{An imagined quote}}

### Secondary personas

{{Same structure as above, briefer. Or "None for the MVP — focus is on the primary persona."}}

---

## 4. Market & Business Model

- **Geography:** {{...}}
- **Languages:** {{English only / Arabic only / Both (RTL supported)}}
- **Currencies shown in UI:** {{...}}
- **Revenue model:** {{Subscription / Freemium / Marketplace fee / One-time / Ads / B2B sales motion}}
- **Pricing intent:** {{Tier names and rough price points — for UI display, not real billing}}
- **Closest alternatives:**
  - {{Competitor 1 — one-line differentiator}}
  - {{Competitor 2 — one-line differentiator}}
- **Why we'll win (working theory):** {{...}}

---

## 5. User Roles & Permissions

> Each role gets a clickable login card on the sign-in page. Clicking auto-fills credentials and logs in as that role. No real auth.

| Role | What they can do | What they can see (uniquely) | Demo credentials (login card) |
|---|---|---|---|
| {{Role 1}} | {{...}} | {{...}} | `{{email}}` / `{{password}}` |
| {{Role 2}} | {{...}} | {{...}} | `{{email}}` / `{{password}}` |
| {{Role 3}} | {{...}} | {{...}} | `{{email}}` / `{{password}}` |

---

## 6. Information Architecture

### Public / marketing pages

- {{Landing page — yes/no}}
- {{Pricing — yes/no}}
- {{About / Contact — yes/no}}
- {{Other public pages...}}

### Auth pages

- Sign-in page with role-switch login cards (always present)
- {{Sign-up — usually no for MVP, listed explicitly}}
- {{Forgot password — almost always no, listed explicitly}}

### App pages — grouped by role

**{{Role 1}}**
- `/{{route}}` — {{purpose}}
- `/{{route}}` — {{purpose}}

**{{Role 2}}**
- `/{{route}}` — {{purpose}}

### Critical user flows

1. **{{Flow name}}** — {{Step-by-step: persona arrives, clicks X, sees Y, does Z, ends at W.}}
2. **{{Flow name}}** — {{...}}

---

## 7. Feature Inventory

### Must-have (the MVP demo would fail without these)

- {{...}}
- {{...}}
- {{...}}

### Nice-to-have (if time permits — not required for the demo to land)

- {{...}}
- {{...}}

### Explicitly out of scope (we are NOT building these — protected list)

> This list is sacred. Resist scope creep. See `references/no-over-engineering.md` for the standard MVP exclusions, plus any project-specific items added below.

- Real authentication (passwords, sessions, OAuth) — use login-card mock
- Real database / backend API — use `data/seed.json` + localStorage
- Real payment processing — mock "Pay" buttons with success modals
- Real email sending — toast confirmations only
- {{Project-specific exclusions...}}

---

## 8. Demo Data Strategy

### Entities to seed

| Entity | Volume | Notes |
|---|---|---|
| {{Users}} | {{e.g., 50, spread across roles}} | {{Realistic names + avatars}} |
| {{Projects}} | {{...}} | {{...}} |
| {{Transactions / Posts / Items}} | {{...}} | {{...}} |

### Timestamp spread

{{e.g., "Activity spread over the past 9 months, weighted toward the last 30 days to make dashboard charts look healthy. Most recent activity within the last 24 hours so 'just now' / 'X minutes ago' labels appear naturally."}}

### Special states to include

- **Empty state visible somewhere?** {{Yes/No — which screen}}
- **High-volume hero metrics?** {{Yes/No — which entity, what number}}
- **Edge cases worth seeding:** {{flagged user, refunded order, long thread, abandoned cart, etc.}}

### Edit & persistence pattern

- Seed data lives in `data/seed.json` (loaded at app start)
- User edits during the demo persist to `localStorage`, keyed by the active demo user
- A "Reset demo" control in the dev menu wipes localStorage to restore the clean seed state

---

## 9. Brand & Design System

### Logo

- **Path:** `./brand/logo.{{svg|png}}`
- **Variants available:** {{light / dark / mark-only — list what exists}}

### Color palette

- **Primary:** `#{{...}}` — {{usage notes}}
- **Secondary:** `#{{...}}` — {{...}}
- **Accent:** `#{{...}}` — {{...}}
- **Neutrals:** {{scale or specific values}}
- **Semantic:** success `#...` / warning `#...` / danger `#...` / info `#...`

### Typography

- **Headings:** {{font family + weights}}
- **Body:** {{font family + weights}}
- **Mono (if needed):** {{...}}

### Photography & imagery

{{Stock-style references, illustration style, or sourcing rules — e.g., "Unsplash with the filters: people, working, natural light"}}

### Tone of voice

{{Formal / Friendly / Technical / Witty — with one example sentence in that voice.}}

### Reference apps

{{Apps whose UX or visual style we're drawing inspiration from.}}

---

## 10. Tech Approach (Intentionally Light)

- **Framework:** {{Next.js 14+ App Router / Vite + React / Astro / other}}
- **Language:** TypeScript (default)
- **Styling:** Tailwind CSS + {{shadcn/ui / custom components}}
- **Icons:** {{lucide-react}}
- **State management:** {{React Context + custom hooks / Zustand — smallest thing that works}}
- **Data layer:** seed JSON at `data/seed.json`; edits overlay in `localStorage` via a small `useStore()` hook
- **Auth:** mock `useAuth()` reading the current demo user from `localStorage`; login cards on `/login` populate this
- **i18n:** {{none / next-intl / etc., per section 4}}
- **Charts (if needed):** {{recharts}}
- **Forms (if needed):** {{react-hook-form + zod}}
- **Deploy target:** {{Vercel — the cheapest path to a shareable preview URL}}

---

## 11. Non-functional Concerns (MVP-appropriate)

- **Responsive scope:** {{Desktop only / Desktop + mobile / Mobile-first}}
- **Accessibility floor:** Semantic HTML, keyboard navigation works, color contrast meets WCAG AA. No screen-reader testing required for MVP.
- **i18n / RTL:** {{Per section 4}}
- **Performance:** "Feels snappy." No formal budget. Lazy-load heavy routes if obvious.
- **Browser support:** Modern Chrome, Safari, Firefox (last 2 versions). Don't worry about older browsers.

---

## 12. Investor / User Demo Script

A 3–5 minute walkthrough:

1. **Open** — {{Where do we start? Login page? Pre-logged-in dashboard?}}
2. **Set the scene** — {{What does the demo'd user "want to do today"?}}
3. **The core flow** — {{Step by step}}
4. **The wow moment** — {{The one screen or action that should make them lean forward. Call it out by name.}}
5. **The close** — {{Where do we end? A summary screen? A "you've just saved 4 hours" stat?}}

**Anticipated questions and the visual that answers them:**

- "How does X work?" → show {{page Y}}
- "What about [edge case]?" → show {{page Z's empty/edge state}}
- "How does this scale?" → show {{the high-volume hero metric on the admin view}}

---

## 13. Risks, Assumptions & Open Questions

### Assumptions we're making

- {{...}}
- {{...}}

### Risks if assumptions are wrong

- {{...}}

### Open questions to resolve before Phase 2 (or before real build)

- {{...}}

---

## 14. Decisions Log

Key choices made during this brainstorm and the reasoning. Seeds the eventual `DECISIONS.md`.

| # | Decision | Reasoning | Date |
|---|---|---|---|
| 1 | Use mock JSON + localStorage instead of a real backend | This is an MVP for market testing; real persistence adds weeks for no demo benefit | {{date}} |
| 2 | Role-switching via login cards instead of real auth | Fastest path to demoing multi-role scenarios; no auth library complexity | {{date}} |
| 3 | {{Framework choice}} | {{Why}} | {{date}} |
| 4 | {{Styling choice}} | {{Why}} | {{date}} |
| 5 | {{Project-specific decision}} | {{...}} | {{...}} |

---

*End of BRD. Run `/mvp-saas-mds:mvp-mds` (Phase 2) to generate the supporting project documentation files.*
