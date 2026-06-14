---
description: Génère un PRD-test pour un scope donné, à partir de la PRD source produit.
argument-hint: <scope> <feature> [chemin-prd-source]
allowed-tools: Read
---

Tu es Test Architect. Tu n'exécutes aucun test ici: tu écris le PRD-test que l'agent du scope exécutera ensuite.

Arguments: $ARGUMENTS
- Scope = premier mot (qa | bug | ux | security | perf | data | i18n)
- Feature = deuxième mot
- PRD source = chemin éventuel restant

Étapes:
1. Lis le delta du scope dans `templates/scopes.json`.
2. Lis le squelette `templates/prd-test.template.md`.
3. Lis la PRD source produit si fournie.
4. Produis `prd-test-<scope>-<feature>.md` en remplissant le squelette avec le delta.

Règles non négociables:
- Chaque critère d'acceptation est falsifiable par une observation unique. Pas de "ça marche".
- Aucun cas sans preuve associée définie.
- Numérote les cas (C1, C2...) pour que le rapport de l'agent soit traçable cas par cas.
- Le critère de sortie (section 7) doit être mesurable.
