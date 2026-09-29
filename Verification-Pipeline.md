# Verification Pipeline

1. The model returns grouped citations.
2. The client extracts them from each section.
3. `POST /api/verify` receives up to 10 at a time.
4. The server validates each against the local datasets and CanLII.
5. `ResultCard` renders a verification badge per citation.

## Rules

- Only real Canadian legal citations are used. Every case citation is checked against CanLII before it enters the corpus.
- Curated corpus cases are labelled `matched_content: "Landmark Case Law Database"` by `retrieveVerifiedCaseLaw`; check for that label in anything downstream.
- The local fallback needs a fact-pattern anchor, so a corpus case with thin `facts` will rarely surface from it.
- Weak fallback matches are dropped rather than shown.
