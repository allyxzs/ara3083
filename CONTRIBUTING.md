# Contributing to ARA 3083 · Myth Chronicler · Floating Castles

Thank you for helping chronicle the Floating Castles! Contributions of code, chronicle prompts, translations and documentation are welcome.

## Principles
- **Local-first:** the agent must work fully offline in the browser. No accounts, no tracking, no network calls for user content; chronicles, lineages and prophecies stay in local storage.
- **Trilingual parity (i18n):** every user-facing string exists in English, Português (pt-BR) and Español. If you add or change text in one language, update the other two in the same pull request — including `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
- **No build step:** plain HTML/CSS/JS in `index.html`. Keep it dependency-free so GitHub Pages can serve the repository root as-is.

## Development
1. Open `index.html` in a browser, or serve the folder with any static server.
2. Make your change, keeping EN/PT/ES parity.
3. Run the test suite (Node 20+, no dependencies):

   ```bash
   node tests/run.mjs
   ```

4. Manually check the page in all three languages, including saving and reloading a chronicle.

## Style
- Small, focused commits with clear messages.
- Match the existing formatting; two-space indentation.
- Chronicle examples should stay specific to the Myth Chronicler role: eras, lineages, relics, prophecies and annals of floating castles.

## Reporting issues
Open an issue describing what you expected, what happened, your browser, and the language in use. Never paste private chronicle content into an issue.
