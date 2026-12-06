# Contributing to BartaGuard

Thanks for taking the time to help. Bug reports, fixes, docs and ideas are all welcome.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the approach before you spend time on it.
- Check the [open issues](https://github.com/jahin-7/bartaguard/issues) so you don't duplicate work.
- Found a security problem? Don't open a public issue. Email jahinrashid7@gmail.com instead.

## Setting up

```bash
python -m venv .venv && .venv/bin/pip install -r requirements.txt
cd apps/web && npm install
```

Training needs `BTTC.csv` (see **Data and licence** in the README); it isn't in the repo and shouldn't be committed.

## Making a change

1. Fork the repo and create a branch from `main` (for example `fix/short-description`).
2. Keep each PR to one change. Small PRs get reviewed faster.
3. Write commit messages that say what changed and why, in plain words.
4. Update the README or docs if behaviour changes.

## Checks

Run these before opening a PR:

```bash
.venv/bin/python -m pytest tests
cd apps/ios/BartaGuardCore && swift test
cd apps/android && ./gradlew testDebugUnitTest
cd apps/web && npm test
```

## Project rules

- **The verdict engine exists four times** (Python, Swift, Kotlin, TypeScript) and all four are checked against the same golden cases. If you change a rule, a threshold or a flag, change it in every engine and run all four test suites. A PR that updates only one will break the others.
- Links are judged from the address only and are never opened. Keep it that way.
- No new permissions on Android (no `READ_SMS`, no internet) and nothing that sends message text off the device. Privacy is the point of the app.
- When you report a missed scam or a false alarm, strip phone numbers, names and account numbers from the example first.

## Pull requests

Fill in the PR template, link the issue it closes (`Closes #12`), and add screenshots for anything visual. I'll review as soon as I can and may ask for changes. That's normal, not a rejection.

By contributing you agree that your work is released under this repository's licence, and that you'll follow the [Code of Conduct](CODE_OF_CONDUCT.md).
