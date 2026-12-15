# Composant Polar-chart

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-axis`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`). Même structure que `Donut-chart` (Layout Side|Stacked, légende en liste).

Graphe polaire (aire polaire) : **comparer des valeurs de 3 à 6 catégories** sur des secteurs d'angle égal, le rayon variant avec la valeur. 8 variantes (2 Layout × 4 State).

## Propriétés du composant Figma

- **Layout** (variant) : `Side` (640 px, graphe à gauche et légende à droite, desktop) / `Stacked` (311 px, légende dessous, mobile).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Dans un `Chart-frame`, désactiver `Show-legend` : le graphe porte sa propre légende (`Chart-legend` `Layout=List`, `Show-value`).

## Quand l'utiliser

Catégories avec un ordre ou un cycle naturel (mois, orientations, heures) ou lecture circulaire pertinente. **Forme déprioritisée** : comparer précisément → barres ; part d'un tout → `Donut-chart` ou `Pie-chart`.

## Anatomie

1. **Secteurs** de 60° (6 catégories), du haut dans le sens horaire, dans l'ordre des séries ; **rayon = rayon maximal × √(valeur / maximum)** pour que l'**aire** encode la valeur. 2 px de surface entre secteurs. 2. **Anneaux de repère** : 1 px `Data-viz/gridline` à des valeurs rondes (10, 20, 40 dans l'exemple). 3. **Légende** `Layout=List` avec valeurs.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Graphe et légende. |
| Hover | Élément survolé plein, **les autres à `Opacity/40`** ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | Formes et lignes de légende en `Skeleton` (`Background/disabled`), mêmes dimensions. |
| Empty | `Empty-state` `Size=Compact`, jamais un graphe à 0. |

## Règles

- Valeurs positives uniquement ; l'origine est le centre (0).
- Aucune étiquette dans les secteurs ; les valeurs sont dans la légende et la bulle.
- 3 à 6 catégories ; au-delà, barres.

## Accessibilité

Voir `Chart-frame` et `Donut-chart` : séries 5 et 6 uniquement avec second encodage (légende nommée et valorisée, ordre fixe) ; `role="img"` avec résumé ; vue tableau obligatoire ; ← → entre éléments ; pas d'animation de tracé avec `prefers-reduced-motion`.

## Tokens

`Data-viz/series/1..6` · `Data-viz/gridline` · `Background/sunken` · `Background/disabled` · `Background/elevated` · `Opacity/40` · `Spacing/component-xl`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-legend` (List) · `Chart-tooltip` · `Donut-chart` · `Pie-chart` · `Skeleton` · `Empty-state`.
