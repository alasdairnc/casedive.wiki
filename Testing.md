# Testing

| Command | Scope |
| --- | --- |
| `npm run test:unit` | Vitest unit tests (`.test.js` only) |
| `npm run test:component` | Vitest component tests (`.test.jsx`) |
| `npm run test:coverage` | Both, with the coverage floor; what CI runs |
| `npm test` | Playwright E2E. Start `npm run dev:api` first. |
| `npm run test:guardrails` | Pre-PR gate: sanitizer, retrieval-failures, filter |
| `npm run lint` | ESLint with react-hooks rules; runs in CI |

## Filter tuning

`npm run test:filter` (report), `npm run test:filter:calibrate` (recalibrate thresholds), `npm run test:filter:compare` (before/after diff).

## Notes

- If many E2E tests fail at once, it is usually parallelism or a missing server. Re-run with `--workers=1`.
- Add a regression test with every bug fix.
- Auth E2E tests mock all `/auth/v1/*` calls and only run when the dev server has `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` set.
