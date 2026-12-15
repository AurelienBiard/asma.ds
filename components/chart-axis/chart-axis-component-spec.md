# Composant Chart-axis

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-13. Socle commun des graphes (Area graph, puis Bar, Line, Donut). Règles communes : voir `components/chart-frame/`.

Bande de graduations d'un graphe : étiquettes d'un axe, sans la grille (qui appartient à la zone de tracé). 4 variantes (Axis).

## Propriétés du composant Figma

- **Axis** (variant) : `X` (catégories ou dates, une étiquette par colonne) / `Y` (valeurs, de bas en haut) / `X-values` (valeurs en bas d'un graphe horizontal, de 0 au maximum, étiquettes centrées sur les graduations) / `Y-categories` (catégories à gauche d'un graphe horizontal, une étiquette par rangée, largeur 80, alignées à droite).
- **Labels** : 5 étiquettes d'exemple (`Jan` … `Mai` pour X, `0` … `40` pour Y). Le nombre et le texte dépendent des données : ils se remplacent à l'assemblage, comme les lignes d'une `Table`.

## Anatomie

- **Axis=X** : rangée horizontale, étiquettes réparties à intervalles égaux sous la zone de tracé, hauteur 24.
- **Axis=Y** : colonne verticale, étiquettes alignées à droite, valeurs croissantes **de bas en haut**, largeur 40, une étiquette par ligne de grille.
- Texte : `Body/SM` (12/16, lisible ; `Body/XS` est réservé aux messages de validation), couleur `Data-viz/axis-label`. Jamais la couleur d'une série.
- Chiffres de l'axe Y : `tabular-nums` en code (alignement vertical).

## Règles

- **Un seul axe Y.** Jamais de double axe : deux mesures d'échelles différentes = deux graphes, des petits multiples, ou des valeurs indexées sur une base commune.
- L'axe Y d'une aire **commence à 0** (la surface encode la valeur).
- 4 à 6 graduations maximum ; valeurs arrondies (0, 10, 20…). Unité dans le titre du graphe ou après la dernière valeur, jamais répétée sur chaque étiquette.
- Pas de ligne d'axe séparée : la ligne de base est la ligne de grille à 0.
- Étiquettes X : si elles se chevauchent, en afficher une sur deux (jamais pivoter à 45°, jamais tronquer).

## Accessibilité

- L'axe est décoratif pour les lecteurs d'écran (`aria-hidden`) : les valeurs sont portées par la **vue tableau** du `Chart-frame`.
- Contraste de `Data-viz/axis-label` : ≥ 4,5:1 sur `Background/elevated` (Light `#475569`, Dark `#94a3b8`).

## Tokens

`Data-viz/axis-label` (texte) · text style `Body/SM` · `Spacing/component-2xs` (4) entre étiquette et zone de tracé. Aucun nouveau token.

## Composants liés

`Chart-frame` (contient les axes) · `Area-graph`.
