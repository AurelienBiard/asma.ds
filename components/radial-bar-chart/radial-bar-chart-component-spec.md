# Composant Radial-bar-chart

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-axis`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`). Même structure que `Donut-chart` (Layout Side|Stacked, légende en liste).

Barres radiales : **une barre en arc par catégorie** sur des anneaux concentriques, la longueur de l'arc encodant la valeur contre un maximum commun. 8 variantes (2 Layout × 4 State).

## Propriétés du composant Figma

- **Layout** (variant) : `Side` (640 px, graphe à gauche et légende à droite, desktop) / `Stacked` (311 px, légende dessous, mobile).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Dans un `Chart-frame`, désactiver `Show-legend` : le graphe porte sa propre légende (`Chart-legend` `Layout=List`, `Show-value`).

## Quand l'utiliser

Avancement ou taux de 2 à 4 catégories vers un objectif commun. Comparaison fine entre valeurs proches → barres. Un seul taux → `Progress` ou `Indicator-graph`.

## Anatomie

1. **Anneaux concentriques** de 14 px, 6 px d'écart, le plus grand à l'extérieur. 2. **Piste** `Background/sunken` sur 270° (le quart supérieur gauche reste ouvert). 3. **Valeur** : arc `Data-viz/series/n` de longueur proportionnelle à la valeur (départ à 12 h, sens horaire). 4. **Légende** `Layout=List` avec valeurs.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Graphe et légende. |
| Hover | Élément survolé plein, **les autres à `Opacity/40`** ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | Formes et lignes de légende en `Skeleton` (`Background/disabled`), mêmes dimensions. |
| Empty | `Empty-state` `Size=Compact`, jamais un graphe à 0. |

## Règles

- Un maximum commun pour tous les anneaux, rappelé dans la description du cadre.
- Valeurs en pourcentage du maximum ; ne jamais comparer des maxima différents sur un même graphe.
- 2 à 4 anneaux ; au-delà, barres horizontales.

## Accessibilité

Voir `Chart-frame` et `Donut-chart` : séries 5 et 6 uniquement avec second encodage (légende nommée et valorisée, ordre fixe) ; `role="img"` avec résumé ; vue tableau obligatoire ; ← → entre éléments ; pas d'animation de tracé avec `prefers-reduced-motion`.

## Tokens

`Data-viz/series/1..6` · `Data-viz/gridline` · `Background/sunken` · `Background/disabled` · `Background/elevated` · `Opacity/40` · `Spacing/component-xl`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-legend` (List) · `Chart-tooltip` · `Donut-chart` · `Pie-chart` · `Skeleton` · `Empty-state`.
