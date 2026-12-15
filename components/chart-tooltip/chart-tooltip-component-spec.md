# Composant Chart-tooltip

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-13. Socle commun des graphes. Règles communes : voir `components/chart-frame/`.

Bulle de données affichée au survol (ou au focus) d'un point d'un graphe : **une seule bulle** liste toutes les séries à cette abscisse. Ce n'est pas le `Tooltip` ASMA (aide courte, une phrase) : il en reprend la surface, mais son contenu est structuré (en-tête + lignes de valeurs). 3 variantes (Rows) + une propriété booléenne.

## Propriétés du composant Figma

- **Rows** (variant) : `1` / `2` / `3` : nombre de lignes de séries.
- **Show-total** (Boolean, défaut `false`) : ligne « Total » ajoutée (aire empilée, barres empilées).
- **Header** (Text, défaut `"Mars 2026"`) : l'abscisse survolée.

Les noms et valeurs de lignes d'exemple (`Série 1`… `1 240`) sont remplacés par les données.

## Anatomie

- **Surface** : comme `Tooltip` : `Background/elevated`, contour `Border/default` 1 px, rayon `Radius/control`, **sans flèche** (le repère est le curseur vertical du graphe). Padding `Spacing/component-sm` (12) / `Spacing/component-xs` (8).
- **En-tête** : abscisse en `Body/SM`, `Text/secondary`.
- **Ligne de série** : clé 16 × 2 (`Data-viz/series/n`) · nom `Body/SM` `Text/secondary` · valeur `Misc/Label` (Semi Bold), `Text/primary`, alignée à droite (`tabular-nums`).
- **Ligne Total** : séparée par un filet `Border/subtle`, libellé `Text/secondary`, valeur bold.

## Comportement

- Suit le curseur vertical : se place à droite du point, **bascule à gauche** près du bord droit, reste dans le cadre du graphe.
- S'ouvre au survol, au **focus clavier** (flèches ← → déplacent d'un point) et au toucher (appui). Se ferme à la sortie, au blur et avec Échap.
- Contenu inséré par `textContent` (jamais `innerHTML`).
- Une infobulle **ne doit jamais être le seul accès** à une valeur : la vue tableau du `Chart-frame` donne la même information.

## Accessibilité

- La bulle est `aria-hidden` ; le point focalisé annonce « Mars 2026, Série 1 : 1 240, Série 2 : … » via `aria-live="polite"` ou `aria-label`.
- Cible de survol : bande verticale de **largeur ≥ 24 px** par abscisse, pas le seul pixel du point.

## Tokens

`Background/elevated` · `Border/default` · `Border/subtle` (filet Total) · `Text/primary` · `Text/secondary` · `Data-viz/series/n` · `Radius/control` · `Spacing/component-xs` / `component-sm` · text styles `Body/SM` (en-tête, noms) et `Misc/Label` (valeurs).

## Composants liés

`Tooltip` (aide) · `Chart-legend` · `Chart-frame` · `Area-graph`.
