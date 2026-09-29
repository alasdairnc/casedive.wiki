# Contributing

- Read the relevant code fully before editing; make one complete change rather than many small ones.
- Match the existing style. No CSS framework; styling goes through `ThemeContext`.
- New endpoints need rate limiting, input validation and security headers. Mind the 12-function cap.
- Preserve the grouped response schema (`criminal_code`, `case_law`, `civil_law`, `charter`).
- Use real Canadian legal citations only.
- Run `npm run lint`, `npm run test:unit`, `npm run test:component` and `npm run test:guardrails` before opening a PR.
- Run `npm run security:scan` before pushing. Never commit `.env` or secrets.
- Pin major version upgrades; do not bump them automatically.
