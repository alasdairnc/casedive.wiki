# API Reference

All endpoints live in `api/` and share rate limiting, CORS and security headers.

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/analyze` | POST | Main legal analysis for a scenario |
| `/api/verify` | POST | Verify up to 10 citations |
| `/api/case-summary` | POST | Structured case summary |
| `/api/export-pdf` | POST | Branded PDF export |
| `/api/report-case-law` | POST | Users flag a case-law result as unhelpful, with a reason and optional note |
| `/api/user-data` | GET/POST | Cloud sync for signed-in users |
| `/api/status` | GET | Health check; returns `{ ok, ts }` |
| `/api/retrieval-health` | GET | Retrieval metrics (token-protected) |
| `/api/filter-quality` | GET | Filter dashboard (token-protected) |

## `/api/analyze`

Takes a scenario and filter flags. Returns the grouped schema: `summary`, `criminal_code`, `case_law`, `civil_law`, `charter`, `analysis`, `suggestions`. Filter flags are enforced server-side through an allowlist.

## `/api/verify`

Takes up to 10 citations. Each is checked against the local datasets and CanLII and comes back with a verification status the UI renders as a badge. Criminal Code, CDSA and YCJA sections are verified against the full Act, with penalty data.

## `/api/case-summary`

Returns `facts`, `held`, `ratio`, `keyQuote`, `significance` and `citations` (Anthropic Citations API array). The case text is passed as a `document` block with citations enabled.

## Rate limits

Windows are one hour. The default is 5 requests per IP per endpoint, applied to every endpoint that doesn't set its own. The analysis endpoints are plan-aware: logged-out and free users get 5 per hour, and paid plans have higher limits (billing is currently parked). `retrieval-health` allows 100 per hour. `user-data` is limited per signed-in user at 120 per hour and per IP at 300 per hour, because sync fires on every bookmark and search.
