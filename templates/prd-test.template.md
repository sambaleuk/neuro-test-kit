# PRD-test — <scope> — <feature>

## 1. Métadonnées
- Feature: <feature>
- Version testée: <version / commit>
- Scope: <scope>
- Date: <date>
- Dépendances: <services, données, accès requis>

## 2. Objectif
<2 phrases. Ce qu'on cherche à prouver. Tiré du delta de scope.>

## 3. Périmètre / Hors-périmètre
- Dans le périmètre: <liste explicite>
- Hors-périmètre: <liste explicite>
- Tout ce qui n'est pas listé en périmètre est hors scope.

## 4. Pré-requis
- Environnement: <local / staging / données>
- Jeu de données: <fixtures, comptes>
- État initial: <précondition globale>

## 5. Matrice de tests
<Axes définis par le delta de scope. Chaque ligne = un cas Cn avec un critère d'acceptation TESTABLE.>

| Cas | <axe 1> | <axe 2> | <axe 3> | Critère d'acceptation (vérifiable) |
|-----|---------|---------|---------|------------------------------------|
| C1  |         |         |         |                                    |

## 6. Exigences de preuve
<Quels artefacts l'agent doit produire par cas. Tiré du delta.>

## 7. Critère de sortie
<Condition mesurable qui définit le PASS global. Ex: 100% des cas bloquants PASS, 0 finding critique.>

## 8. Risques & hypothèses
- <hypothèse non vérifiée, dépendance fragile, zone non couverte>
