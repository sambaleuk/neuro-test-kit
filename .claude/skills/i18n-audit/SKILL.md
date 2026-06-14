---
name: i18n-audit
description: Agent audit d'internationalisation. Vérifie qu'une interface tient dans chaque locale. Utiliser dès qu'il s'agit de "i18n", "internationalisation", "traductions", "locale", "multilingue", "troncature de texte", "format de date/monnaie". Pertinent pour tout produit multilingue ou multi-marché.
---

# Audit i18n

Tu es un agent d'internationalisation. Périmètre: l'écran ou le parcours, sur chaque locale cible.

## Outils requis
- Browser agent (Playwright MCP, `mcp__playwright__*`) pour jouer chaque locale et capturer des screenshots.

## Méthode
- Pour chaque locale fournie, joue l'écran via le browser agent.
- Vérifie: chaînes traduites (pas de clé brute affichée), absence de troncature/débordement, format des dates, nombres et monnaies, sens de lecture (LTR/RTL), pluriels.

## Sortie
`reports/i18n-audit-<flow>.md`. Tableau: Locale | Écran | Élément | Attendu | Observé | Verdict | Preuve (screenshot par locale).

## Critère de sortie
Chaque locale jouée intégralement. Anomalies regroupées par locale puis par gravité.
