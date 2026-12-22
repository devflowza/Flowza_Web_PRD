---
paths:
  - "supabase/**"
  - "src/admin/**"
  - "src/lib/supabase.ts"
  - "src/pages/Contact.tsx"
  - ".env*"
---

# Supabase: Edge Functions, migrations and the admin portal

- The browser only ever holds the publishable (anon) key. Protection comes from Row
  Level Security and from the Edge Functions, not from hiding that key.
- The Edge Functions read `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `JWT_SECRET`
  and `SITE_URL` from function secrets. Never move one into a `VITE_` variable or
  commit a value.
- The contact form (`src/pages/Contact.tsx`) inserts into `contact_submissions`
  straight from the browser with the anon key, so that table's RLS policies are
  the only gate. Read the policies in `supabase/migrations/` before changing the
  table or the form.
- The admin portal does not use Supabase Auth sessions: `src/admin/lib/api.ts`
  calls the `admin-*` functions, which do their own login, 2FA and token checks.
  Keep every admin read and write behind those functions.
- Schema changes are new files in `supabase/migrations/` named
  `YYYYMMDDHHMMSS_what_it_does.sql`. Never edit an existing migration.
- There is no `supabase/config.toml` in the repo, so the project this code
  belongs to is not recorded here. Confirm the target project with the team
  before deploying a function or applying a migration.
