# API Reference

All endpoints live in `api/` and share rate limiting, CORS and security headers.

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/analyze` | POST | Main legal analysis for a scenario |
| `/api/verify` | POST | Verify up to 10 citations |
| `/api/case-summary` | POST | Structured case summary |
| `/api/export-pdf` | POST | Branded PDF export |
| `/api/report-case-law` | POST | User reports on a case-law result |
| `/api/user-data` | GET/POST | Cloud sync for signed-in users |
| `/api/status` | GET | Service status |
| `/api/retrieval-health` | GET | Retrieval metrics (token-protected) |
| `/api/filter-quality` | GET | Filter dashboard (token-protected) |

## `/api/analyze`

Takes a scenario and filter flags. Returns the grouped schema: `summary`, `criminal_code`, `case_law`, `civil_law`, `charter`, `analysis`, `suggestions`. Filter flags are enforced server-side through an allowlist.

## `/api/verify`

Takes up to 10 citations. Each is checked against the local datasets and CanLII and comes back with a verification status the UI renders as a badge. Criminal Code, CDSA and YCJA sections are verified against the full Act, with penalty data.

## `/api/case-summary`

Returns `facts`, `held`, `ratio`, `keyQuote`, `significance` and `citations` (Anthropic Citations API array). The case text is passed as a `document` block with citations enabled.

## Rate limits

Per-IP limits by default (AI endpoints are 5/hour). `user-data` is limited per signed-in user at 120/hour because sync fires on every bookmark and search.
