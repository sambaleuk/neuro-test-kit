# neuro-test-kit

Suite de skills de test pour Claude Code, pensée pour un travail découpé par scope: un scope = un agent = un `ichier de rapport, avec specs claires et preuves obligatoires.

Principe: chaque agent d'audit reste en lecture seule sur le code (il observe, il ne corrige pas) et aucune remontée n'est recevable sans preuve reproductible. Les skills `tdd` et `diagnose`, eux, modifient le code (ils sont là pour construire et corriger).

## Installation
Copie `.claude/` et `templates/` à la racine de ton repo.

```bash
cp -r neuro-test-kit/.claude ./
cp -r neuro-test-kit/templates ./
cp neuro-test-kit/.mcp.json.example ./.mcp.json   # browser agent
```

Les skills sont alors disponibles, et les commandes via `/qa`, `/bug`, `/ux`, `/sec`, `/diagnose`, `/tdd`, `/prd-test`, `/test-suite`.

## Outils
Le "browser agent" est le serveur Playwright MCP (outils `mcp__playwright__*`), utilisé par les scopes qui pilotent une UI. Les autres scopes s'appuient sur Bash (audit de dépendances, Lighthouse, client base, test runner). Détail et installation dans `docs/tools.md`.

## La boucle
1. La PRD produit définit ce qu'on construit.
2. `/prd-test <scope> <feature>` génère le PRD-test du scope (amont du test).
3. La commande du scope charge le skill, exécute, écrit un rapport dans `reports/`.
4. Le rapport se note contre le critère de sortie (section 7) de son PRD-test.
5. `/test-suite` fait tourner tous les scopes d'audit en parallèle puis synthétise et dédoublonne.

Détail dans `docs/workflow.md`.

## Skills livrés

Audit (lecture seule, produisent des preuves):
| Scope | Skill | Commande | Rôle |
|-------|-------|----------|------|
| QA fonctionnel | `qa-functional` | `/qa` | conformité à la PRD |
| Bugs / régression | `bug-hunt` | `/bug` | défauts reproductibles |
| UX / a11y | `ux-audit` | `/ux` | friction et accessibilité |
| Sécurité | `security-review` | `/sec` | OWASP, audit défensif |
| Performance | `perf-audit` | — | budgets de perf |
| Intégrité données | `data-integrity` | — | invariants métier |
| i18n | `i18n-audit` | — | locales |

Code (modifient le code):
| Skill | Commande | Rôle |
|-------|----------|------|
| `diagnose` | `/diagnose` | cause racine d'un bug, via boucle de feedback |
| `tdd` | `/tdd` | construire/corriger en red-green-refactor |

## Étendre
Ajoute un scope d'audit dans `templates/scopes.json` (objectif, axes de matrice, preuves, critère de sortie) et un `SKILL.md` correspondant. Le générateur de PRD-test et l'orchestrateur le prennent en compte automatiquement.

## Crédits
Les skills `tdd` et `diagnose` sont adaptés de mattpocock/skills (MIT). Voir `CREDITS.md`.

## Licence
MIT.
