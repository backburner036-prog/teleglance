# Architecture — teleglance

**Docs:** [FAQ](FAQ.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG](CHANGELOG.md)

## Layout

Top-level entries: `.github`, `.gitignore`, `AGENTS.md`, `BUILD-NOTES.md`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `DEMO-SCRIPT.md`, `FAQ.md`, `README.md`, `SECURITY.md`, `SUBMISSION.md`, `app.json`, `index.html`, `package-lock.json`, `package.json`, `public`, `src`, `tsconfig.json`.

Key files:

- `AGENTS.md`
- `BUILD-NOTES.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `DEMO-SCRIPT.md`
- `FAQ.md`
- `README.md`
- `SECURITY.md`
- `SUBMISSION.md`
- `app.json`
- `index.html`
- `package-lock.json`
- `package.json`
- `src/main.ts`
- `tsconfig.json`

## Notes for contributors

- Keep changes small and covered by the existing CI smoke/test workflow.
- Never commit secrets, tokens, or personal data; use environment variables.
- Update `CHANGELOG.md` and the README Docs links when behaviour or layout changes.
- See `AGENTS.md` for agent-specific guardrails and `FAQ.md` for common questions.
