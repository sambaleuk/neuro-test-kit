---
description: Lance la boucle de diagnostic sur un bug confirmé.
argument-hint: <description du bug ou ID de ticket>
allowed-tools: Read, Grep, Bash, mcp__playwright__*
---

Charge le skill `diagnose`. Cible: $ARGUMENTS. Construis d'abord une boucle de feedback déterministe, puis suis les phases. Tague toute instrumentation `[DEBUG-...]` et nettoie en fin de course.
