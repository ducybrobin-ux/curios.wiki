# DUCYB — Du Cyb / Robin du Cyb

**Moteur universel libre pour créer, publier, administrer et jouer des parcours éducatifs** — jeux de piste, chasses au trésor, enquêtes, escape games, parcours citoyens…

> Le jeu n'est pas la finalité : c'est un **vecteur d'apprentissage, d'expérience et d'émancipation**.

## Le principe

Passer de `1 application = 1 parcours` à :

```
1 moteur (DUCYB) = N parcours (données interprétables)
```

Un nouveau parcours **ne doit jamais nécessiter de modifier le cœur**.

## Où en est-on ?

**PHASE 2 — Normaliser : ✅ terminée.** La plateforme Multi JDP v2.0.3 est copiée
fidèlement dans [`ducyb`](https://github.com/ducybrobin-ux/ducyb), le package
`packages/content-schema` convertit les 4 packs vers `ducyb-parcours` v1 sans
perte, et un [exemple canonique](https://github.com/ducybrobin-ux/ducyb/blob/main/content/examples/exemple-quartier.json)
démontre le schéma complet — le tout validé à chaque push par la CI.
**Suivant : PHASE 3** — extraction du `game-engine` avec premiers tests unitaires.

| Page | Contenu |
|---|---|
| [Héritage](Heritage) | L'histoire : TSLE1 → JDP_BC → Multi JDP → éditions → DUCYB |
| [Feuille de route](Feuille-de-route) | Les 7 phases et 12 étapes vérifiables, avec statut |
| [Architecture cible](Architecture-cible) | Monorepo `apps/` + `packages/`, choix techniques argumentés |
| [Format de parcours](Format-de-parcours) | Le schéma universel versionné `ducyb-parcours` |

## Documents canoniques (dans le dépôt)

La source de vérité vit dans le dépôt : [AUDIT](https://github.com/ducybrobin-ux/ducyb/blob/main/docs/AUDIT.md) ·
[ARCHITECTURE](https://github.com/ducybrobin-ux/ducyb/blob/main/docs/ARCHITECTURE.md) ·
[ROADMAP](https://github.com/ducybrobin-ux/ducyb/blob/main/docs/ROADMAP.md) ·
[DATA_MODEL](https://github.com/ducybrobin-ux/ducyb/blob/main/docs/DATA_MODEL.md) ·
[MIGRATION](https://github.com/ducybrobin-ux/ducyb/blob/main/docs/MIGRATION.md).

Ce wiki les **résume et explique** ; il ne les duplique pas.

## Règle d'or

```
comprendre → extraire → tester → migrer → supprimer les doublons
```

Jamais « rewrite everything ». Chaque étape est limitée, testée, documentée.
