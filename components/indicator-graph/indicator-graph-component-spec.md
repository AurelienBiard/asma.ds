# Composant Indicator-graph

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. Composant autonome, **ne repose pas** sur `Chart-frame` (un seul indicateur, sans axes ni légende).

> **Hypothèse de conception** : le Storybook de référence n'a pas pu être lu ; « Indicator graph » est construit comme une **jauge en demi-cercle**. À corriger si la référence est autre.

Jauge : **une valeur unique dans une plage**, avec une cible facultative et un statut. 8 variantes (4 Status × 2 State) et une propriété booléenne.

## Propriétés du composant Figma

- **Status** (variant) : `Neutral` (série 1, aucun jugement) / `Success` / `Warning` / `Danger` (tokens `Feedback/*/icon`).
- **State** (variant) : `Default` / `Loading` (`Skeleton`, mêmes dimensions).
- **Show-target** (Boolean, défaut `true`) : repère radial de la cible et libellé « Objectif : … ».

## Anatomie

1. **Arc** de 180° (240 px, épaisseur 20) : piste `Background/sunken`, valeur en `Data-viz/series/1` (`Neutral`) ou `Feedback/Success|Warning|Danger/icon`. 2. **Bornes** `0` et le maximum, `Body/SM`, `Data-viz/axis-label`. 3. **Valeur** au centre (`Display/SM`, `Text/primary`) et **libellé** (`Body/SM`, `Text/secondary`). 4. **Cible** : repère fin `Text/primary` sur l'arc. 5. **Tag** de statut (instance de `Tag` `Size=Small`, texte « Objectif atteint », « À surveiller », « Sous le seuil ») pour `Success`, `Warning`, `Danger`.

## Règles

- **Le statut n'est jamais porté par la couleur seule** : le `Tag` donne un texte. Les couleurs de statut viennent de `Feedback/*`, jamais des séries `Data-viz` (réservées à l'identité).
- Le produit calcule le statut à partir de seuils ; le composant ne le déduit pas de la valeur.
- Un seul indicateur à la fois. Plusieurs indicateurs côte à côte → `KPI` ; avancement linéaire → `Progress` ; tendance → `Line-graph`.
- Pas d'aiguille ni de graduations décoratives.

## Accessibilité

`role="meter"` avec `aria-valuenow`, `aria-valuemin`, `aria-valuemax` et un nom accessible ; la cible est annoncée dans le texte (« Objectif : 85 % »). Contraste de l'arc ≥ 3:1 sur la surface.

## Tokens

`Data-viz/series/1` · `Feedback/Success|Warning|Danger/icon` · `Background/sunken` · `Background/disabled` · `Text/primary` · `Text/secondary` · `Data-viz/axis-label` · `Spacing/component-xs`. Aucun nouveau token.

## Composants liés

`Tag` · `Skeleton` · `KPI` · `Progress` · `Line-graph`.
