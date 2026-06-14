---
name: tdd
description: Développement piloté par les tests, boucle red-green-refactor, une seule behavior à la fois (slices verticales). Utiliser pour construire une feature ou corriger un bug en test-first, quand on mentionne "TDD", "red-green-refactor", "test d'abord", "tests d'intégration". Adapté du skill tdd de Matt Pocock (MIT), voir CREDITS.md.
---

# TDD (red-green-refactor)

## Philosophie
Les tests vérifient le comportement à travers l'interface publique, pas les détails d'implémentation. Le code peut changer entièrement, les tests ne devraient pas. Un bon test se lit comme une spécification ("l'utilisateur peut valider son panier"). Il survit aux refactors parce qu'il ne dépend pas de la structure interne.

Signal d'alerte: un test casse quand tu refactorises alors que le comportement n'a pas changé. Ce test testait l'implémentation, pas le comportement. Jette-le ou réécris-le.

## Anti-pattern: les slices horizontales
N'écris JAMAIS tous les tests d'abord, puis toute l'implémentation. Les tests écrits en masse vérifient un comportement imaginé, pas observé. Ils testent la forme des structures plutôt que ce que vit l'utilisateur, et deviennent insensibles aux vraies régressions.

Approche correcte: slices verticales. Un test, une implémentation, on recommence. Chaque test répond à ce que le cycle précédent a appris.

```
FAUX (horizontal):  RED: test1..test5   GREEN: impl1..impl5
JUSTE (vertical):   RED→GREEN: test1→impl1, puis test2→impl2, ...
```

## Outils requis
- Bash pour lancer le test runner du projet (vitest, jest, pytest, go test, cargo test...).
- Browser agent (Playwright MCP) uniquement si la behavior se vérifie en e2e.

## Workflow
1. Planification: confirme avec l'utilisateur l'interface visée et les behaviors à tester en priorité. On ne teste pas tout: concentre l'effort sur les chemins critiques et la logique complexe.
2. Tracer bullet: écris UN test pour la première behavior (RED, il échoue), puis le minimum de code pour le faire passer (GREEN). Ça prouve que le chemin tient de bout en bout.
3. Boucle incrémentale: pour chaque behavior restante, RED puis GREEN. Un test à la fois, juste assez de code, sans anticiper les tests suivants.
4. Refactor: une fois tous les tests verts, extrais les duplications, simplifie les interfaces, relance les tests après chaque étape. Ne refactorise jamais en RED: passe au vert d'abord.

## Checklist par cycle
- Le test décrit un comportement, pas une implémentation
- Le test n'utilise que l'interface publique
- Le test survivrait à un refactor interne
- Le code est minimal pour ce test
- Aucune fonctionnalité spéculative ajoutée
