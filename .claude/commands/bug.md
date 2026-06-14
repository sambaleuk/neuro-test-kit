---
description: Lance l'agent chasse de bugs contre un flow.
argument-hint: <feature/flow> <url-ou-commande> [prd-test]
allowed-tools: Read, Bash, mcp__playwright__*
---

Charge le skill `bug-hunt`. Exécute-le sur le flow donné dans $ARGUMENTS. PRD-test par défaut: prd-test-bug-<feature>.md. Écris dans `reports/bugs-<feature>.md`. Tous les vecteurs adversariaux doivent être tracés, RAS compris. Lecture seule sur le code.
