## Gemba

- Jira Project: STAN
- Jira Site: deducoder.atlassian.net
- Confluence Space: Stan
- Integration: merge
- Language: es-MX
- Changelog: none
- Tests: none
- Related tests: none
- Design source: none

## Code layout

El código se organiza como un monolito modular.

- `community`, domain, `src/lib/community/`
- `catalog`, domain, `src/lib/catalog/`
- `lineup`, domain, `src/lib/lineup/`
- `trade`, domain, `src/lib/trade/`
- `gallery`, domain, `src/lib/gallery/`
- `shared`, technical, `src/lib/shared/`

Lo que cambia junto se queda junto.

Un dominio depende de otro solo por su entrada pública, en una sola dirección.

Validador: `npx vitest run tests/repo/layout.test.ts`
