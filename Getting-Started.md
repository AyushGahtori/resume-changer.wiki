# Getting Started

## Requirements

- Git and Node.js 22.13 or newer; Node.js 24 is recommended.
- npm, included with Node.js.
- A Gemini API key for live AI features. Demo data and the mock provider support local exploration.
- Tectonic and Poppler's `pdfinfo` for local PDF compilation and page checks.

## Install and run

```bash
git clone https://github.com/AyushGahtori/resume-changer.git
cd resume-changer
npm ci
npm run dev
```

Open http://localhost:3000. The local launcher starts the app and GitHub import worker. Stop it with Ctrl+C.

Copy `.env.example` to `.env.local` and set `GEMINI_API_KEY` for live AI features. Keep keys server-side and out of Git. Use `AI_PROVIDER=mock` for deterministic local development; restart after changing environment variables.

Install Tectonic and `pdfinfo`, make them available on PATH, and warm Tectonic's package cache. For platform-specific steps and troubleshooting, see the [setup guide](https://github.com/AyushGahtori/resume-changer/blob/main/docs/setup-guide.md) and [local setup](https://github.com/AyushGahtori/resume-changer/blob/main/docs/local-setup.md).

The sample library is fictional. Keep personal resume data and generated files out of Git.
