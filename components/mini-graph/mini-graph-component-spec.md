# Composant Mini-graph

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15, repris le 2026-12-15 (8) pour **remplacer le `Sparkline`** du KPI. Composant autonome, **ne repose pas** sur `Chart-frame`.

Mini graphique **sans axe, sans grille, sans légende ni infobulle**, à placer dans une ligne de tableau, une liste, une carte ou près d'un chiffre : il donne la **forme** d'une tendance, jamais la valeur. 30 variantes et une propriété booléenne.

## Propriétés du composant Figma

- **Type** (variant) : `Line` (trait 2 px) / `Area` (trait + aire à `Opacity/10`) / `Bar` (9 barres, la dernière pleine, les autres à `Opacity/60`).
- **Trend** (variant) : `Neutral` (irrégulier, sans jugement) / `Positive` (montée) / `Negative` (descente) / `Stagnant` (courbe quasi plate, valeur qui ne bouge pas). Mêmes versions que l'ancien `Sparkline`.
- **Surface** (variant) : `None` (120 × 32, tracé seul) / `Pill` (pastille 96 × 56 : fond `Background/subtle`, radius `Radius/card`, padding `Spacing/component-sm`, tracé 72 × 32). `Pill` est la forme utilisée dans le `KPI`.
- **State** (variant) : `Default` / `Loading` (`Skeleton`, mêmes dimensions ; `Trend=Neutral` uniquement).
- **Show-marker** (Boolean, défaut `true`) : repère le dernier point de `Line` et `Area` (cercle de 6 px avec anneau de surface de 2 px). Désactivé dans le `KPI` (comme l'ancien `Sparkline`).

## Couleurs

`Neutral` et `Stagnant` : `Icon/secondary`. `Positive` : `Feedback/Success/icon`. `Negative` : `Feedback/Danger/icon`. Ce choix est une **exception assumée** à la règle « jamais de couleur de statut dans un graphe » (`data_viz`) : le mini-graphe est un **habillage de valeur** qui prolonge un `Tag` de variation, jamais un graphe lu seul. La couleur ne porte donc jamais le sens seule : le texte (valeur, variation, `Tag` signé) est toujours à côté.

## Quand l'utiliser

Colonne de tendance d'un tableau, liste de métriques, carte compacte ; dans le `KPI`, `Surface=Pill`. Une valeur à mettre en avant avec sa variation → `KPI`. Un graphe à lire ou à explorer → `Line-graph` ou `Area-graph`.

## Règles

- **Décoratif** : `aria-hidden`, aucune interaction. La valeur et la variation sont **toujours écrites en texte** à côté.
- Une seule série, jamais de légende ; échelle propre à chaque mini-graphe (la forme, pas la comparaison de valeurs entre lignes).
- **Forme indicative** : le tracé Figma est un placeholder. En code, tracer les vraies données en SVG (points normalisés sur la boîte 72 × 32 ou 120 × 32) ; `Stagnant` = amplitude faible, centrée dans la boîte.
- Mobile dans le `KPI` : la pastille passe sous la valeur, pleine largeur × 56, le tracé suit la largeur.

## Accessibilité

Ne jamais être le seul porteur d'une valeur ou d'un statut ; contraste du trait ≥ 3:1 sur la surface (vérifier `Icon/secondary` sur `Background/subtle`).

## Tokens

`Icon/secondary` · `Feedback/Success/icon`, `Feedback/Danger/icon` · `Background/subtle`, `Background/elevated` (anneau du marqueur), `Background/disabled` (Loading) · `Radius/card`, `Radius/3xs` · `Spacing/component-sm` · `Opacity/10`, `Opacity/60`. Aucun nouveau token.

## Composants liés

`KPI` (`Surface=Pill`) · `Table` · `Tag` · `Skeleton` · `Line-graph` · `Area-graph`.
