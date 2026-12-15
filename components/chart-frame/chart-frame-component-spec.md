# Composant Chart-frame

> Ce fichier est la **source de vérité** du composant et des **règles communes à tous les graphes** (Area graph, puis Bar, Line, Donut). Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-13.

Cadre d'un graphe : surface, en-tête (titre, aide, bascule vers la vue tableau), zone de tracé et légende. Il ne dessine aucune donnée : la zone de tracé est une instance échangeable (`Chart`), par défaut un `Area-graph`. 2 variantes (Device).

## Propriétés du composant Figma

- **Device** (variant) : `Desktop` (720 px) / `Mobile` (343 px). La zone de tracé occupe toute la largeur disponible : l'`Area-graph` se met à l'échelle (curseur, marqueurs de 8 px et bulle restent à taille fixe, ancrés à leur abscisse).
- **Title** (Text, défaut `"Commandes par canal"`) · **Description** (Text, défaut `"Nombre de commandes par mois"`).
- **Show-description**, **Show-info**, **Show-table-toggle**, **Show-legend** (Boolean, tous `true`).
- **Chart** (Instance swap) : le graphe affiché, défaut `Area-graph`.
- **Legend** : instance de `Chart-legend` (exposée).

## Anatomie

1. **En-tête** : titre (`Heading/SM`, comme le titre d'une `Card`, `Text/primary`) **tronqué sur 1 ligne** (ellipse de fin, titre complet en `title`) avec l'`Info-tip` facultatif **juste après le titre** (jamais repoussé au bout de la ligne), description (`Body/SM`, `Text/secondary`) ; à droite, `Button` `Type=Neutral` « Vue tableau » (icône `Table`, `Show-label=false` en Mobile). Dans Figma, la largeur maximale du titre est fixée par variante (en-tête − bouton − `Info-tip` − espacements) ; en code, `min-width: 0` + `text-overflow: ellipsis`.
2. **Zone de tracé** : le graphe, avec ses axes et sa grille.
3. **Légende** : `Chart-legend`, sous le graphe ; absente pour une série unique.

Surface : `Background/elevated`, contour **`Border/subtle`** 1 px (plus discret que `Border/default` d'une `Card` : le graphe porte déjà ses propres filets), rayon `Radius/card`, padding `Spacing/component-md` (16), gap `Spacing/component-md` — **la surface d'une `Card` `Style=Outlined`, à la bordure près**. `Chart-frame` n'est pas une `Card` : une `Card` a un corps de texte et un pied d'actions fixes, alors qu'ici la zone centrale est un graphe échangeable (même raisonnement que `Table` et `Pagination` : assemblage manuel de briques).

## Vue tableau (obligatoire)

Chaque graphe a un **équivalent tableau** : le bouton bascule le cadre de la vue graphe à un `Table` (une colonne par série, une ligne par abscisse). C'est le chemin accessible complet (WCAG 1.1.1, 1.4.1) et le seul moyen de lire une valeur sans souris. La vue tableau se documente en code (`data-view="chart|table"`) : ce n'est pas une variante Figma.

## États (portés par le graphe)

- **Default** · **Hover/Focus** (curseur + `Chart-tooltip`) · **Loading** (`Skeleton`, mêmes dimensions : aucun saut de mise en page) · **Empty** (`Empty-state` `Size=Compact`).
- **Rafraîchissement** : garder le rendu précédent à `Opacity/60`, jamais un squelette qui clignote.

## Règles communes à tous les graphes

1. **Forme** : choisir selon le travail de la donnée (tendance → ligne ou aire ; parties d'un tout dans le temps → barres/aires empilées ; un seul chiffre → `KPI`). Un graphe à une seule barre ou 2 parts n'est pas un graphe : c'est un `KPI`.
2. **Couleur** : séries `Data-viz/series/1..6` **dans l'ordre**, jamais cyclées ; la couleur suit l'entité, pas son rang (masquer une série ne repeint pas les autres) ; 7ᵉ série → « Autres » ou petits multiples. Séquentiel (`Data-viz/sequential/*`) pour une magnitude, jamais pour des catégories nominales.
3. **Jamais la couleur seule** : légende dès 2 séries, nom dans le tooltip, vue tableau. Les écarts CVD des séries 1-3 sont ≥ 16 (validés Light et Dark) ; au-delà de 3, ajouter un second encodage (étiquette directe, texture).
4. **Texte** : `Text/*` ou `Data-viz/axis-label`, jamais la couleur d'une série.
5. **Marques fines** : ligne 2 px ; remplissage d'aire à `Opacity/10` (superposé) ou `Opacity/60` (empilé) ; **pas de bordure** autour des marques ; **2 px de fond de surface** entre segments empilés ; marqueur ≥ 8 px avec anneau de surface 2 px.
6. **Grille** : filets pleins de 1 px `Data-viz/gridline`, jamais en pointillés (le pointillé est réservé à `Data-viz/current-period`, la période en cours ou une projection).
7. **Étiquettes directes** : avec parcimonie (dernier point, extrême), jamais un nombre sur chaque point.
8. **Un seul axe Y**, jamais de double axe.
9. **Survol** : curseur vertical qui se cale sur l'abscisse, une seule bulle pour toutes les séries (`Chart-tooltip`), zone de survol ≥ 24 px.
10. **Hauteur** : la hauteur fixe d'un cadre **inclut** la bande de l'axe X ; le cadre grandit avec son contenu plutôt que de défiler.

## Accessibilité

- Le graphe est une `figure` nommée (titre) ; la zone de tracé porte `role="img"` avec un `aria-label` de synthèse (« Aire empilée, 3 séries, janvier à mai : tendance haussière ») ; le détail est dans la vue tableau.
- Le bouton « Vue tableau » est un vrai `button` avec `aria-pressed`.
- Navigation au clavier : le graphe est focusable ; ← → déplacent le curseur d'une abscisse, Échap ferme la bulle.
- `prefers-reduced-motion` : pas d'animation de tracé.
- Mode sombre : mêmes rampes, valeurs **choisies** pour la surface sombre (déjà portées par les tokens `Data-viz/*`), pas un simple retournement.

## Responsive

`Device=Mobile` : 343 px, titre sur 2 lignes possible, bouton « Vue tableau » réduit à l'icône (`Icon-only`), légende sous le graphe. Pas d'étiquettes X une sur deux avant 4 libellés lisibles.

## Tokens

`Background/elevated` · `Border/subtle` · `Radius/card` · `Spacing/component-md` · `Text/primary` · `Text/secondary` · `Data-viz/*` · `Opacity/10`, `Opacity/60` · text styles `Heading/SM` (titre), `Body/SM`.

## Composants liés

`Chart-axis` · `Chart-legend` · `Chart-tooltip` · `Area-graph` · `Info-tip` · `Button` (Neutral) · `Table` · `Skeleton` · `Empty-state` · `KPI` (valeur unique).
