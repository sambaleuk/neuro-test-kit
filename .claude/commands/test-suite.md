---
description: Orchestre toute la suite de tests en parallèle puis synthétise.
argument-hint: <feature> <url-ou-commande> [scopes]
allowed-tools: Read, Bash, Task, mcp__playwright__*
---

Tu es l'orchestrateur. Feature et cible dans $ARGUMENTS. Scopes par défaut: qa, bug, ux, security. (perf, data, i18n si listés.)

Déroulé:
1. Pour chaque scope sans PRD-test existant, génère-le via la logique de `prd-test.md`.
2. Lance un sous-agent isolé par scope (un scope = un agent = un fichier de rapport dans `reports/`). Tous en lecture seule sur le code. Lance-les dans le même tour pour qu'ils tournent en parallèle.
3. Quand tous les rapports sont écrits, lance un agent de synthèse:
   - Agrège les rapports en un tableau unique trié par criticité.
   - Dédoublonne: un même symptôme peut remonter en bug ET en UX, fusionne-le.
   - Pour chaque scope, indique PASS/FAIL global contre son critère de sortie (section 7 du PRD-test).
   - Écris `reports/synthese-<feature>.md`.

Un scope dont le rapport ne référence pas son critère de sortie est non recevable: renvoie-le à son agent.
