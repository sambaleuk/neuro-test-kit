---
description: Lance l'agent revue de sécurité défensive sur un module.
argument-hint: <module/repo> [prd-test]
allowed-tools: Read, Grep, Bash
---

Charge le skill `security-review`. Exécute-le sur le module donné dans $ARGUMENTS. PRD-test par défaut: prd-test-security-<module>.md. Écris dans `reports/security-review-<module>.md`. Audit uniquement: aucun code d'exploitation dans le rapport. Lecture seule sur le code.
