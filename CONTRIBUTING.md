# Contributing to ARA 2844 — Heritage Guide · Pyramids

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent. Route improvements, accessibility detail, local knowledge, translations and corrections are welcome.

## Ground rules

- **Local-first:** opening `index.html` must keep working offline with no account, server, build step or network call. No trackers or remote assets.
- **i18n parity:** every string, route, safety note and caveat in English, Portuguese and Spanish in the same change. Safety text must never diverge by language.
- **Honest access information:** surfaces, slopes, shade, toilets, distances and heat — never a bare "accessible" slogan.
- **Ethics:** respect site rules, sacred and funerary places, local guides and communities; never encourage climbing, touching carvings, or buying unprovenanced antiquities.
- **Label claims** attested, inferred, debated or legendary; wonder never needs falsehood.
- **Small, focused commits** with clear messages.

## Development

1. Open `index.html` in a browser.
2. Edit EN/PT/ES together.
3. Run tests before committing:

   ```bash
   node tests/run.mjs
   ```

   They check required files, banner path, trilingual README parity, role and theme, and enough sourced facts.
4. Keep `docs/guide.md` and `examples/scenarios.md` language sections in step.
5. CI runs `node tests/run.mjs`; GitHub Pages deploys `main`.

## Pull requests

Describe the change, its sources or first-hand basis, any change to hours/prices with the official channel checked, and confirm tests pass.

## Reporting problems

Open an issue with file, language, expected and actual behaviour. Outdated hours, prices or access information are especially valuable reports.
