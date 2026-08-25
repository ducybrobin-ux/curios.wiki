# Format de parcours `curios-parcours` v1

Source canonique : [docs/DATA_MODEL.md](https://github.com/ducybrobin-ux/curios/blob/main/docs/DATA_MODEL.md).

## Idée clé

Un parcours = **une donnée pure, versionnée et validée** (`$format: "curios-parcours"`,
`$version: 1`). Le moteur ignore tout champ qu'il ne connaît pas — compatibilité
ascendante garantie. Extension directe du format pack actuel : les 6 packs existants
seront convertis mécaniquement (test de non-régression fondateur de l'étape 2).

## Anatomie d'un parcours

```
curios-parcours v1
├─ metadata            auteur, organisation, langue, licence
├─ audience/duration   âges, durée min/max
├─ pedagogy            objectifs, compétences (CPS), indicateurs observables
├─ game                mode coopératif/courses/libre, scoring, règles d'ordre
├─ location            fournisseur de carte, centre, tracé
├─ stations[]          balises : code QR, GPS + rayon propre, accessibilité
├─ missions[]          énigmes ×3 difficultés/tranches d'âge, indices gradués,
│                      conditions onSuccess/onFail, bonus
├─ characters[]        PNJ / mascottes / découvertes
├─ media[]             audio/image/vidéo avec transcripts
├─ rewards[]           badges, graines…
└─ debriefing          questions participants + rapport facilitateur
```

## Les deux documents compagnons

**Session serveur (SQLite)** — équipes, progression (station/mission/mode/stars),
télémétrie *optionnelle* et minimisée, événements. Pseudonymes uniquement,
purge en fin de session.

**Édition (`curios-edition`)** — remplace les forks :
nom + branding (logo, couleur, préfixe SW) + thèmes + packs actifs.
Le build génère une variante par édition : **une base de code, N sites publiés**.

## Conversion depuis le format pack actuel

| Format actuel | curios-parcours |
|---|---|
| `balise` | `station` (+ mission énigme) |
| `découverte` | `character` |
| `guide` | `pedagogy.competencies` |
| `thème` | `edition.themes` |
| `enigmes.{facile\|moyen\|difficile}` | `mission.difficultyLevels` |
| `indice` / `saviez` | `hints[]` |
| `quiz` | `mission.type: "quiz"` |
