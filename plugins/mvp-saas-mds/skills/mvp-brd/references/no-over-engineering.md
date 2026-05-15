# What We Are NOT Building (for MVPs)

This list exists so the skill can present it during Phase 1 Step 5, and so it lands verbatim in BRD section 7's "Explicitly out of scope" subsection. **It's a protected list.**

If the user wants any of these mid-build, push back gently:

> "That's on the no-over-engineering list — building it real would add significant time without strengthening the demo. The mock version we have already conveys the idea. Want to keep it mocked, or do you have a specific reason to invest in the real version now?"

Almost always the answer is "keep it mocked." Sometimes there's a legitimate reason. Either way: confirm before deviating.

## Auth & users
- ❌ Real authentication (no password hashing, sessions, JWTs, OAuth)
- ❌ Real sign-up / forgot-password / email verification flows
- ❌ Multi-factor auth
- ❌ Real user invitations via email
- ✅ Login cards on `/login` that auto-fill demo credentials per role
- ✅ "Sign out" that clears `localStorage.demo:currentUser` and redirects

## Data & persistence
- ❌ Real database (no Postgres, MongoDB, Supabase, Firebase, PlanetScale)
- ❌ Real backend API (no Express, Hono, Fastify, no API routes hitting a DB)
- ❌ Database migrations, ORM setup, schema versioning
- ❌ Caching layers (Redis, etc.)
- ✅ `data/seed.json` loaded at app start
- ✅ User edits overlay in `localStorage`, keyed per demo-user
- ✅ A "Reset demo" button in a hidden dev menu

## Payments
- ❌ Real Stripe / PayPal / Adyen integration
- ❌ Real webhooks, receipts, tax handling, refund flows
- ❌ Subscription billing engines
- ✅ Mock "Pay now" buttons that show a success modal after a fake delay
- ✅ A receipt screen built from seed data

## Email & notifications
- ❌ Real email sending (no SendGrid, Resend, Postmark, Mailgun)
- ❌ Real push notifications
- ❌ Real SMS
- ✅ Toast confirmations: "We've emailed you the receipt" (nothing actually sent)
- ✅ An in-UI "Notifications" panel populated from seed.json

## Infrastructure & ops
- ❌ Dockerfile, docker-compose
- ❌ CI/CD pipelines beyond Vercel's defaults (no custom GitHub Actions)
- ❌ Monitoring / observability / error tracking (no Sentry, Datadog, LogRocket)
- ❌ Rate limiting, DDoS protection, WAF
- ❌ Multi-environment configs beyond Vercel's built-in preview/prod
- ❌ Custom logging frameworks
- ✅ Deploy to Vercel for a shareable demo URL

## Testing
- ❌ Unit test framework setup (no Jest, Vitest configs)
- ❌ E2E test framework (no Playwright, Cypress)
- ❌ Storybook
- ❌ Component test runners
- ✅ Manual click-through testing before each demo

## Security & compliance
- ❌ GDPR / CCPA flows
- ❌ Cookie consent banners (unless the demo is for an EU audience and the banner itself is part of the demo)
- ❌ Audit logs beyond what the demo script needs
- ❌ Detailed RBAC matrices beyond BRD section 5
- ❌ Custom security headers / CSP beyond Vercel defaults
- ❌ Penetration testing concerns

## Performance optimization
- ❌ Bundle splitting strategies beyond framework defaults
- ❌ Custom image optimization pipelines (use Next.js `<Image>` with demo assets as-is)
- ❌ Service workers / offline mode
- ❌ Performance profiling / Lighthouse score chasing
- ❌ Code splitting beyond auto-routing

## Internationalization (only if the user opts in)
- ❌ Full i18n setup if user said "English only" or "Arabic only"
- ✅ `next-intl` (or equivalent) IF user said "both"

## Documentation
- ❌ API docs (there is no API)
- ❌ Storybook
- ❌ Inline JSDoc on every function
- ❌ Architecture diagrams beyond what fits in `ARCHITECTURE.md`
- ✅ The 5–7 markdown files Phase 2 generates
- ✅ Good commit messages

## Tooling
- ❌ Custom build scripts / webpack configs
- ❌ Custom ESLint config beyond framework defaults
- ❌ Prettier configurations beyond defaults
- ❌ Husky / lint-staged setups
- ✅ Framework defaults, accept them

---

## Project-specific exclusions

After presenting the standard list, ask: "Anything specific to **this** project that should be on the 'not building' list? Industry-specific compliance, integrations that look cool but don't matter for the demo, etc.?"

Common project-specific additions:

- For healthcare-adjacent ideas: "No HIPAA-style consent flows for the MVP"
- For finance-adjacent ideas: "No KYC/AML flows for the MVP"
- For marketplace ideas: "No real escrow, no dispute resolution flow"
- For AI tools: "No real model integration — use canned responses with realistic delays"
