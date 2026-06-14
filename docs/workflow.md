# Workflow

```
PRD produit (section objectifs)
        |
        v
  /prd-test <scope> <feature>     -> prd-test-<scope>-<feature>.md   (amont, le quoi prouver)
        |
        v
  /qa | /bug | /ux | /sec ...      -> charge le skill, exécute via browser agent
        |                              lecture seule sur le code
        v
  reports/<scope>-<feature>.md     -> chaque cas tracé + preuve
        |
        v
  note contre critère de sortie (section 7 du PRD-test)
        |
        v
  /test-suite                      -> fan-out parallèle + agent de synthèse
        |                              dédoublonne (un symptôme = bug + UX)
        v
  reports/synthese-<feature>.md    -> tableau unique trié par criticité
```

## Règles de recevabilité
- Un agent qui touche au code est hors contrat. Scope = observer + prouver.
- Pas de FAIL, bug ou finding sans preuve reproductible.
- Un rapport qui ne référence pas le critère de sortie de son PRD-test est renvoyé à l'agent.
- Le scope de sécurité est défensif: findings + remédiation, jamais d'exploit.
