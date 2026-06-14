---
name: diagnose
description: Boucle de diagnostic disciplinée pour les bugs difficiles et les régressions de performance. Reproduire, minimiser, hypothéser, instrumenter, corriger, test de non-régression. Utiliser quand on dit "diagnostique", "debug", "c'est cassé", "ça throw", "trouve la cause racine", ou face à une régression de perf. Adapté du skill diagnose de Matt Pocock (MIT), voir CREDITS.md.
---

# Diagnose

Une discipline pour les bugs difficiles. Ne saute une phase que si tu peux le justifier explicitement.

## Outils requis
- Bash pour construire la boucle de feedback (test runner, curl, harnais jetable).
- Browser agent (Playwright MCP) pour piloter l'UI en headless quand le bug est côté interface.

## Phase 1 — Construire une boucle de feedback
C'est ça, le skill. Le reste est mécanique. Si tu as un signal pass/fail rapide, déterministe et exécutable par l'agent, tu trouveras la cause. Sinon, fixer le code à l'oeil ne te sauvera pas. Mets un effort disproportionné ici.

Moyens, à essayer dans cet ordre: test qui échoue au plus près du bug; script curl/HTTP contre un serveur de dev; invocation CLI avec une fixture comparée à une sortie connue; script navigateur headless (Playwright) qui pilote l'UI et asserte sur le DOM/console/réseau; rejeu d'une trace capturée (requête, payload, log); harnais jetable qui exerce le chemin du bug en isolation; boucle property/fuzz si la sortie est "parfois fausse"; harnais de bisection (`git bisect run`) si le bug est apparu entre deux états; boucle différentielle (ancienne vs nouvelle version, diff des sorties).

Itère sur la boucle elle-même: rends-la plus rapide, le signal plus net, plus déterministe (fige le temps, seed le RNG, isole le FS, fige le réseau). Une boucle flaky de 30s vaut à peine mieux que rien; une boucle déterministe de 2s est un superpouvoir. Pour un bug non déterministe, le but n'est pas un repro propre mais un taux de reproduction assez haut pour debugger: boucle 100x, parallélise, stresse, resserre les fenêtres de timing.

Si tu ne peux vraiment pas construire de boucle, dis-le explicitement, liste ce que tu as tenté, et demande l'accès/l'artefact nécessaire. Ne passe pas à l'hypothèse sans boucle.

## Phase 2 — Reproduire
Lance la boucle, observe le bug. Confirme que c'est bien le symptôme décrit par l'utilisateur (pas un bug voisin), qu'il est reproductible, et capture le symptôme exact pour vérifier le correctif plus tard.

## Phase 3 — Hypothéser
Génère 3 à 5 hypothèses classées AVANT d'en tester une. Chacune doit être falsifiable: "si X est la cause, alors changer Y fait disparaître le bug". Si tu ne peux pas énoncer la prédiction, c'est une intuition, pas une hypothèse. Montre la liste classée à l'utilisateur: il re-classe souvent instantanément ("on vient de déployer un changement sur #3").

## Phase 4 — Instrumenter
Chaque sonde teste une prédiction précise. Change une variable à la fois. Préfère un breakpoint/REPL à dix logs. Tague chaque log de debug d'un préfixe unique (ex: `[DEBUG-a4f2]`) pour que le nettoyage soit un seul grep. Pour une régression de perf, les logs trompent: établis une mesure de référence (timing, profiler, plan de requête) puis bisecte. Mesure d'abord, corrige ensuite.

## Phase 5 — Corriger + test de non-régression
Écris le test de non-régression AVANT le correctif, mais seulement s'il existe une couture (seam) correcte: une couture qui exerce le vrai motif du bug au point d'appel. Si la seule couture disponible est trop superficielle, un test y donne une fausse confiance, et l'absence de couture correcte est elle-même un constat à remonter. Si une couture correcte existe: transforme le repro en test rouge, observe l'échec, applique le correctif, observe le vert, puis relance la boucle de Phase 1 sur le scénario complet d'origine.

## Phase 6 — Nettoyage + post-mortem
Avant de déclarer terminé: le repro d'origine ne reproduit plus, le test de non-régression passe (ou l'absence de couture est documentée), toute instrumentation `[DEBUG-...]` est retirée (grep le préfixe), les harnais jetables sont supprimés, et l'hypothèse correcte est notée dans le message de commit pour le prochain qui debuggera. Puis demande: qu'est-ce qui aurait évité ce bug? Si la réponse est architecturale, remonte-le.
