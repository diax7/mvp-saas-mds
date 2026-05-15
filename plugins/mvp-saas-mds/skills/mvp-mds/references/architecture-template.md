# ARCHITECTURE.md Template

This is the template for the `ARCHITECTURE.md` file generated in each MVP project. Focuses on **folder layout, data/state flow, and the localStorage pattern**. Short — references the BRD for details rather than duplicating.

**How to use this template:** Read this file. Everything below the horizontal rule is the content to write. Fill in `{{...}}` from the BRD.

---

# Architecture — {{ProjectName}}

> Companion to `{{ProjectName}}_BRD.md`. See the BRD for the full spec; this file documents how the code is organized.

## Folder layout

```
.
├── app/                    # Next.js routes (or src/app/, or pages/)
│   ├── (public)/           # Landing, pricing, etc.
│   ├── (auth)/             # /login with role-switch cards
│   └── (app)/              # Authenticated app, grouped by role where helpful
├── components/
│   ├── ui/                 # shadcn/ui primitives (project-owned)
│   └── {{feature-folders}} # Feature-specific components
├── data/
│   └── seed.json           # All mock data
├── lib/
│   ├── store.ts            # Read seed + overlay localStorage edits
│   ├── auth.ts             # Mock useAuth() hook
│   └── utils.ts
├── brand/                  # Logo, brand reference images
└── public/                 # Static assets
```

## Data flow

```
data/seed.json  ──→  useStore()  ──→  React components
                       ↓ ↑
                   localStorage
                   (per-demo-user)
```

1. App boots → `lib/store.ts` loads `data/seed.json` into memory.
2. UI calls `useStore()` (or equivalent hook) to read data.
3. When the demo user creates or edits something, the change is written to `localStorage` keyed as `demo:user:{{userId}}:{{entity}}`.
4. Reads merge seed + localStorage so the UI reflects the live state.
5. "Reset demo" clears all `demo:*` keys and reloads.

**Why this pattern:** It gives the user the illusion of a working app while letting us ship in hours instead of weeks. The mock layer is intentionally local (one file, one hook), so when it's time to "make it real," the swap is local too — replace `lib/store.ts` with real API calls and the rest of the app barely changes.

## Auth flow (mocked)

1. User lands on `/login`.
2. The page renders one clickable card per role from `data/seed.json`'s `users` array.
3. Click → `localStorage.setItem('demo:currentUser', <userId>)` → redirect to the role's home route.
4. `useAuth()` reads `demo:currentUser` to determine the current user.
5. "Sign out" clears the key and redirects back to `/login`.

No tokens. No sessions. No middleware. The simplest thing that demos correctly.

## Route guards (per-role access)

Role-restricted routes wrap themselves in a thin `<RoleGuard roles={[...]} />` component that:

- Reads the current user from `useAuth()`
- Redirects to the user's role-home if they shouldn't be here

See BRD section 5 for the role-to-route matrix.

## Styling

- **Tailwind CSS** with brand tokens (BRD section 9) configured in `tailwind.config.js`.
- **shadcn/ui** components copied into `components/ui/`. Edit them directly when needed; they're project-owned.
- Color tokens, font families, and spacing come from BRD section 9.

## State management

{{Pick one based on what the BRD specified in section 10:}}

{{**If Context only:** "Lightweight React Context per feature; no global store. Each major feature has its own provider colocated with the feature's components."}}

{{**If Zustand:** "Zustand stores in `lib/stores/`, one per feature area. Each store reads initial state from `useStore()` (seed + localStorage) and writes back through it."}}

## Demo data shape

See `data/seed.json`. Entity list and volumes are documented in BRD section 8 ({{or in `DEMO-DATA.md` if generated}}).

When adding new entity types or fields:

1. Add to the relevant entity array in `seed.json` with realistic volume.
2. Spread timestamps believably — don't have everything created on the same day.
3. Include at least one edge case (empty, high-volume, error state) per entity.

## i18n

{{Pull from BRD section 4:}}

{{**If English only:** "Single language. No i18n library."}}

{{**If Arabic only:** "Single language with RTL layout. Tailwind RTL variants applied via the `dir='rtl'` attribute on `<html>`."}}

{{**If both:** "`next-intl` for locale routing. Tailwind RTL variants for layout flips. Locale switcher in the header."}}

## Why this is structured this way

See `DECISIONS.md` for the rationale on each major choice.
