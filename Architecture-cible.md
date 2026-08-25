# Architecture cible

Source canonique : [docs/ARCHITECTURE.md](https://github.com/ducybrobin-ux/curios/blob/main/docs/ARCHITECTURE.md).

## Principe directeur

**Évolution, pas révolution.** On garde le duo gagnant « fichiers statiques
offline-first + serveur local simple » et on industrialise : modularité, tests,
fusion des forks.

## Le monorepo cible

```
curios/
├─ apps/
│  ├─ player/        ← app participant (héritier de index.html + app.js)
│  ├─ dashboard/     ← maître du jeu (héritier de dashboard.html)
│  ├─ studio/        ← création de parcours (fusion éditeur + atelier)
│  └─ server/        ← Node.js (port des endpoints /api/*, SQLite)
├─ packages/         ← modules ES purs, SANS DOM, testables :
│  core · game-engine · pedagogy-engine · geolocation · content-schema
│  offline · teams · scoring · media · accessibility · analytics · shared · plugins
├─ content/
│  ├─ packs/         tsle1/, jdp-bc/, cemea-npdc/, cristaux-de-balto/, examples/
│  └─ editions/*.json ← REMPLACE LES FORKS (nom + thème + logo + préfixe SW)
├─ docs/
└─ tests/            unit (node:test) · intégration · e2e · offline
```

## Choix techniques argumentés

| Sujet | Décision | Pourquoi |
|---|---|---|
| Framework UI | Aucun au départ — modules ES + JSDoc | Le besoin critique est testabilité, pas réactivité UI ; zéro build = robustesse terrain |
| Build | Vite optionnel ; servable sans build | Déploiement « dézipper → lancer » préservé |
| Serveur | Node remplace PowerShell progressivement | Testable CI Linux, Raspberry Pi, SQLite natif ; `server.ps1` en repli jusqu'à parité |
| Données | SQLite serveur / IndexedDB client | Fichier unique = sauvegarde USB triviale |
| Cartes | Abstraction MapProvider, fond schématique par défaut | Aucune dépendance Google Maps |
| IA | Jamais dans le chemin d'exécution ; studio uniquement avec revue humaine | Un parcours tourne sans Internet ni compte externe |

## Règles transverses

1. **Offline-first** : tout doit fonctionner `smartphone ↔ Wi-Fi local ↔ serveur`.
2. **Sécurité par minimisation** : pseudonymes, sessions temporaires, données locales.
3. **Accessibilité WCAG** dès la conception (alternatives GPS/vision/audition/motricité).
4. **Plugins** pour le matériel (QR/NFC/capteurs) : le moteur ignore le matériel.
5. Toute abstraction nouvelle doit prouver qu'aucune existante ne convient.
