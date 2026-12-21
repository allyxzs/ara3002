# Contributing to ARA 3002 — Imaginary Cartographer

Thanks for helping chart the atlas. This is a small, local-first, trilingual (EN/PT/ES) dreams & fantasy agent: one static `index.html`, no build step, no backend, no accounts.

## Ground rules
- **Local-first, always.** Dream maps, landmarks, legends and exports must stay in the browser (local storage) until the user exports them. Never add analytics, trackers, map tiles from a server, or any network call carrying user content.
- **i18n parity.** Every user-visible string exists in English, Português (Brasil) and Español. Change a legend label, place-name generator or prompt in one language and update the other two in the same commit; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Worldbuilding, not diagnosis.** The Cartographer is a creative companion. Do not add medical or psychological claims, and keep the gentle disclaimer intact in all three languages.
- **Accessibility.** Maps need text equivalents: landmarks and legend entries must be readable by keyboard and screen reader, with visible focus and sufficient contrast in every language.

## Making a change
1. Fork and branch from `main`, e.g. `feat/feeling-scale` or `fix/pt-legend-label`.
2. Edit `index.html` directly and open it in a browser to try your change; there is nothing to install.
3. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   They check page structure, the three language dictionaries, the READMEs, the banner and the workflows. CI runs the same command on push and pull request.
4. Keep commits small and specific, and update `CHANGELOG.md` under Unreleased.
5. Open a pull request explaining what changed and how you tested it; a sample dream map in EN/PT/ES shows a cartography change best.

## Good first contributions
- New place-name patterns, hazard/wonder legend entries or transition markers, translated into all three languages.
- Better redraw/diff views for recurring places.
- Export polish that keeps the atlas on the device.

## Reporting issues
Describe expected vs. actual behaviour, browser and selected language. Never paste a real private dream map into an issue — invent a harmless example.
