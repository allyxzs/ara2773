# Contributing to ARA 2773 — Fauna Guide · Horses

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent that guides visitors to understand horses safely.

## Ground rules
- **Local-first:** the page must work offline from `index.html` with no account, tracking, external fonts or network calls. Guide notes belong on the guide's device.
- **i18n parity:** every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning. Update all three languages and the three READMEs together.
- **Visitor safety:** keep guidance on body language, safe viewpoints, retreat signals, dogs and children clear in every language.
- **Wildlife ethics:** never encourage approaching, feeding, touching, chasing or publishing precise sensitive locations of horses, especially mares with foals.
- **Accessibility:** keep keyboard navigation, visible focus, sufficient contrast and meaningful labels.

## Development
1. Open `index.html` directly in a browser, or serve the folder with any static file server.
2. Make focused changes; keep the single-page structure and avoid build steps or dependencies.
3. Run the test suite before committing:

```bash
node tests/run.mjs
```

4. Confirm tests pass and manually check EN, PT and ES text, `docs/guide.md` and `examples/scenarios.md`.

## Commits and pull requests
- Use clear, imperative commit messages.
- One logical change per commit; update `CHANGELOG.md` for user-visible changes.
- Describe what changed, why, and how you tested it, including the `node tests/run.mjs` result.

## Português
Mantenha o projeto local-first e offline, com paridade EN/PT/ES e orientações claras de segurança. Rode `node tests/run.mjs` antes de enviar e nunca incentive aproximação, alimentação ou divulgação de locais sensíveis de cavalos.

## Español
Mantén el proyecto local-first y sin conexión, con paridad EN/PT/ES y orientaciones claras de seguridad. Ejecuta `node tests/run.mjs` antes de enviar y nunca fomentes acercarse, alimentar ni divulgar lugares sensibles de caballos.
