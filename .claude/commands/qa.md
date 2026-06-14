---
description: Lance l'agent QA fonctionnel contre un PRD-test.
argument-hint: <feature> <url-ou-commande> [prd-test]
allowed-tools: Read, Bash, mcp__playwright__*
---

Charge le skill `qa-functional`. Exécute-le sur:
- Feature: premier argument de $ARGUMENTS
- Cible: deuxième argument
- PRD-test: troisième argument (défaut: prd-test-qa-<feature>.md)

Respecte le contrat de sortie du skill. Écris dans `reports/qa-report-<feature>.md`. Note chaque cas du PRD-test contre son critère de sortie. Lecture seule sur le code.
