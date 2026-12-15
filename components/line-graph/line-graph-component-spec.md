# Composant Line-graph

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-axis`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Graphe en ligne : **évolution de 1 à 3 séries dans le temps** (jusqu'à 6 avec un second encodage). Il montre la tendance et les écarts entre séries, là où l'`Area-graph` montre la magnitude par la surface. 16 variantes (2 Style × 2 Markers × 4 State).

## Propriétés du composant Figma

- **Style** (variant) : `Linear` (segments droits entre les mesures, défaut) / `Step` (palier : la valeur est tenue jusqu'à la mesure suivante, puis saute). `Step` pour une valeur qui change par événements (statut, tarif, effectif), jamais pour un signal continu.
- **Markers** (variant) : `Off` (lignes seules) / `On` (point de 8 px à chaque mesure).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Le nombre de séries et les données se règlent à l'assemblage ; le composant en montre 3. Dimensions : 640 × 240 (axe Y 40 px + zone de tracé 592 × 216 + axe X 24 px) ; la largeur de la zone de tracé s'adapte au cadre. Dans un `Chart-frame`, `Chart` = `Line-graph`, légende `Inline`.

## Quand l'utiliser

| Besoin | Forme |
|---|---|
| Suivre la tendance et comparer des séries dans le temps | `Line-graph` |
| Lire un total cumulé ou la composition dans le temps | `Area-graph` `Stacked` |
| Comparer des valeurs précises entre catégories | Barres |
| Une seule valeur ou une tendance décorative | `KPI` (avec Mini-graph) |

`Markers=On` quand il y a peu de points (≤ 12) ou que l'on veut repérer les mesures réelles ; `Off` pour une série dense.

## Anatomie

1. **Axe Y** (`Chart-axis` `Y`) · 2. **Grille** : 5 filets 1 px `Data-viz/gridline` · 3. **Lignes** : 2 px, `Data-viz/series/n`, jonctions linéaires · 4. **Points** (`Markers=On`) : cercle de 8 px, anneau de surface de 2 px (`Background/elevated`) · 5. **Axe X** (`Chart-axis` `X`) · 6. **Curseur** (Hover) : filet vertical 1 px `Data-viz/highlight`, points sur chaque série (même avec `Markers=Off`), `Chart-tooltip`.

Les points sont centrés dans leur colonne (échelle en bandes), comme l'`Area-graph`.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Lignes (et points si `Markers=On`), grille, axes. |
| Hover | Default + curseur sur la 4ᵉ abscisse + points + `Chart-tooltip` `Rows=3`. Aussi au focus clavier. |
| Loading | Grille et axes conservés, `Skeleton` `Rectangle` à la place des lignes, mêmes dimensions. |
| Empty | Grille et axes conservés, `Empty-state` `Size=Compact` centré, jamais une ligne à 0. |

## Règles propres à la ligne

- L'axe Y **n'a pas à commencer à 0** (c'est la position qui encode la valeur) mais son minimum reste lisible sur l'axe et n'est pas modifié d'un graphe à l'autre sans le signaler.
- Jonctions **linéaires** : pas de lissage qui invente des valeurs entre deux mesures.
- Période en cours ou projection : tracé en pointillé 1,5 px `Data-viz/current-period`, jamais une grille pointillée.
- 3 séries au plus par défaut ; au-delà, étiquette directe en bout de ligne (parcimonieuse) ou petits multiples. Jamais de double axe.
- Les lignes qui se croisent restent distinguables par leur couleur **et** par la légende ; ne pas dépendre de la couleur seule (séries 5-6 : second encodage obligatoire).

## Accessibilité

Voir `Chart-frame`. En complément : contraste des lignes ≥ 3:1 sur `Background/elevated` (Light et Dark, validé pour les séries 1 à 3) ; les points (`Markers=On`) marquent les mesures ; `role="img"` avec résumé, vue tableau obligatoire, ← → entre abscisses, pas d'animation de tracé avec `prefers-reduced-motion`.

## Tokens

`Data-viz/series/1..3` · `Data-viz/gridline` · `Data-viz/axis-label` · `Data-viz/highlight` · `Data-viz/current-period` · `Background/elevated`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-axis` · `Chart-legend` · `Chart-tooltip` · `Area-graph` · `Skeleton` · `Empty-state` · `KPI`.
