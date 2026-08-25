# packages/offline

## Principe

Configuration et stratégies de cache pour le service worker Curi🧭s.
Extraites de `sw.js` pour les rendre **testables en Node.js** sans emulator de service worker.

## Fichiers

```
packages/offline/
├── package.json
└── src/
    ├── config.js      ← VERSION, CACHE, RUNTIME, PRECACHE
    ├── strategy.js    ← fonctions pures de décision de cache
    └── index.js       ← réexporte tout
```

## Stratégies extraites

| Fonction | Rôle |
|---|---|
| `shouldBypassCache(url)` | `/api/*` et `/admin-data.json` → jamais mis en cache |
| `fetchStrategy({url,method,mode})` | Décide : "cache", "network", ou "offline-fallback" |
| `shouldCacheRuntime({ok,url,origin})` | Cache les réponses OK du même origine |
| `offlineFallback({mode,matchFn})` | Navigation hors-ligne → index.html |
| `cachesToDelete(keys,current,runtime)` | Filtre les anciens caches à supprimer |

## Navigateur

`tools/build-sw.mjs` génère `sw.js` (IIFE ES5, service worker unique) depuis la config et les stratégies.
Le SW doit rester un fichier unique (pas d'imports ESM).

## Tests

```bash
node --test tests/unit/offline.test.mjs   # 23 tests
```
