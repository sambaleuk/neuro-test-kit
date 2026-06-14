# Outils

Les skills sont en lecture seule sur le code et produisent des preuves. Ils s'appuient sur ces outils.

## Browser agent — Playwright MCP
C'est le "browser agent" utilisé par qa, bug, ux, perf, i18n et la branche UI de diagnose. Il pilote un vrai navigateur et expose des outils `mcp__playwright__*` (navigation, clic, saisie, screenshot, lecture du DOM/console/réseau).

Installation:
1. Copie `.mcp.json.example` vers `.mcp.json` à la racine du repo.
2. Au premier lancement, `npx @playwright/mcp@latest` télécharge le serveur. Installe les navigateurs si demandé: `npx playwright install`.
3. Dans Claude Code, autorise le serveur `playwright` quand il est proposé.

Alternative: chrome-devtools MCP, ou tout serveur MCP de navigation. Adapte les noms d'outils `mcp__<serveur>__*` dans le frontmatter des commandes.

## Outils par scope (hors browser)
- security-review: `npm audit` / `pnpm audit` / `pip-audit` / `cargo audit` selon l'écosystème, plus Read et Grep pour la revue statique.
- perf-audit: `npx lighthouse <url> --output=json`.
- data-integrity: un client base (`psql`, `sqlite3`, `mysql`).
- ux-audit (optionnel): `npx @axe-core/cli <url>` pour l'accessibilité automatisée.
- tdd / diagnose: le test runner du projet (vitest, jest, pytest, go test, cargo test...).

## allowed-tools
Chaque commande déclare ses `allowed-tools` dans son frontmatter. Ajuste selon ta config de permissions Claude Code.
