# Contributing to ARA 2638 — Seasons Chronicler · Snow

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that help people keep honest, comparable records of a snow season — first lasting snow, peak stored water, melt-out — are especially welcome.

## Ground rules
- **Local-first, always.** A single `index.html`, no build step, no account, no tracking, no network calls. Do not add analytics, CDNs, web fonts or remote APIs; the chronicle belongs to its keeper, offline.
- **Trilingual parity (i18n).** Every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning and placeholders, including seasonal vocabulary (lasting snow, ripening, melt-out). Update all three languages in the same commit.
- **Chronicler's honesty.** Estimates must be labelled as estimates, with method notes (measuring spot, assumed density, date) kept visible. Never present the page as an official climate record, forecast or avalanche advice.
- **Small, specific commits.** One concern per commit, message stating what changed (for example, `Clarify melt-out definition in PT and ES`).

## Running the tests
Node 20, from the repository root:

```sh
node tests/run.mjs
```

The suite checks trilingual strings, the snow tools (`data-tool` hooks), the banner reference and structure. It must pass before and after your change; if you intentionally change a checked string, update the test in the same commit and say why.

## Making a change
1. Open `index.html` in a browser, network disabled, and preview offline.
2. Switch through EN, PT and ES; confirm no label overflows or falls back.
3. Try edge inputs: calm wind, extreme cold, zero depth, fresh vs wet density, and a season sequence where SWE plateaus. Results must stay finite and plainly worded.
4. Update `docs/guide.md` and `examples/scenarios.md` when wording or behaviour changes, in all three languages.
5. Run `node tests/run.mjs`, then open a pull request describing the change, languages touched and verification.

## Style
- Warm, precise diary language; short result sentences.
- Metric units first (°C, km/h, cm, mm) and explicit dates.
- No new dependencies; vanilla HTML, CSS and JavaScript.
- Keep the Snow theme and Seasons Chronicler voice: dated entries, comparability, story plus numbers.

## Reporting issues
Include language selected, exact inputs, result shown, result expected and browser. For translation issues, quote the current string and propose the correction.
