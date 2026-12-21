# Contributing to ARA 2687 · Earth Cartographer

Thanks for helping this local-first, trilingual (EN/PT/ES) Stones agent.

## Principles
- **Local-first:** offline `index.html`, no account, tracking, build or required network.
- **i18n parity:** EN, PT and ES strings together in every change.
- **Specific content:** name bedrock, outcrops, quarries, hardness and map layers; no filler.

## Workflow
1. Edit `index.html`, READMEs, `docs/guide.md` or `examples/scenarios.md`.
2. Run `node tests/run.mjs` before committing.
3. Small descriptive commits; confirm CI and Pages.

## Checklist
- [ ] EN/PT/ES parity
- [ ] `node tests/run.mjs` passes
- [ ] No trackers/dependencies
- [ ] `docs/banner.svg` matches role/theme
