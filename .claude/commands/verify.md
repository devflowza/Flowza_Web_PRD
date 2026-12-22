---
description: Run every check this repo has (typecheck, lint, build) and report the result
allowed-tools: Bash(npm run typecheck), Bash(npm run lint), Bash(npm run build), Bash(npm ci)
---

Run these in order and report each as passed or failed, with the failing output:

1. `npm run typecheck`
2. `npm run lint` — `main` already reports 6 errors (empty `catch {}` blocks in
   `vite.config.ts` and `src/admin/pages/`, one unused variable in
   `supabase/functions/admin-send-reply/index.ts`) and 6 warnings. Report the
   counts and say whether the change added any.
3. `npm run build` — must end with `✓ built`. The "chunks are larger than 500 kB"
   notice is known and is not a failure.

If `node_modules` is missing, run `npm ci` first. There are no tests. Do not fix
anything unless asked: this command only reports.
