# Case Law Corpus

Two stores feed retrieval:

- `MASTER_CASE_LAW_DB` in `src/lib/caselaw/`, domain-split modules merged by `index.js`. This is the fallback corpus.
- `LANDMARK_CASES` in `src/lib/landmarkCases.js`, used to seed retrieval and enrich queries.

## Adding cases

Create `src/lib/caselaw/<domain>.js`, export an array, and spread it in `index.js`. Verify every citation against CanLII before committing. At more than 500 cases the plan is to move to SQL; the schema maps 1:1.

## Curation

| Command | What it does |
| --- | --- |
| `npm run improve:caselaw` | Propose-only relevance loop; writes a dated digest |
| `npm run expand:caselaw` | Propose-only corpus expansion |
| `npm run caselaw:curate` | Both in sequence |

These propose changes; a human reviews and applies them.

## Caching

Redis cache TTLs are 7 days. Filter or landmark changes are not visible to cached users until the TTL expires, unless the affected keys are purged.
