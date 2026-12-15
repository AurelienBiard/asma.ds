# Composant Spider-chart

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-axis`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`). Même structure que `Polar-chart` et `Donut-chart` (Layout Side|Stacked, légende en liste).

Graphe radar (« spider ») : **comparer le profil de 2 à 3 séries** sur 4 à 8 critères de même échelle. Chaque critère est un axe partant du centre, chaque série un polygone. 8 variantes (2 Layout × 4 State).

## Propriétés du composant Figma

- **Layout** (variant) : `Side` (640 px, graphe 280 × 240 à gauche, légende à droite) / `Stacked` (311 px, légende dessous).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Dans un `Chart-frame`, désactiver `Show-legend` : le graphe porte sa propre légende (`Chart-legend` `Layout=List`, `Count=3`, `Show-value`). Le nombre d'axes (5 dans la variante) et de séries (3) se règle à l'assemblage.

## Quand l'utiliser

Comparer des **profils** (évaluation multicritère, compétences, qualité perçue) où la forme globale compte. Valeurs précises → `Bar-horizontal` / `Bar-vertical`. Évolution dans le temps → `Line-graph`. Part d'un tout → `Donut-chart`. **Forme déprioritisée** (lecture des aires peu fiable) : au-delà de 3 séries ou de 8 axes, passer aux barres ou à des petits multiples.

## Anatomie

1. **Axes** : un filet 1 px `Data-viz/gridline` du centre à chaque sommet, premier axe en haut, sens horaire. 2. **Anneaux de repère** : polygones 1 px `Data-viz/gridline` à 25, 50, 75 et 100 % du maximum. 3. **Libellés d'axe** : `Body/SM`, `Data-viz/axis-label`, hors du polygone extérieur, jamais coupés. 4. **Séries** : trait 2 px `Data-viz/series/n`, aire pleine à `Opacity/10`, **marqueur 8 px** à chaque sommet avec anneau de 2 px `Background/elevated`. 5. **Légende** `Layout=List`, `Show-value` (valeur moyenne de la série).

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Grille, libellés, séries, légende. |
| Hover | Série survolée pleine, **les autres à `Opacity/40`** ; `Chart-tooltip` (`Rows=3` : valeurs par critère). Aussi au focus clavier. |
| Loading | Grille conservée, polygone en `Skeleton` (`Background/disabled`), légende en `Skeleton`. |
| Empty | `Empty-state` `Size=Compact`, jamais un polygone à 0. |

## Règles

- **Une seule échelle** pour tous les axes, de 0 au maximum, rappelée dans la description du cadre ; ne jamais mélanger des unités ou des sens (plus haut = mieux sur tous les axes).
- **Ordre des axes constant** et significatif ; l'ordre change l'aire, donc la lecture. Ne pas trier pour « embellir ».
- Au plus 3 séries ; l'aire à `Opacity/10` garde les polygones superposés lisibles, jamais d'aire opaque.
- Aucune valeur écrite sur le graphe ; les valeurs sont dans la bulle et la vue tableau.

## Accessibilité

Voir `Chart-frame`. En complément : séries 1 à 3 validées en Light et Dark ; l'identité ne repose pas sur la couleur seule (légende nommée et valorisée, marqueurs) ; `role="img"` avec résumé textuel ; vue tableau obligatoire ; ← → entre axes, ↑ ↓ entre séries ; pas d'animation de tracé avec `prefers-reduced-motion`.

## Tokens

`Data-viz/series/1..3` · `Data-viz/gridline` · `Data-viz/axis-label` · `Background/elevated` · `Background/disabled` · `Opacity/10`, `Opacity/40`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-legend` (List) · `Chart-tooltip` · `Polar-chart` · `Radial-bar-chart` · `Bar-horizontal` · `Skeleton` · `Empty-state`.
