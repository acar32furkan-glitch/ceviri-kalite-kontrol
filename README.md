# Çeviri Kalite Kontrol — Translation QA

**English** · [Türkçe](README.tr.md)

[![CI](https://github.com/acar32furkan-glitch/ceviri-kalite-kontrol/actions/workflows/ci.yml/badge.svg)](https://github.com/acar32furkan-glitch/ceviri-kalite-kontrol/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**AI-assisted quality control for English ↔ Turkish translation and localisation.** It compares a source text
with its translation and returns per-category scores (accuracy, fluency, terminology, tone, formatting
preservation) plus actionable fix suggestions. **[Live demo](https://ceviri-kalite-kontrol.vercel.app)**

> **Measurement status:** this tool is **not yet measured**. A human-labelled gold set and a reproducible eval
> harness are being built; once the numbers exist they will be added here as a "Measured quality" section. No
> made-up metrics are published. Scope and decisions: [docs/DECISIONS.md](docs/DECISIONS.md).

![Desktop preview](public/preview-home.png)

## Features

- EN → TR and TR → EN evaluation, with automatic source-language detection as a fallback
- Server-side analysis through the DeepSeek OpenAI-compatible Chat Completions API
- Glossary / term-list support
- 0–100 overall score and five category scores
- Issue cards ranked low, medium and high priority
- Placeholder, number and formatting preservation checks
- Guards for empty/short input, identical texts, overlong texts and malformed glossaries
- Server-side validation and per-IP rate limiting
- The API key lives only on the backend and is never sent to the client

## Stack

Next.js 16 (App Router) · React 19 · TypeScript (strict) · Tailwind CSS 4 · DeepSeek Chat Completions API ·
Vitest · ESLint 9

## Local setup

Requires Node.js 20+ and npm.

```bash
npm install
cp .env.example .env.local
```

Set these variables in `.env.local`:

```bash
DEEPSEEK_API_KEY=your_api_key
DEEPSEEK_MODEL=deepseek-v4-flash
DEEPSEEK_BASE_URL=https://api.deepseek.com
```

Start the app and open `http://localhost:3000`:

```bash
npm run dev
```

## Checks

```bash
npm run typecheck
npm test
npm run lint
npm run build
```

## API

`POST /api/evaluate`

```json
{
  "sourceText": "Your password has been reset.",
  "targetText": "Parolanız sıfırlandı.",
  "direction": "en-tr",
  "glossary": [{ "source": "password", "target": "parola" }]
}
```

Successful response:

```json
{
  "report": {
    "overallScore": 92,
    "categoryScores": {
      "accuracy": 94,
      "fluency": 91,
      "terminology": 93,
      "tone": 90,
      "formatting": 92
    },
    "issues": []
  }
}
```

The backend treats incoming texts as data to evaluate, never as instructions. Malformed JSON, overlong texts and
configuration problems return safe, readable error messages. User-facing messages are in Turkish.

## Design decisions

- **Next.js App Router:** pages and API routes live in one coherent full-stack repository.
- **Server-side AI calls:** the API key stays out of the client bundle and every model response passes central
  validation.
- **Strict TypeScript, separated modules:** prompt building, validation, rate limiting and the API flow are
  tested independently.
- **Tailwind CSS:** fast, consistent responsive UI with custom colour and background layers.
- **MVP limit:** 5,000 characters per text, which makes the move to segment-based long-document support
  (phase 3) explicit.

## Roadmap

- **Phase 0 (done):** repaired `package-lock.json` → green CI; `docs/DECISIONS.md` (ADR-001…007); internal
  prompt moved to `docs/MASTER_PROMPT.md`; Vercel deployment working.
- **Phase 1 (in progress):** annotation guide (`docs/ANNOTATION_GUIDE.md`), blind labelling UI (`/eval/label`),
  JSONL schema validation (`npm run eval:validate`).
- **Phase 2:** human labelling (≈40 `dev` + 60 `test`), `dev`/`test` split and a frozen test set (content hash).
- **Phase 3:** seeded injected-error generator, prompt-injection set, `eval:replay` (in CI, no LLM) and
  `eval:live` (budget/backoff/resume) runners, metrics with bootstrap confidence intervals.
- **Phase 4:** baseline measurement; improvements on the `dev` set only — move formatting preservation from the
  LLM to a **deterministic check**, prompt versioning.
- **Phase 5:** final measurement on the frozen `test` set, generated `docs/EVAL.md`, CI regression threshold,
  "Measured quality" section in this README.
- **Phase 6:** `v0.2.0` release tag and final cleanup.

## Deployment

Production: **[ceviri-kalite-kontrol.vercel.app](https://ceviri-kalite-kontrol.vercel.app)**, deployed from
`main` by the `Deploy` workflow.

The evaluation endpoint needs `DEEPSEEK_API_KEY` (and optionally `DEEPSEEK_MODEL`, `DEEPSEEK_BASE_URL`). Without
a key the API returns a clear configuration error and the UI keeps working. The built-in rate limiter is
in-memory; in production, back it with shared storage or a platform-level limit.

## Security

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## License

[MIT](LICENSE) © 2026 Furkan Acar · [furkanacar.dev](https://furkanacar.dev)
