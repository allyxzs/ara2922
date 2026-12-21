# Contributing to ARA 2922 · Home Chronicler · Furniture

Thanks for helping improve this local-first, trilingual (EN/PT/ES) chronicler for furniture histories, provenance, repairs and memories.

## Ground rules
- **Local-first, always.** No accounts, tracking, analytics, remote fonts or network calls. The page must work offline from a plain `index.html`, and family chronicles must never leave the device.
- **i18n parity.** Every user-facing string exists in English, Português (pt-BR) and Español with the same meaning. New chronicle prompts land in all three languages; `README.md`, `README.pt-BR.md` and `README.es.md` stay in step.
- **Stories with care.** Prompts should help people record provenance, measurements, condition and memories without pressuring them to share anything publicly.
- **Accessibility.** Keyboard navigation, visible focus, contrast and readable type in every change.

## Before you commit
Run the tests with Node 20 or newer:

```sh
node tests/run.mjs
```

All checks must pass; CI (`.github/workflows/ci.yml`) runs the same command on push and pull requests.

## Making changes
1. Small, descriptive commits (for example, `Add heirloom handover prompt in EN/PT/ES`).
2. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
3. Add a `CHANGELOG.md` entry under Unreleased.
4. Never commit personal data: no real family names, addresses, inventories or photos of private homes.

## Reporting issues
Name the furniture type, the chronicle field involved, the language selected, and expected versus actual behaviour.
