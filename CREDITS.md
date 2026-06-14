# Crédits

Les skills `tdd` et `diagnose` sont adaptés du travail de Matt Pocock,
"Skills for Real Engineers" (https://github.com/mattpocock/skills), sous licence MIT.

Idées reprises et adaptées:
- TDD en slices verticales (un test, une implémentation, on recommence) plutôt qu'en slices horizontales; tester le comportement observable via l'interface publique, pas l'implémentation.
- Boucle de diagnostic centrée sur la construction d'une boucle de feedback rapide et déterministe avant toute hypothèse; hypothèses falsifiables classées; instrumentation taguée; test de non-régression conditionné à l'existence d'une couture correcte.

Le reste du kit (scopes QA/UX/sécurité/perf/data/i18n, générateur de PRD-test, orchestration) est original.
