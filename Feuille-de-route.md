# Feuille de route

Source canonique : [docs/ROADMAP.md](https://github.com/ducybrobin-ux/curios/blob/main/docs/ROADMAP.md).
Chaque étape = un livrable vérifiable, une PR reviewable, un critère de non-régression.
**Interdit : merger deux étapes, ou « refactorer au passage ».**

## Vue d'ensemble

| Phase | Thème | État |
|---|---|---|
| 1 | Comprendre (audit + docs fondatrices) | ✅ |
| 2 | Normaliser (copie, schéma universel, convertisseur) | ✅ |
| 3 | Extraire (game-engine, geolocation, offline, pedagogy) | 🔵 en cours |
| 4 | Unifier (serveur Node, auth, fusion des éditions) | ⚪ |
| 5 | Créer (Studio de création de parcours) | ⚪ |
| 6 | Augmenter (analytics locales, adaptation, IA au studio uniquement) | ⚪ |
| 7 | Distribuer (packaging Windows/RPi, doc formateurs) | ⚪ |

## Détail des étapes

| # | Étape | Livrable vérifiable | Statut |
|---|---|---|---|
| 1 | Copier la plateforme dans `curios` | build identique, jeu inchangé | ✅ [journal](https://github.com/ducybrobin-ux/curios/blob/main/docs/MIGRATION.md) |
| 2 | Extraire `packages/content-schema` + convertisseur pack → curios | 4 packs convertis sans perte + validation CI | ✅ fait |
| 3 | Schéma v1 documenté + exemple canonique `content/examples` | validation CLI + CI | ✅ fait ([exemple-quartier](https://github.com/ducybrobin-ux/curios/blob/main/content/examples/exemple-quartier.json)) |
| 4 | Extraire `game-engine` + **premiers tests unitaires** | moteur importable sans DOM, 17 tests | ✅ fait |
| 5 | Extraire `geolocation` + `offline` | modules testés | 🔵 suivant |
| 6 | `pedagogy-engine` + débriefing | bilan fin de parcours (optionnel) | ⚪ |
| 7 | Serveur Node derrière flag, endpoint par endpoint | diff réponses API ancien/nouveau | ⚪ |
| 8 | Auth session organisateur (token) | SECURITY.md appliqué | ⚪ |
| 9 | Fusion éditions CEMÉA/CdB en `content/editions/*.json` | 1 base de code → 4 éditions générées | ⚪ |
| 10 | Studio (fusion éditeur + atelier) | workflow guidé objectifs→tests→publication | ⚪ |
| 11 | Analytics locales + adaptation configurable | indicateurs sans données personnelles | ⚪ |
| 12 | Packaging « télécharger → lancer → scanner → jouer » | releases Windows/RPi | ⚪ |

## Le MVP

Plus petit noyau utile : charger un parcours validé · démarrer une session ·
créer/rejoindre une équipe · jouer · progresser · terminer · produire un bilan.
(~85 % du code existe déjà.)
