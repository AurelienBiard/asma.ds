# Composant Heatmap

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Grille de cellules dont l'**intensité encode une valeur** : repère les périodes fortes et faibles d'un coup d'œil (jour × semaine, heure × jour). 8 variantes (2 Size × 4 State).

## Propriétés du composant Figma

- **Size** (variant) : `Default` (cellules 28 px, écart 4 px) / `Compact` (16 px, écart 2 px).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

La variante montre 5 semaines × 7 jours ; le nombre de lignes et de colonnes se règle à l'assemblage. Les cellules gardent une taille fixe (elles sont carrées).

## Anatomie

1. **Étiquettes de colonnes** (jours) et **de lignes** (semaines) : `Body/SM`, `Data-viz/axis-label`. 2. **Cellules** `Radius/3xs`, 5 niveaux : 0 = `Background/sunken` (aucune donnée ou valeur nulle), 1 à 4 = `Data-viz/sequential/200`, `400`, `600`, `800`. 3. **Échelle** « Moins [5 pas] Plus » (`Body/SM`, `Text/secondary`), toujours visible.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Grille, étiquettes, échelle. |
| Hover | Cellule survolée avec **contour 2 px `Data-viz/highlight`**, les autres à `Opacity/40` ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | Cellules en `Skeleton` (`Background/disabled`), échelle masquée. |
| Empty | `Empty-state` `Size=Compact`. |

## Règles

- **Une seule teinte** (rampe séquentielle), en pas de luminosité ; jamais de rampe divergente ni de couleurs de statut (`Feedback/*`).
- 5 niveaux au plus : les pas voisins se distinguent mal au-delà. Seuils des niveaux définis par le produit et rappelés dans la description.
- Montrer des **tendances de fond**, pas des valeurs précises : la valeur exacte est dans la bulle et la vue tableau.

## Accessibilité

Voir `Chart-frame` : `role="img"` avec résumé textuel, vue tableau obligatoire, aucune information portée par la couleur seule, pas d'animation avec `prefers-reduced-motion`. Navigation cellule par cellule aux flèches. L'intensité ne se lit pas dans la teinte seule : valeur dans la bulle et la vue tableau.

## Tokens

`Data-viz/sequential/200,400,600,800` · `Data-viz/highlight` · `Data-viz/axis-label` · `Background/sunken` · `Background/disabled` · `Opacity/40` · `Radius/3xs`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-tooltip` · `Calendar` · `Skeleton` · `Empty-state`.
