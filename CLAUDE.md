# Alesyan Reserve

Restaurant reservation and table-management software, in development. It is **completely separate from Food Safe Hub / Alesyan HACCP**: separate repo, separate Supabase project, no shared data. It is developed directly in GitHub (no Lovable). It is an internal test only. No real customer bookings, notifications, payments or third-party integrations are live.

## Stack

- React 19 + Vite 6 + TypeScript. Plain CSS (`src/*.css`), no UI framework. Icons come from `lucide-react`.
- Supabase (`@supabase/supabase-js`). The client is in `src/lib/supabase.ts` and the types in `src/lib/database-types.ts`.
- Vitest for unit tests and Playwright for browser tests.
- npm with Node 22, matching CI.

## Commands

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # tsc --noEmit + vite build
npm test           # vitest (src/)
npm run test:e2e   # playwright, desktop + iPhone 13 projects; starts its own dev server
```

Before saying a change is done, run `npm run build` and `npm test`. For UI changes, also run `npm run test:e2e`. The e2e tests use a fake Supabase URL and mock the network, so they never touch a real project.

## How the app is wired

`src/App.tsx` routes on the URL path and on whether `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` are set:

| Path | Supabase configured | Not configured |
| --- | --- | --- |
| `/` | `StaffApp.tsx` (staff sign-in, diary, tables, settings) | `DemoApp.tsx` (local fictional demo, browser storage only) |
| `/book/<site-slug>` | `PublicBooking.tsx` (demo public booking and amendment) | `DemoApp.tsx` |
| `/widget/<site-slug>` | `BookingWidget.tsx` (embeddable launcher, see `docs/EMBED_BOOKING_WIDGET.md`) | `DemoApp.tsx` |

- `src/domain.ts` holds the demo availability logic (slots, durations, service hours, table allocation), tested in `src/domain.test.ts`. In Supabase mode, the database is the authority.
- `supabase/functions/public-demo-booking/` is the edge function for the fictional public booking and amendment flow.

## Database

- Migrations are in `supabase/migrations/` (timestamped). Fictional seed data is in `supabase/fixtures/`. SQL smoke tests are in `supabase/tests/`.
- Security model: RLS on every table, no direct table writes for staff, all changes through narrow authenticated RPCs. Roles are owner, manager and host. A GiST exclusion constraint blocks overlapping bookings on a table. All changes are recorded as reservation events. Keep new work consistent with this model.
- CI (`.github/workflows/sql-verify.yml`) applies only the bootstrap, the first two migrations, the Malahide fixture and the smoke tests to a disposable Postgres 17. Later migrations are not tested in CI, so check them yourself.
- Deployed Supabase project: `alesyan-reservations` (ref `jaxvytkwtnltapyqpqct`, Frankfurt). As of December 2026 it showed as **INACTIVE (paused)** and must be restored before the deployed app works. **Never** apply anything from this repo to `alesyan-staging` or any HACCP project. Don't re-run already-applied migrations or duplicate the fixture. Ask before applying migrations or running write SQL against the deployed project.
- Frontend: Render static site at https://alesyan-reservations.onrender.com. It auto-deploys from `main` (`public/_redirects` handles SPA routing). Pushing to `main` deploys.

## Working rules

- Only fictional data: no real customer records, real restaurant names or real guest details in code, fixtures or tests. The demo venue is "Alesyan Demo — Malahide".
- Never commit credentials. `.env*` is gitignored except `.env.example`. The browser gets only the publishable key, never a service-role key.
- No hardcoded test passwords in code, SQL or docs.
- Don't copy competitors' branding, embed scripts or UI (see `docs/COMPETITOR_WORKFLOW_REFERENCE.md`, which is for workflow reference only).
- Treat anything customer-facing as not production-ready. `docs/SUPABASE_SETUP.md` and `docs/PRIVACY_AND_NO_SHOW.md` list what is still needed before live use. Don't claim readiness in docs or UI.
