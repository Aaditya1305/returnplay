# Contributing to ReturnPlay

Thanks for your interest in contributing! ReturnPlay is a free, offline-first
web app (PWA) that helps coaches generate draft rehabilitation programs for
injured athletes. It is Arabic-first and built for Arabic-speaking coaches.

## Ways to contribute

- **New exercises**: add exercises to the library in `data.js` (with a clear
  description, target area, phase, and a video link when available).
- **Translations**: the UI is Arabic-only today — help translate it
  (see the "good first issue" issues).
- **Bug fixes and small UX improvements**: fix something you noticed while
  using the app.
- **Documentation**: improve this file or the README.

## How to contribute

1. Fork the repo and create a branch from `main`.
2. Keep the change small and focused — one thing per pull request.
3. The app has no build step: it is plain HTML, CSS and JavaScript.
   Test your change by opening `index.html` in a browser.
4. All data stays on the device (localStorage / IndexedDB) — do not add
   any server, tracking, or external requests that send user data anywhere.
5. Open a pull request with a short description of what changed and why.

## Ground rules

- The app generates **draft** programs only. Never present exercise
  suggestions as medical advice, and keep the disclaimer that the final
  decision stays with the doctor or physiotherapist.
- Keep the Arabic UI correct and natural; if you add English strings,
  keep them next to the Arabic ones so both stay in sync.
- By contributing, you agree that your contribution is licensed under
  the MIT License, like the rest of the project (see `LICENSE`).
