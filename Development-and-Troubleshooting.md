# Development and Troubleshooting

## Checks

```bash
npm run format:check
npm run lint
npm run typecheck
npm test
npx playwright install chromium
npm run test:e2e
npm run build
```

Use `npm run test:github-journey` for the GitHub import browser journey. `npm run test:ai-live` requires a Gemini key and makes real provider requests. `npm run test:pdf-live` requires Tectonic and Poppler. Live services can be unavailable or rate limited; inspect the actual error.

## Common issues

- **AI unavailable:** check the server-side key, provider, model availability, and quota; restart after changing environment variables. Use the mock provider for offline development.
- **PDF generation fails:** verify Tectonic and `pdfinfo`, PATH or configured binary locations, and the Tectonic package cache.
- **GitHub import is partial:** check access, revision, selected scope, safety exclusions, evidence limits, and run diagnostics. Confirm your contribution before saving.
- **Hosted build lacks configuration:** check environment and branch scope for the Firebase variables in the production runbook. Keep secrets out of commits and logs.

Use fictional data for automated tests. See the [contributing guide](https://github.com/AyushGahtori/resume-changer/blob/main/docs/contributing.md) and [setup guide](https://github.com/AyushGahtori/resume-changer/blob/main/docs/setup-guide.md).
