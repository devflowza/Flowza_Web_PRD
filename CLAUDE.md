# FlowZa website (Flowza_Web_PRD)

A copy of the FlowZa public marketing website and its `/adm` admin portal, which
reads the contact-form inbox. React 18 + TypeScript + Vite 5 + Tailwind, built as a
client-side single-page app. Supabase backs the contact form and `/adm`.

**Status: check before relying on it.** The history is a baseline import of the
website source followed by a design overhaul (see
`docs/superpowers/specs/2026-07-05-flowzaai-redesign-design.md`). The repo holds no
deployment configuration and no CI, so nothing here shows whether or where this
copy is deployed. Ask the team before treating it as the live site's source.

## Commands

No Node version is pinned; Node 22 works. Run `npm ci` first in a fresh checkout.

| Task | Command |
|------|---------|
| Dev server | `npm run dev` |
| Type check | `npm run typecheck` (passes) |
| Lint | `npm run lint` (currently fails: see below) |
| Build | `npm run build` (output in `dist/`) |

There is no test suite. Check UI changes in the browser. `/verify` runs the three
checks and reports.

`npm run lint` reports 6 errors on `main` today: empty `catch {}` blocks in
`vite.config.ts` and three `src/admin/pages/` files, and an unused variable in
`supabase/functions/admin-send-reply/index.ts`. A change is clean if it adds no
new lint errors; do not fix the existing ones as a side effect of other work.

## Layout

- `src/site/` — the home page (`Home.tsx`, sections in `home/`) and the shared
  shell: `SiteLayout`, `SiteNav`, `SiteFooter`, `TopBar`. `src/site/data.ts` holds
  the home page's content.
- `src/pages/` — every other public page. `src/components/` — shared page parts
  (`PageLayout`, `PageHero`, `Pricing`).
- `src/App.tsx` — all routes, public and `/adm`.
- `src/data/productDetails.ts` — content for `/products/:productId`.
- `src/admin/` — the `/adm` portal; `src/admin/lib/api.ts` calls the Edge Functions.
- `src/lib/supabase.ts` — the browser Supabase client.
- `supabase/functions/` — the `admin-*` Edge Functions. `supabase/migrations/` —
  schema history.
- `public/` — static files. `.public-safe/` — a generated mirror of it (see below).

## Rules that are easy to get wrong

- **Never put a secret in a `VITE_` variable.** Vite ships every `VITE_*` value to
  visitors. Only the Supabase URL and publishable (anon) key belong there
  (`.env.example`); everything else is an Edge Function secret.
- **The site must render without Supabase configured.** `src/lib/supabase.ts`
  falls back to placeholders; guard database calls with `isSupabaseConfigured`.
- **A page is not public until it has a `<Route>` in `src/App.tsx`.** Several
  files in `src/pages/` (`Blog`, `Careers`, `Press`, `ApiReference`,
  `CustomerStories`) are not routed. Check before editing one that it is reachable.
- **Vite serves `.public-safe/`, not `public/`.** `vite.config.ts` copies each
  file from `public/` into `.public-safe/` with spaces in the name replaced by
  `_`, and only when the copy does not exist yet. So: add static files to
  `public/`; refer to them by the underscored name; and when you replace a file
  under the same name, delete its copy in `.public-safe/` or the old one is
  still served. `.public-safe/` is tracked, so commit both.
- **Publish only confirmed facts.** No invented ratings, prices, customer counts,
  testimonials or uptime figures in page copy.
- Spell the brand **FlowZa** in visible copy.

Supabase detail loads only when those files are touched: `.claude/rules/supabase.md`.

## Git

Branch from `main` and open a pull request. Do not commit `node_modules`, `dist`
or `.env`.
