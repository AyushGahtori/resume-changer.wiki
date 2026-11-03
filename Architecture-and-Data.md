# Architecture and Data

Resume Changer is a Next.js and TypeScript application with React workspace components and Zod-validated contracts.

- **Workspace and library:** job descriptions, achievements, projects, skills, review controls, and generation history.
- **AI boundary:** task-specific prompts and provider interfaces. Gemini is the live provider; a mock provider supports deterministic tests.
- **Generation:** structured content is rendered to a controlled LaTeX template, compiled to PDF, and checked for page and layout constraints.
- **GitHub import:** repository inspection, bounded preparation, consent, background analysis, and review before saving.
- **Storage:** hosted account mode uses account-scoped Firebase/Firestore records and private PDF storage; local development supports JSON-backed data.

```text
Job description + achievement library
  → requirements and evidence selection
  → review and optional AI-assisted wording
  → structured content and LaTeX rendering
  → PDF compilation, layout checks, and export
```

Achievement IDs and linked evidence support traceability. Generated statements must not introduce unsupported metrics, employers, skills, or outcomes. The user reviews the final result.

See the [production runbook](https://github.com/AyushGahtori/resume-changer/blob/main/docs/production-runbook.md) for operational and security boundaries. The [architecture document](https://github.com/AyushGahtori/resume-changer/blob/main/docs/architecture.md) contains historical planning; compare it with the current code and README.
