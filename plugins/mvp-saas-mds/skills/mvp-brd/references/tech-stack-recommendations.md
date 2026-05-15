# Tech Stack Recommendations

The skill is flexible — never lock the stack. But always offer a **concrete recommendation with brief reasoning**. The user accepts, modifies, or overrides; "what should I use?" should never be the user's question.

## Default (fits ~80% of SaaS MVPs)

- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Components:** shadcn/ui (copy-paste components, owned by the project)
- **Icons:** lucide-react
- **State:** React Context + custom hooks (escalate to Zustand only if state gets non-trivial)
- **Forms (when present):** react-hook-form + zod
- **Charts (when present):** recharts
- **Animations (when present):** framer-motion
- **Deploy:** Vercel (one-click, automatic preview URLs for sharing demos)

**Why this default is the default:**

- Next.js's file-based routing maps cleanly to the BRD's "pages by role" section — no router config to write.
- Tailwind + shadcn give a designed look without weeks of CSS work.
- TypeScript catches the kinds of bugs that ruin a live demo.
- Vercel preview URLs are how the user actually shares MVPs with investors. One push = one shareable link.

## When to deviate from the default

### Pure SPA, no SEO concerns, very simple app
**→ Vite + React + Tailwind + shadcn/ui**

Lighter than Next.js. Faster dev server start. Use when there's no marketing surface in the demo (app-only).

### Heavy content / marketing site that happens to have an app
**→ Astro for marketing pages + a React island for the app**

Only if the marketing surface is a meaningful part of the demo (e.g., investor pitch starts on the landing page and the content matters).

### Real-time-feel demo (live updates everywhere)
**→ Default + a fake WebSocket layer**

Don't use real WebSockets for an MVP. Simulate with `setInterval` pushing changes from seed data. Adds 30 lines of code, saves a week of backend.

### Mobile-first or near-native feel
**→ Default + a "PWA-ish" manifest, mobile-first Tailwind breakpoints**

Don't go React Native for an MVP unless the entire pitch is mobile. The friction isn't worth it for market testing.

### RTL / Arabic support required
**→ Default + `next-intl` + Tailwind's RTL plugin**

Configure RTL early — retrofitting it is painful. Use `next-intl` for locale routing; use Tailwind's RTL variants for layout flips.

## What to recommend per project type

| Project type | Suggested adjustments to default |
|---|---|
| B2B SaaS dashboard | Default. Lean on shadcn data tables and recharts. |
| Internal tool / admin panel | Default. Skip the landing page (app-only). |
| Marketplace (two-sided) | Default + clear separation of buyer/seller flows in the folder structure. |
| Content / community platform | Default + a basic CMS pattern in `seed.json` with rich text fields. |
| Analytics / reporting tool | Default + recharts upfront + a `lib/fake-data-gen.ts` for time-series generation. |
| AI-powered tool | Default + a `lib/fake-ai.ts` that returns canned responses with realistic delays. |
| E-commerce | Default + cart in localStorage + mock Stripe checkout modal. |
| Booking / scheduling | Default + a calendar component + seed slots across a believable date range. |
| Social / messaging app | Default + a faux real-time layer (setInterval pushing new "messages" from seed). |

## Things to ask before recommending

- "Will the demo include a marketing landing page, or app-only?" — affects framework choice
- "Are charts a major visual element?" — pre-install recharts
- "Any real-time-feel requirements?" — flag the fake-websocket pattern
- "Mobile?" — adjust responsive scope
- "RTL / Arabic?" — flag i18n setup

## How to present the recommendation

Make it concrete and brief. Example:

> "Based on this being a B2B dashboard with English + Arabic, I'd suggest:
> - Next.js 14 App Router + TypeScript + Tailwind + shadcn/ui
> - `next-intl` for the language switching + Tailwind RTL variants
> - recharts for the analytics views
> - Deploy to Vercel for shareable preview links
>
> Want to go with that, or swap anything?"

## What NOT to recommend for MVPs

These belong in `no-over-engineering.md`. Don't suggest them here. If the user asks, redirect to that file's "we are not building these" list.
