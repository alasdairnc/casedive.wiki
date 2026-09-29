# Getting Started

## Prerequisites

Node.js 20+ (see `.nvmrc`), Git, gitleaks (for the pre-commit hook), and the Vercel CLI (for the full stack).

## Setup

```bash
git clone https://github.com/alasdairnc/casedive.git && cd casedive
npm install
npm run setup
```

`npm run setup` copies `.env.example` to `.env`, installs dependencies, activates the repo git hooks, installs Playwright browsers, and reports any missing tools. Add `ANTHROPIC_API_KEY` to `.env`; `CANLII_API_KEY` is optional. Preview the steps with `npm run setup -- --dry-run`.

## Running

| Command | What it runs |
| --- | --- |
| `npm run dev:api` | Full stack via `vercel dev`. Use this for anything touching `/api/`. |
| `npm run dev` | Frontend only. `/api/` calls will not work. |
| `npm run build` | Production build |

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | Yes | Model calls (server-side only) |
| `CANLII_API_KEY` | No | Live citation lookup; degrades gracefully |
| `UPSTASH_REDIS_REST_URL` / `_TOKEN` | No | Redis rate limiter and cache; falls back to in-memory in dev |
| `SENTRY_DSN` | No | Error reporting; no-ops if unset |
| `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` | No | Enables optional login; auth silently disables if missing |
| `SUPABASE_URL` / `SUPABASE_SERVICE_KEY` | No | Server-side cloud sync |

Never commit `.env` or secrets. Run `npm run security:scan` before pushing.
