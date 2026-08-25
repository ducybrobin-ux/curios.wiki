# Héritage — d'où vient Curi🧭s

Curi🧭s n'est pas un projet parti de zéro : il capitalise sur **six dépôts** et
plusieurs années d'itérations terrain.

## La lignée

| Étape | Dépôt | Apport |
|---|---|---|
| 2023–24 | [tsle](https://github.com/ducybrobin-ux/tsle) / [tsle1-sentier-oiseaux](https://github.com/ducybrobin-ux/tsle1-sentier-oiseaux) | **TSLE1** « La toile sous les étoiles » : la référence fondatrice. PWA offline, serveur local + dashboard organisateur, god mode, 5 langues, reconnaissance de chants d'oiseaux |
| 2025 | [jpd](https://github.com/ducybrobin-ux/jpd) (JDP_BC) | « Jeux de Piste — Biais cognitifs ». Le jeu devient outil d'esprit critique : énigmes à difficultés/tranches d'âge, quiz, scoring étoiles/temps |
| 2026 | Multi_JDP = jpd | **Le tournant décisif** : le contenu sort du code (`content/packs/*.json` validés), 4 packs coexistent, éditeur + atelier de bundles. C'est déjà l'embryon du moteur universel |
| 2026 | [jpd_CEMEAnpdc](https://github.com/ducybrobin-ux/jpd_CEMEAnpdc), [jpd_CdB](https://github.com/ducybrobin-ux/jpd_CdB) | Deux éditions dédiées (CEMÉA NPDC, Cristaux de Balto) — preuves du besoin… et des limites des forks (≈90 % de code dupliqué) |

## Ce que Curi🧭s en retient

1. **Ce qui marche et qu'on garde** : contenu/moteur séparés, offline-first réel,
   serveur local + dashboard + QR, synthèse audio sans assets, générateur validant.
2. **Ce qui a montré ses limites et qu'on transforme** :
   - les **forks d'éditions** → une édition devient une *donnée* (`content/editions/*.json`)
   - le **serveur PowerShell** → portage incrémental Node.js
   - l'absence de tests (régression `allBirds()` d'août 2026) → tests unitaires dès la phase 3
3. **La leçon de méthode** : comprendre → extraire → tester → migrer → supprimer les doublons.

Pendant toute la migration, les dépôts historiques **restent fonctionnels et publiés**
(Pages, releases, wikis). Curi🧭s ne casse rien : il absorbe.
