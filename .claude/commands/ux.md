---
description: Lance l'agent audit UX sur un parcours.
argument-hint: <flow> <url> <persona> [prd-test]
allowed-tools: Read, Bash, mcp__playwright__*
---

Charge le skill `ux-audit`. Exécute-le sur le parcours et le persona donnés dans $ARGUMENTS. PRD-test par défaut: prd-test-ux-<flow>.md. Écris dans `reports/ux-audit-<flow>.md`. Sépare défaut et préférence. Lecture seule sur le code.
