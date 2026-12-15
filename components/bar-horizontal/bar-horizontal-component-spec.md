# Composant Bar-horizontal

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-axis`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Graphe en barres horizontales : **comparer des valeurs précises entre catégories**, surtout quand les noms sont longs ou qu'il s'agit d'un classement. 8 variantes (2 Type × 4 State).

## Propriétés du composant Figma

- **Type** (variant) : `Grouped` (une barre par série, 10 px, 2 px d'écart) / `Stacked` (une barre de 24 px par catégorie, segments juxtaposés).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Dimensions : 640 × 240 (axe des catégories 80 px + zone de tracé 552 × 216 + axe des valeurs 24 px) ; la largeur s'adapte au cadre. Utilise les axes `Axis=Y-categories` (une étiquette par rangée) et `Axis=X-values` (0 au maximum), voir `Chart-axis`.

## Quand l'utiliser

Noms longs, classements, nombreuses catégories (jusqu'à ~15, en défilant au-delà). Trier par valeur décroissante sauf ordre naturel (dates, tranches). Peu de périodes → `Bar-vertical`.

## Anatomie

1. **Axe des catégories** et **axe des valeurs** (`Chart-axis`) · 2. **Grille** : 5 filets 1 px `Data-viz/gridline` · 3. **Barres** : fines, `Data-viz/series/n`, bout de donnée arrondi (`Radius/control`) ancré à la ligne de base, **aucune bordure** · 4. **Séparation** : 2 px d'écart entre barres d'un groupe et de fond de surface entre segments empilés · 5. **Survol** : bande surlignée (`Background/sunken`) + `Chart-tooltip` (`Rows=3`, `Show-total` en `Stacked`).

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Barres, grille, axes. |
| Hover | Default + la rangée surlignée + `Chart-tooltip`. Aussi au focus clavier. |
| Loading | Grille et axes conservés, `Skeleton` en forme de barres, mêmes dimensions. |
| Empty | Grille et axes conservés, `Empty-state` `Size=Compact` centré, jamais des barres à 0. |

## Règles propres aux barres

- L'axe des valeurs **commence à 0** : la longueur encode la valeur, jamais de troncature.
- Barres fines par défaut ; pas de dégradé ni d'ombre ; pas de valeur sur chaque barre (étiquette directe parcimonieuse : extrême, dernière valeur) ; les valeurs sont dans la bulle et la vue tableau.
- `Grouped` : au plus 3 séries ; au-delà, petits multiples. `Stacked` : le total est lisible, la valeur d'un segment intermédiaire non ; ordre d'empilement constant (série 1 près de la ligne de base), valeurs positives uniquement.
- Une seule barre n'est pas un graphe : utiliser un `KPI`.

## Accessibilité

Voir `Chart-frame`. En complément : contraste des barres ≥ 3:1 sur `Background/elevated` (Light et Dark, validé pour les séries 1 à 3) ; zone de survol ≥ 24 px ; `role="img"` avec résumé ; vue tableau obligatoire ; ← → entre catégories.

## Tokens

`Data-viz/series/1..3` · `Data-viz/gridline` · `Data-viz/axis-label` · `Background/sunken` (survol) · `Background/elevated` (séparation) · `Radius/control`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-axis` · `Chart-legend` · `Chart-tooltip` · `Skeleton` · `Empty-state` · `KPI` · `Line-graph` · `Area-graph`.
