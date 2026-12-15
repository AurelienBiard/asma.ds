# Composant Area-graph

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-13. S'appuie sur le socle `Chart-frame`, `Chart-axis`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Graphe en aire : **évolution d'une ou plusieurs séries dans le temps**, la surface rendant la magnitude. Deux types : superposé (comparer des séries) et empilé (lire un total et sa composition). 8 variantes (2 Type × 4 State).

## Propriétés du composant Figma

- **Type** (variant) : `Overlaid` / `Stacked`.
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Le nombre de séries (1 à 3, 6 au maximum) et les données se règlent à l'assemblage ; le composant montre 3 séries. Dimensions : 640 × 240 (axe Y 40 px + zone de tracé 592 × 216, dont 200 de hauteur utile, + axe X 24 px) ; la largeur de la zone de tracé s'adapte au cadre.

## Quand choisir quel type

| Besoin | Type |
|---|---|
| Comparer l'évolution de 2-3 séries entre elles | `Overlaid` : aires translucides (`Opacity/10`) + ligne 2 px par série. 3 séries maximum ; au-delà, petits multiples. |
| Lire un **total** et sa répartition dans le temps | `Stacked` : bandes (`Opacity/60`) séparées par 2 px de fond ; la somme est lisible, la valeur d'une série intermédiaire ne l'est pas (voir le tooltip). |
| Une seule série | `Overlaid` à 1 série (ligne + aire), sans légende. Si la forme compte plus que la valeur, préférer une ligne (futur `Line graph`). |
| Comparer des valeurs précises entre catégories | Pas une aire : barres. |

## Anatomie

1. **Axe Y** (`Chart-axis` `Y`) · 2. **Grille** : 5 filets 1 px `Data-viz/gridline` ; le filet à 0 est la ligne de base · 3. **Aires** · 4. **Lignes** : 2 px, `Data-viz/series/n`, jonctions linéaires (pas de lissage qui invente des valeurs) · 5. **Axe X** (`Chart-axis` `X`) · 6. **Curseur** (Hover) : filet vertical 1 px `Data-viz/highlight`, marqueurs de 8 px avec anneau de surface 2 px (`Background/elevated`), `Chart-tooltip`.

Les points sont centrés dans leur colonne (échelle en bandes) : les étiquettes de l'axe X tombent sous les points.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Aires, lignes, grille, axes. |
| Hover | Default + curseur sur la 4ᵉ abscisse + marqueurs + `Chart-tooltip` `Rows=3` (`Show-total` pour `Stacked`). Se déclenche aussi au focus clavier. |
| Loading | Grille et axes conservés, `Skeleton` `Rectangle` à la place des aires, mêmes dimensions. |
| Empty | Grille et axes conservés, `Empty-state` `Size=Compact` centré (« Aucune donnée sur cette période »), jamais une aire à 0. |

## Règles propres à l'aire

- L'axe Y **commence à 0** (la surface encode la valeur). Jamais de troncature.
- `Overlaid` : l'ordre de dessin met la série la plus grande derrière ; les lignes restent toutes visibles.
- `Stacked` : l'ordre d'empilement suit l'ordre des séries (1 en bas) et ne change pas avec les filtres ; les valeurs négatives ne s'empilent pas (autre forme).
- Période en cours / projection : tracé en pointillé 1,5 px `Data-viz/current-period`, jamais une grille pointillée.
- Pas de dégradé, pas de dégradé d'opacité vers le bas : l'opacité est un aplat.

## Accessibilité

Voir `Chart-frame`. En complément : la bulle liste **toutes** les séries ; le contraste des lignes (`Data-viz/series/n`) est ≥ 3:1 sur `Background/elevated` en Light et en Dark (validé par `validate_palette.js`) ; les aires sont un renfort, pas le seul porteur d'information (les lignes et la vue tableau le sont).

## Tokens

`Data-viz/series/1..3` · `Data-viz/gridline` · `Data-viz/axis-label` · `Data-viz/highlight` · `Background/elevated` · `Opacity/10` · `Opacity/60`. Aucun nouveau token.

## Composants liés

`Chart-frame` (cadre) · `Chart-axis` · `Chart-legend` · `Chart-tooltip` · `Skeleton` · `Empty-state` · `KPI` (valeur unique, avec Mini-graph décorative).
