# Composant Segmented-bar

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Barre unique découpée en segments : **répartition d'un total en 2 à 6 parts**, de façon compacte. C'est l'alternative préférée à `Donut-chart` et `Pie-chart` quand la place compte ou que la répartition se répète (listes, cartes). 8 variantes (2 Size × 4 State).

## Propriétés du composant Figma

- **Size** (variant) : `Default` (16 px) / `Tall` (40 px, plus visible).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Largeur : 640 dans la variante, s'adapte au cadre (les segments suivent en proportion). Dans un `Chart-frame`, désactiver `Show-legend` : le composant porte sa légende.

## Anatomie

1. **Segments** `Data-viz/series/n`, largeur proportionnelle à la valeur, **2 px d'écart** entre eux, bouts extérieurs arrondis (`Radius/control`), aucun arrondi entre segments. 2. **Légende** `Chart-legend` `Layout=List`, `Show-value`, toujours visible (nom, valeur).

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Barre et légende. |
| Hover | Segment survolé plein, **les autres à `Opacity/40`** ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | Barre et lignes de légende en `Skeleton` (`Background/disabled`). |
| Empty | `Empty-state` `Size=Compact`, jamais une barre à 0. |

## Règles

- 2 à 6 parts ; au-delà, regrouper en « Autre » ou passer à `Bar-horizontal`. Segments triés par valeur décroissante sauf ordre naturel.
- Séries 5 et 6 uniquement avec légende nommée et valorisée (second encodage obligatoire).
- Aucune valeur écrite dans les segments ; elles sont dans la légende, la bulle et la vue tableau.
- Pour comparer des valeurs précises : `Bar-horizontal`.

## Accessibilité

Voir `Chart-frame` : `role="img"` avec résumé textuel, vue tableau obligatoire, aucune information portée par la couleur seule, pas d'animation avec `prefers-reduced-motion`. ← → entre segments.

## Tokens

`Data-viz/series/1..6` · `Opacity/40` · `Background/disabled` · `Radius/control`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-legend` (List) · `Chart-tooltip` · `Donut-chart` · `Pie-chart` · `Bar-horizontal` · `Skeleton` · `Empty-state`.
