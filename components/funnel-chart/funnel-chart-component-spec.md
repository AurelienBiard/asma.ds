# Composant Funnel-chart

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Entonnoir : **étapes successives d'un parcours** et ce qui se perd entre chacune. Les barres centrées décroissent d'une étape à la suivante. 4 variantes (State) et une propriété booléenne.

## Propriétés du composant Figma

- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.
- **Show-conversion** (Boolean, défaut `true`) : taux de passage entre deux étapes (« ↓ 62 % »).

## Anatomie

1. **Libellé d'étape** (`Body/SM`, `Text/secondary`, 96 px). 2. **Barre** `Data-viz/series/1`, 32 px, `Radius/control`, **centrée** dans la piste, largeur proportionnelle à la valeur (première étape = 100 %). 3. **Valeur** (`Misc/Label`, `Text/primary`, alignée à droite). 4. **Taux de passage** entre étapes (`Body/SM`, `Text/secondary`) : valeur de l'étape ÷ valeur de l'étape précédente.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Étapes, valeurs, taux. |
| Hover | Étape survolée pleine, **les autres à `Opacity/40`** ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | Libellés, barres et valeurs en `Skeleton`, taux masqués. |
| Empty | `Empty-state` `Size=Compact`. |

## Règles

- Parcours **séquentiel** où chaque étape est un sous-ensemble de la précédente ; 3 à 7 étapes, ordre fixe du haut vers le bas, une seule couleur.
- Valeurs et taux écrits en texte : la largeur seule ne porte pas l'information.
- Étapes non emboîtées ou valeurs qui ne décroissent pas → `Bar-horizontal`.

## Accessibilité

Voir `Chart-frame` : `role="img"` avec résumé textuel, vue tableau obligatoire, aucune information portée par la couleur seule, pas d'animation avec `prefers-reduced-motion`. ↑ ↓ entre étapes.

## Tokens

`Data-viz/series/1` · `Text/primary`, `Text/secondary` · `Opacity/40` · `Background/disabled` · `Radius/control`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-tooltip` · `Bar-horizontal` · `Skeleton` · `Empty-state`.
