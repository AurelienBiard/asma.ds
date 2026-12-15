# Composant Chart-legend

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-13. Socle commun des graphes. Règles communes : voir `components/chart-frame/`.

Légende d'un graphe à **2 séries ou plus** : associe chaque série à sa couleur et à son nom, et permet de la masquer. Famille de 2 composants : `Chart-legend-item` (la brique) et `Chart-legend` (l'assemblage). Étendue le 2026-12-15 pour le `Donut-chart` : séries 4 à 6, clé en pastille, valeur, disposition en liste.

## Propriétés du composant Figma

**Chart-legend-item** — 24 variantes :
- **Series** (variant) : `1` à `6`. Choisit la couleur de la clé (`Data-viz/series/n`).
- **State** (variant) : `Default` / `Off`.
- **Key** (variant) : `Line` (trait 16 × 2, graphes en aire et en ligne) / `Dot` (pastille 8 px, graphes en barres et en anneau).
- **Label** (Text, défaut `"Série"`) · **Show-value** (Boolean, défaut `false`) · **Value** (Text, défaut `"1 240 · 52 %"`, `Misc/Label`, `Text/primary`) : valeur et part, alignées à droite quand l'item est en pleine largeur.

**Chart-legend** — 10 variantes :
- **Count** (variant) : `2` à `6`.
- **Layout** (variant) : `Inline` (items `Key=Line` espacés de `Spacing/component-md`, retour à la ligne autorisé, sous un graphe en aire ou en ligne) / `List` (colonne de 280 px, items `Key=Dot` en pleine largeur avec `Show-value`, espacés de `Spacing/component-2xs`, à côté ou sous un anneau).

## Anatomie

- **Clé** : `Key=Line` = trait court de **16 × 2 px** (la forme du tracé, une « line key »), `Key=Dot` = pastille pleine de **8 px** (forme d'une barre ou d'une part), couleur `Data-viz/series/n`.
- **Libellé** : `Body/SM`, `Text/primary`. Jamais la couleur de la série.
- Cible interactive : l'élément entier, **hauteur 24 minimum**.

## Correspondance State → tokens

| State | Clé | Libellé / valeur |
|---|---|---|
| Default | `Data-viz/series/n` | `Text/primary` |
| Off | `Border/subtle` | `Text/tertiary` (la clé grisée suffit, pas de texte barré), valeur comprise |

Hover : fond `Background/subtle`, rayon `Radius/control`. Focus : contour `Border/focus` 2 px à l'extérieur (comportement, pas variante).

## Comportement

- Clic ou Entrée/Espace : **masque / affiche** la série (`aria-pressed`). La couleur d'une série ne change jamais quand une autre est masquée (la couleur suit l'entité, pas son rang).
- On ne peut pas masquer la dernière série visible.
- **Aucune légende pour une série unique** : le titre du graphe la nomme.
- Placée **sous** le graphe (par défaut) ou à droite sur grand écran. L'ordre est celui de l'empilement ou de la valeur finale, jamais alphabétique si cela contredit le tracé.

## Accessibilité

- Chaque item est un `button` avec `aria-pressed` ; groupe `role="group"` nommé « Séries du graphique ».
- L'identité d'une série ne repose **jamais sur la couleur seule** : la légende donne le nom, le tooltip et la vue tableau aussi. Écarts adjacents mesurés par `validate_palette.js` : séries 1-3 ΔE ≥ 16 en CVD (Light et Dark), conforme.

## Tokens

`Data-viz/series/1..3` · `Text/primary` · `Text/tertiary` · `Border/subtle` · `Background/subtle` · `Spacing/component-xs` (8, clé ↔ libellé) · `Spacing/component-md` (16, entre items).

## Composants liés

`Chart-frame` · `Chart-tooltip` (mêmes clés) · `Count` (jamais un Tag pour une série).
