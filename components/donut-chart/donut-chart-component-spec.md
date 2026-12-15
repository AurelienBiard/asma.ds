# Composant Donut-chart

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-15. S'appuie sur le socle `Chart-frame`, `Chart-legend`, `Chart-tooltip` (règles communes : `components/chart-frame/`).

Graphe en anneau : **répartition d'un tout en 2 à 6 parts**, total au centre, légende en liste avec valeurs et pourcentages. 8 variantes (2 Layout × 4 State).

## Propriétés du composant Figma

- **Layout** (variant) : `Side` (640 px : anneau à gauche, légende à droite, desktop) / `Stacked` (311 px : légende sous l'anneau, mobile).
- **State** (variant) : `Default` / `Hover` / `Loading` / `Empty`.

Le nombre de parts (2 à 6) et les données se règlent à l'assemblage ; le composant en montre 4. Dans un `Chart-frame`, désactiver `Show-legend` : le donut porte sa propre légende (`Chart-legend` `Layout=List`).

## Quand l'utiliser (et quand ne pas)

Le donut est **déprioritisé** : la lecture d'angles est moins précise que celle de longueurs.

- **Oui** : un seul tout, 6 parts au plus, lu d'un coup d'œil, avec un total qui compte (commandes, budget, capacité).
- **Non** : comparer des parts proches, suivre leur évolution ou comparer plusieurs touts → barres (empilées ou segmentées). Un ratio contre une limite → `Progress`. Une valeur unique → `KPI`.

## Anatomie

1. **Anneau** : 240 px de diamètre, épaisseur 32 (trou à 73 %). Parts dans l'ordre des séries (1 à 6), du haut (12 h) dans le sens horaire, la plus grande en premier. **2 px d'écart** entre parts, aucune bordure.
2. **Centre** : total en `Display/SM` `Text/primary` + légende courte en `Body/SM` `Text/secondary`. Aucun texte dans l'anneau.
3. **Légende** : `Chart-legend` `Layout=List`, `Show-value`, clés en pastille 8 px (`Key=Dot`) ; valeur et pourcentage alignés à droite.

## Correspondance State → rendu

| State | Rendu |
|---|---|
| Default | Anneau, total au centre, légende. |
| Hover | Part survolée pleine, **les autres à `Opacity/40`** ; le centre affiche la valeur et le pourcentage de la part ; `Chart-tooltip` (`Rows=1`). Aussi au focus clavier. |
| Loading | Anneau et lignes de légende en `Skeleton` (`Background/disabled`), mêmes dimensions. |
| Empty | `Empty-state` `Size=Compact` (« Aucune donnée sur cette période »), jamais un anneau vide ou à 0. |

## Comportement

- Survol, focus (← → entre parts) ou appui : état Hover. La bulle reste dans le cadre du graphe.
- Clic ou Entrée/Espace sur une ligne de légende : masque la part et **recalcule les pourcentages** (jamais la dernière). La couleur d'une part ne change pas quand une autre est masquée.
- Au-delà de 6 parts, regrouper la queue dans « Autres » (teinte neutre), jamais une 7ᵉ couleur.
- Rafraîchissement : garder le rendu précédent à `Opacity/60`, pas de squelette qui clignote.

## Accessibilité

Voir `Chart-frame`. En complément :
- Séries 1 à 4 : écart CVD ≥ 16 (validé Light et Dark). **Séries 5 et 6** (ambre, fuchsia) : écart de 6,2 en CVD, légal seulement avec second encodage → nom, valeur et pourcentage dans la légende, ordre fixe, 2 px d'écart. L'identité ne repose jamais sur la couleur seule.
- `role="img"` avec résumé (« Répartition des commandes : Web 50 %, Boutique 30 %… ») ; vue tableau obligatoire.
- Zone de survol d'une part ≥ 24 px (épaisseur 32 : conforme) ; pas d'animation de tracé avec `prefers-reduced-motion`.

## Tokens

`Data-viz/series/1..6` · `Background/disabled` (Loading) · `Text/primary` · `Text/secondary` · `Opacity/40` · `Spacing/component-xl` (anneau ↔ légende) · text styles `Display/SM`, `Body/SM`. Aucun nouveau token.

## Composants liés

`Chart-frame` · `Chart-legend` (Layout=List) · `Chart-tooltip` · `Skeleton` · `Empty-state` · `Progress` · `KPI`.
