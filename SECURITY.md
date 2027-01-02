# Security Policy

## Supported versions

Only the latest commit on `main` (the version deployed to the live demo) receives fixes.

## Reporting a vulnerability

Do not open a public issue. Use GitHub private reporting: **Security → Report a vulnerability** on this
repository. Please include:

- the affected URL or commit,
- the smallest request or input that reproduces it,
- expected and observed behaviour,
- the impact, if you have a scenario in mind.

You should get a first reply within 7 working days. Reporters are credited in the release notes if they wish.

## Threat model

The app is a Next.js front end plus one API route (`POST /api/evaluate`) that forwards a source text, a
translation and an optional glossary to an OpenAI-compatible LLM endpoint (DeepSeek by default) and returns a
validated score report.

| Risk | Position |
|------|----------|
| API key exposure | `DEEPSEEK_API_KEY` is read only on the server and never shipped to the client bundle. `.env*.local` is git-ignored; only `.env.example` (no values) is committed. |
| Prompt injection | Submitted texts are passed to the model as data to evaluate, not as instructions, and the model's reply is parsed and validated against a fixed schema before it reaches the client. A crafted input can still skew its own score; it cannot change another user's result. |
| Abuse / cost | Requests are limited per IP (5 per minute, in memory). The limiter is per instance and trusts `x-forwarded-for`; production deployments should add shared storage or a platform-level limit. |
| Input size | Each text is capped at 5,000 characters; the glossary at 20 entries of up to 120 characters each. Oversized or malformed payloads are rejected before any model call. |
| Data retention | The app has no database and persists no submitted text; failed evaluations are logged to the server console. Texts are sent to the configured LLM provider and are subject to that provider's data policy — do not submit confidential material to the public demo. |
| Secrets in CI | The `Deploy` workflow reads `VERCEL_TOKEN` and `DEEPSEEK_API_KEY` from repository secrets in the `production` environment; GitHub masks them in workflow logs. |

## Out of scope

- Translation quality judgements themselves (a quality question, not a security one).
- The security of the upstream LLM provider or the hosting platform.
- Denial of service through sheer traffic volume against the public demo.
