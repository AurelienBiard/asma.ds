# Composant Pie-chart

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`). Même structure que `Donut-chart`.

Graphe en secteurs : **répartition d'un tout en 2 à 6 parts**, en disque plein, légende en liste avec valeurs et pourcentages. 8 variantes (2 Layout × 4 State).

## Propriétés du composant Figma

- **Layout** (variant) : `Side` (640 px : disque à gauche, légende à droite, desktop) / `Stacked` (311 px : légende sous le disque, mobile).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Le nombre de parts (2 à 6) et les données se règlent à l'assemblage ; le composant en montre 4. Dans un `Chart-frame`, désactiver `Show-legend` : le pie porte sa propre légende (`Chart-legend` `Layout=List`).

## Quand l'utiliser (et quand ne pas)

Forme **déprioritisée** : on compare mal des angles et des aires.

- **Oui** : un seul tout, 6 parts au plus, dont une part dominante à repérer d'un coup d'œil, sans total à mettre en avant.
- **Donut-chart** si un total doit apparaître au centre.
- **Non** : comparer des parts proches, suivre une évolution ou comparer plusieurs touts → barres. Un ratio contre une limite → `Progress`. Une valeur unique → `KPI`.

## Anatomie

1. **Disque** : 240 px. Parts dans l'ordre des séries (1 à 6), de 12 h dans le sens horaire, la plus grande en premier. **2 px de fond de surface** entre parts (contour `Background/elevated` de 2 px centré sur la limite), aucune bordure colorée.
2. **Légende** : `Chart-legend` `Layout=List`, `Show-value`, clés en pastille (`Key=Dot`).
3. Aucune étiquette dans les parts, aucune part éclatée, aucun total au centre : les valeurs sont dans la légende et la bulle.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Disque et légende. |
| Hover | Part survolée pleine, **les autres à `Opacity/40`** ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | Disque et lignes de légende en `Skeleton` (`Background/disabled`), mêmes dimensions. |
| Empty | `Empty-state` `Size=Compact`, jamais un disque vide ou à 0. |

## Comportement

Identique au `Donut-chart` : ← → entre parts, masquer une part par la légende recalcule les pourcentages (jamais la dernière), regroupement de la queue dans « Autres » au-delà de 6 parts, rafraîchissement sans squelette qui clignote.

## Accessibilité

Voir `Chart-frame` et `Donut-chart` : séries 5 et 6 uniquement avec second encodage (légende nommée et valorisée, ordre fixe, 2 px de surface) ; `role="img"` avec résumé ; vue tableau obligatoire ; pas d'animation de tracé avec `prefers-reduced-motion`.

## Tokens

`Data-viz/series/1..6` · `Background/elevated` (séparation) · `Background/disabled` (Loading) · `Opacity/40` · `Spacing/component-xl`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-legend` (Layout=List) · `Chart-tooltip` · `Donut-chart` · `Skeleton` · `Empty-state` · `Progress` · `KPI`.
