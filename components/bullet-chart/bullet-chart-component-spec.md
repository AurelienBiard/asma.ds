# Composant Bullet-chart

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Graphe en balle : **compare une valeur mesurée à un objectif** sur une échelle à plages qualitatives, dans un format linéaire très dense. Plusieurs lignes se superposent sans gêner la lecture. 4 variantes (State) et une propriété booléenne.

## Propriétés du composant Figma

- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.
- **Show-target** (Boolean, défaut `true`) : repère d'objectif sur chaque ligne et sa légende « Objectif ».

## Anatomie

1. **En-tête de ligne** : libellé (`Body/SM`, `Text/secondary`) à gauche, valeur (`Misc/Label`) à droite. 2. **Plages qualitatives** (3) : `Text/tertiary` à `Opacity/20` puis `Opacity/10`, puis `Background/sunken`, de la plus sombre à la plus claire. 3. **Barre de mesure** `Data-viz/series/1`, 8 px. 4. **Repère d'objectif** `Text/primary`, 2 × 16 px, centré sur la piste. 5. **Légende** : repère + « Objectif ».

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Lignes, plages, mesure, objectif. |
| Hover | Ligne survolée pleine, **les autres à `Opacity/40`** ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | En-têtes et pistes en `Skeleton`, légende masquée. |
| Empty | `Empty-state` `Size=Compact`. |

## Règles

- **Même échelle** (0 à 100 %, ou 0 au maximum) pour toutes les lignes d'un graphe.
- Plages en **gris neutres, jamais en couleurs de statut** ; leur signification (insuffisant, correct, bon) est donnée dans la description.
- Valeur et objectif écrits en texte (en-tête, bulle, vue tableau) : la position seule ne porte pas l'information.
- Un seul indicateur à mettre en avant → `Indicator-graph` ou `KPI`.

## Accessibilité

Voir `Chart-frame` : `role="img"` avec résumé textuel, vue tableau obligatoire, aucune information portée par la couleur seule, pas d'animation avec `prefers-reduced-motion`. ↑ ↓ entre lignes.

## Tokens

`Data-viz/series/1` · `Text/primary`, `Text/secondary`, `Text/tertiary` · `Background/sunken` · `Opacity/10`, `Opacity/20`, `Opacity/40` · `Background/disabled` · `Radius/control`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-tooltip` · `Indicator-graph` · `KPI` · `Progress` · `Skeleton` · `Empty-state`.
