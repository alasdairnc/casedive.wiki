# Architecture

## Layout

```text
casedive/
|- api/          Vercel serverless functions
|  |- _*.js      shared modules (CORS, rate limit, constants, filters, retrieval)
|  \- *.js       endpoint handlers
|- src/
|  |- components/  React UI
|  |- hooks/       search history, bookmarks, Criminal Code search
|  \- lib/         themes, prompts, CanLII client, legal datasets, case-law corpus
|- tests/        e2e, unit, live
\- scripts/      filter tuning, retrieval evaluation, data merge scripts
```

## Rules that shape the code

- No CSS framework. All styling goes through `ThemeContext` inline styles.
- Model and API calls happen server-side only.
- Every endpoint applies rate limiting, input validation and security headers, via `applyStandardApiHeaders()` and `handleOptionsAndMethod()` in `api/_apiCommon.js`.
- CORS is configured only in `api/_cors.js`; the model ID comes only from `api/_constants.js`.
- Files under `api/` prefixed `_` are shared modules, not functions. The Vercel Hobby plan caps a project at 12 functions, so new actions get folded into existing endpoints. See [[Decision Records]].

## Response format

The analysis response is grouped: `summary`, `criminal_code`, `case_law`, `civil_law`, `charter`, `analysis`, `suggestions`.

## Datasets

| Data | Location |
| --- | --- |
| Criminal Code (1568 sections, all enriched) | `src/lib/criminalCodeData.js` (~950KB; import `criminalCodeParts.js` for the parts list) |
| Civil law | `src/lib/civilLawData.js` |
| Charter | `src/lib/charterData.js` |
| Case law | `src/lib/caselaw/`, merged by `index.js` into `MASTER_CASE_LAW_DB` |

## Retrieval

Scenario text is normalised, negated events are stripped ("there was no search" is not a search), and issues are detected. Case law comes from CanLII search plus a local verified corpus, with a fallback that requires a fact-pattern anchor. Filter thresholds live in `api/_filterConfig.js`.

## Client storage

Search history is in-memory (last 20). Bookmarks use localStorage. Signed-in users sync bookmarks and history to the cloud with account caps, and the server merges before every write.

## Optional accounts

Supabase auth runs in the browser through the Supabase SDK. There is no server-side auth endpoint. Cloud sync goes through `api/user-data.js`.
