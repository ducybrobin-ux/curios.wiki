# packages/geolocation

## Principe

Fonctions pures de géolocalisation, zéro dépendance, zéro DOM, zéro WebAPI.
Extraites depuis trois fichiers hérités où elles étaient mal placées :

| Fonction | Ancienne localisation | Rôle |
|---|---|---|
| `haversine(lat1,lng1,lat2,lng2)` | `js/audio.js` (AudioSys) | Distance en mètres entre deux points GPS |
| `bearing(lat1,lng1,lat2,lng2)` | `js/compass.js` | Azimut [0°, 360°] vers une cible |
| `normDeg(d)` | `js/app.js` | Angle normalisé [-180°, 180°] |
| `cardinal(deg)` | `js/app.js` | Degrés → N/NE/E/SE/S/SO/O/NO |

## Fichiers

```
packages/geolocation/
├── package.json
└── src/
    └── index.js        ← les 4 fonctions (imports ESM pour Node/tests)
```

## Navigateur

`tools/build-geo.mjs` génère `js/geo.js` (IIFE ES5) exposant `window.GeoMath`.
Le script est chargé **avant** `audio.js` et `compass.js` dans `index.html`.

## Comment les fichiers existants consomment GeoMath

| Fichier | Changement |
|---|---|
| `js/app.js` | `const { normDeg, cardinal } = window.GeoMath` en haut de l'IIFE ; définitions locales supprimées |
| `js/compass.js` | `AudioSys.haversine` → `GeoMath.haversine` ; `bearing()` local supprimé → `GeoMath.bearing` |
| `js/audio.js` | `haversine()` supprimé ; `AudioSys.haversine` devient un getter vers `GeoMath.haversine` |

## Tests

```bash
node --test tests/unit/geolocation.test.mjs   # 28 tests
node tools/smoke-geo.mjs                      # smoke test VM
```

## Pourquoi GeoMath et pas DUCYB_GEO ?

Le nom `GeoMath` est court, descriptif (maths de géolocalisation), et
cohérent avec la convention `CURIOS_ENGINE` pour le moteur de jeu.
