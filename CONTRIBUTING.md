# Contributing to lume

Thank you for your interest in contributing to **lume**!

## Development Setup

1. Fork this repository and create a topic branch from `main`:
   ```bash
   git checkout -b feat/my-improvement
   ```
2. Use Node.js 24 (see `.nvmrc` / `engines` in `package.json`) and install dependencies with `npm ci`.
3. Make focused, minimal changes without external runtime dependencies unless strictly justified.
4. Never commit secrets, tokens, or local configuration snapshots.

## Verification Before Opening a Pull Request

Run the syntax/IPC contract check and the automated test suite locally (same as CI):

```bash
npm run check
npm test
```

## Pull Request Checklist

- [ ] Linked to a GitHub Issue describing the bug or enhancement
- [ ] All checks pass locally (`npm run check` and `npm test`)
- [ ] Documentation (`README.md`) updated if user-facing CLI flags, tools, or schemas changed
- [ ] Zero hardcoded secrets or untracked build artifacts
