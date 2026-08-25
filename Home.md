# Curi🧭s

**Créez des expériences qui font apprendre.**

Moteur universel libre pour créer, publier, administrer et jouer des parcours éducatifs — jeux de piste, chasses au trésor, enquêtes, escape games, parcours citoyens…

> Le jeu n'est pas la finalité : c'est un **vecteur d'apprentissage, d'expérience et d'émancipation**.

## Le principe

Passer de `1 application = 1 parcours` à :

```
1 moteur (Curi🧭s) = N parcours (données interprétables)
```

Un nouveau parcours **ne doit jamais nécessiter de modifier le cœur**.

## Où en est-on ?

**PHASE 3 — Extraire : ✅ terminée.** Le moteur de jeu pur (`packages/game-engine`)
est extrait et testé (17 tests). `packages/geolocation` extrait (28 tests).
`packages/offline` extrait (23 tests, service worker → module testable).
68 tests total, CI verte.

| Page | Contenu |
|---|---|
| [Héritage](Heritage) | L'histoire : TSLE1 → JDP_BC → Multi JDP → éditions → Curi🧭s |
| [Feuille de route](Feuille-de-route) | Les 7 phases et étapes vérifiables, avec statut |
| [Architecture cible](Architecture-cible) | Monorepo `apps/` + `packages/`, choix techniques argumentés |
| [Format de parcours](Format-de-parcours) | Le schéma universel versionné `curios-parcours` |
| [Geolocation](Geolocation) | `packages/geolocation` — les 4 fonctions pures extraites |
| [Offline](Offline) | `packages/offline` — config et stratégies du service worker |

## Documents canoniques (dans le dépôt)

La source de vérité vit dans le dépôt : [AUDIT](https://github.com/ducybrobin-ux/curios/blob/main/docs/AUDIT.md) ·
[ARCHITECTURE](https://github.com/ducybrobin-ux/curios/blob/main/docs/ARCHITECTURE.md) ·
[ROADMAP](https://github.com/ducybrobin-ux/curios/blob/main/docs/ROADMAP.md) ·
[DATA_MODEL](https://github.com/ducybrobin-ux/curios/blob/main/docs/DATA_MODEL.md) ·
[MIGRATION](https://github.com/ducybrobin-ux/curios/blob/main/docs/MIGRATION.md).

Ce wiki les **résume et explique** ; il ne les duplique pas.

## Règle d'or

```
comprendre → extraire → tester → migrer → supprimer les doublons
```

Jamais « rewrite everything ». Chaque étape est limitée, testée, documentée.
