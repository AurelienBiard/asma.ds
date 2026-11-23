# Pattern Lane

> **Statut** : construit dans Figma le 2026-11-19 (page `↳ Lane`, section `💻 PATTERNS` : état final desktop, instant du parcours avec la comète, état final mobile ; l'animation elle-même n'existe que dans le code du portfolio). Documente le parcours « Ma méthode » du portfolio (`concatenation-site`, `dist/index.html`, section Méthode ; CSS `layout.css` § « Ma méthode », JS `main.js` § « Ma méthode »), repris du composant « Parcours » du dossier CLM. Le code du portfolio est la référence de comportement ; les points marqués « proposé » sont à valider avant de les traiter comme règle.

## Purpose

Montrer un **processus en étapes réparties sur deux rails** (par exemple *Besoin* en haut, *Solution* en bas), relié par un tracé qui **se dessine à l'entrée dans la vue** : un point lumineux (la comète) parcourt la route et chaque étape apparaît quand il l'atteint. Le pattern exprime à la fois l'ordre des étapes et le passage d'un domaine à l'autre.

## Use when

- Un processus court (3 à 7 étapes, proposé) dont les étapes relèvent de deux registres que l'on veut distinguer (besoin / solution, problème / réponse, amont / aval).
- Une section de présentation (site vitrine, portfolio, dossier) où le **mouvement d'entrée** aide à lire l'enchaînement.
- Les descriptions détaillées existent ailleurs, dans un tableau sous la lane.

## Do not use when

- Progression d'un utilisateur dans un parcours à compléter, interactif → `Step-indicator`.
- Historique daté → `Timeline`.
- Un seul registre, sans changement de rail → `Step-indicator` ou une liste ordonnée.
- Contenu qui doit rester lisible sans script : la lane est une **illustration du processus**, pas le seul porteur du contenu (voir Accessibility).
- Édition de graphe (nœuds reliés par l'utilisateur) → pattern `Node-graph`.

## Components

- **Cadre** : surface `Canvas-dotted` (`components/canvas-dotted/`, classe `.canvas-dotted`) avec bordure et rayon propres au pattern.
- **Légende** : titre (`Text Style Misc/Caption`) + liste de pastilles de couleur.
- **Pastille d'étape** (`journey-step`) : élément local au pattern (28 px, pilule). Dans Figma, les pastilles sont des instances de `Tag` (`Type=Brand` / `Neutral` / `Success`, `Size=Medium`, 28 px comme dans le code) ; seule différence : le portfolio les affiche en graisse medium, `Tag` est en regular. **À valider** : aligner le portfolio sur `Tag`.
- **Tableau des étapes** sous la lane : composant `Table` ASMA (voir Accessibility).
- Rails, tracé, comète : éléments décoratifs dessinés en SVG et en CSS (pas de composant).

## Structure

```
lane (Canvas-dotted, bordure, rayon)
├─ légende            titre + une pastille par type d'étape
└─ lane__body         position: relative ; variable --n = nombre d'étapes
   ├─ svg             rails (2 lignes), route pointillée, route allumée
   ├─ noms de rails   « Besoin » (haut gauche), « Solution » (bas droite) — desktop seulement
   ├─ ol.lane__steps  une li par étape ; --i = index, data-rail="user|sys"
   └─ comète          point lumineux qui suit la route allumée
```

### Rails et placement

- **Desktop (≥ 1024 px)** : rails **horizontaux**. `lane__body` fait 150 px de haut ; rail haut (`user`) à y = 56 px, rail bas (`sys`) à y = 118 px ; marge horizontale `--pad` = 110 px de chaque côté. Chaque étape est centrée sur son rail, à `left = pad + (largeur − 2·pad) × i / (n − 1)`. Les noms de rails sont affichés (haut gauche et bas droite, `Misc/Caption` en `Text/tertiary`).
- **Mobile / tablette (< 1024 px)** : rails **verticaux** (x = 12 px pour `user`, 36 px pour `sys`), étapes empilées en colonne (gap `Spacing/component-md`) avec un retrait de 56 px à gauche ; le corps est centré dans le cadre (`fit-content`). Les noms de rails sont masqués (ils restent portés par la légende).
- Le rail d'une étape est donné par `data-rail`. Une étape peut changer de couleur sans changer de rail (dans l'exemple, *Faire évoluer* est sur le rail `user` mais en style « durée »).

### Tracé

- Les deux **rails** sont des lignes de 1 px, `Icon/disabled`, sur toute la longueur.
- La **route** relie le centre de chaque pastille. Quand deux étapes consécutives changent de rail, la route fait un décrochement diagonal de 24 px de long (de `milieu − 12` à `milieu + 12`) entre les deux rails.
- La route existe en deux couches superposées : **pointillée** au repos (`Border/strong`, 1,5 px, tirets 2 / 4, extrémités arrondies) et **allumée** par-dessus (`Action/primary`, 2 px, extrémités et jointures arrondies), qui se révèle progressivement.

### Style des pastilles

Pilule de 28 px de haut (`Radius/pill`), padding horizontal `Spacing/component-sm`, gap `Spacing/component-xs`, `Body/SM` en graisse medium, sans retour à la ligne.

| Type | Fond | Texte |
|---|---|---|
| Début de processus (`user`, « Besoin ») | `Action/primary` | `Text/on-brand` |
| Solution (`system`) | `Background/strong` | `Text/primary` |
| Résultat / durée (`done`) | `Feedback/Success/background` | `Feedback/Success/text` |

### Style de la comète

Disque de 9 px en `Action/primary`, avec un halo en deux couches : anneau de 3 px à 25 % d'opacité et lueur de 12 px (étalement 2 px) à 55 %. Invisible hors animation, non interactive, au-dessus du tracé et sous les pastilles (z-index 3 pour la comète, 2 pour les pastilles).

### Cadre

`Canvas-dotted` en fond, bordure `Border/subtle` 1 px, rayon `Radius/card`. Padding `Spacing/component-xl` (desktop) ou `component-xl` vertical / `component-md` horizontal (mobile). Gap `Spacing/component-xl` entre la légende et le corps.

## Interaction flow

**Effet de transition (animation d'entrée)**, déclenché par la visibilité et non par un clic :

1. **Armée** : tant que la lane est hors vue, elle est « armée » : progression à 0, étapes à `opacity: 0`, route allumée entièrement masquée (`stroke-dashoffset` = longueur totale), comète invisible. Seuls les rails et la route pointillée sont visibles.
2. **Déclenchement** : quand 50 % du corps de la lane entre dans la vue (`IntersectionObserver`, seuil 0,5), l'animation se joue.
3. **Parcours** : la progression va de 0 à 1 en **`900 ms + 320 ms × nombre d'étapes`** (cinq étapes : 2 500 ms) avec une courbe **ease-in-out quadratique** (`x < 0,5 ? 2x² : 1 − (−2x+2)² / 2`). À chaque image, la route allumée est révélée sur la longueur `longueur totale × progression` (technique du `stroke-dasharray` / `stroke-dashoffset`) et la comète est posée au point correspondant du tracé.
4. **Apparition des étapes** : une étape devient « atteinte » (`is-reached`) quand la comète passe sur son centre ; elle passe alors de `opacity: 0` à 1 en `Motion/Duration/sm` (240 ms) avec `Motion/Easing/standard`. Les étapes ne bougent pas, elles apparaissent en place.
5. **Fin** : à progression 1, la comète disparaît, la lane n'est plus « armée » ; la route allumée reste complète.
6. **Sortie de vue** : quand la lane quitte la vue (moins de 50 % visible), elle est **réarmée** (retour à l'état 1) ; l'animation se rejoue donc à chaque nouvelle entrée.
7. **Redimensionnement** : le tracé est recalculé (`ResizeObserver` sur le corps, changement de breakpoint, chargement des polices) car il dépend de la position réelle des pastilles.

**Mouvement réduit** (`prefers-reduced-motion: reduce`) : pas d'animation ni de comète, pas de fondu ; la route allumée est affichée complète et toutes les étapes sont visibles d'emblée. Sans `IntersectionObserver`, même comportement.

La lane n'a **aucune interaction** : pastilles non focusables, pas de survol.

## States

Armée (avant entrée dans la vue), en cours (comète visible, étapes révélées une à une), terminée (route complète), mouvement réduit (directement terminée). Pas d'états d'erreur ni de chargement.

## Validation/errors

- Le nombre d'étapes `--n` doit correspondre au nombre de `li` ; sinon le placement horizontal est faux.
- Chaque `li` porte `data-rail` (`user` ou `sys`) et un index `--i` continu à partir de 0.
- Au moins deux étapes sont nécessaires (le calcul de position divise par `n − 1`).

## Accessibility

- La lane est une **illustration** : `svg`, noms de rails et comète sont `aria-hidden`. Les étapes forment une liste ordonnée (`ol`) avec un `aria-label` (« Étapes de la méthode »).
- Chaque pastille est précédée d'un préfixe lu uniquement par les lecteurs d'écran (`sr-only`, par exemple « Besoin : »), parce que le rail et la couleur ne doivent pas porter seuls l'information.
- Le **contenu** (description de chaque étape) est dans un **tableau** placé sous la lane (`Table` ASMA : bordure `Border/subtle`, en-tête `Background/subtle`, pas de bordure sous la dernière ligne). Il est lisible sans animation ni script ; en mobile il passe en pile verticale et l'en-tête devient masqué visuellement (`sr-only`).
- Aucune information ne dépend de l'animation : en mouvement réduit ou sans JS, tout est visible. Le texte des pastilles garde les contrastes de leurs couleurs de fond (voir Tokens).

## Responsive behavior

Desktop (≥ 1024 px) : rails horizontaux, noms de rails visibles, hauteur fixe de 150 px. Mobile et tablette : rails verticaux, étapes en colonne, noms de rails masqués, légende au-dessus (elle remplace les noms de rails). Le tracé est recalculé au passage du breakpoint.

## Tokens

`Spacing/component-xs`, `-2xs`, `-sm`, `-md`, `-xl` ; `Radius/card`, `Radius/pill` ; `Border/subtle`, `Border/strong`, `Border` épaisseur fine ; `Icon/disabled` (rails) ; `Action/primary` (route allumée, comète, pastille début) ; `Text/on-brand`, `Text/primary`, `Text/tertiary` ; `Background/strong` ; `Feedback/Success/background` et `Feedback/Success/text` ; `Motion/Duration/sm`, `Motion/Easing/standard` ; Text Styles `Body/SM`, `Misc/Caption`. Valeurs littérales assumées : géométrie des rails (56 / 118 / 110 / 150 px desktop, 12 / 36 / 56 px mobile), décrochement de 24 px, tailles de la comète (9 px, halo 3 px / 12 px), durée du parcours (900 ms + 320 ms par étape) et seuil de déclenchement (50 %). Aucun token nouveau.

## Code (référence)

Marquage (extrait) :

```html
<div class="lane canvas-dotted" data-lane>
  <div class="method__legend">…légende…</div>
  <div class="lane__body" style="--n: 5">
    <svg class="lane__svg" aria-hidden="true" focusable="false"></svg>
    <span class="t-caption lane__rail-name lane__rail-name--user" aria-hidden="true">Besoin</span>
    <span class="t-caption lane__rail-name lane__rail-name--sys" aria-hidden="true">Solution</span>
    <ol class="lane__steps" aria-label="Étapes de la méthode">
      <li data-rail="user" style="--i: 0"><span class="journey-step journey-step--user"><span class="sr-only">Besoin : </span>Comprendre</span></li>
      <li data-rail="sys"  style="--i: 2"><span class="journey-step journey-step--system"><span class="sr-only">Solution : </span>Concevoir</span></li>
      …
    </ol>
    <i class="lane__comet" aria-hidden="true"></i>
  </div>
</div>
```

Éléments clés du style (voir `layout.css` du portfolio pour l'intégralité) :

```css
.lane.is-armed .lane__steps > li:not(.is-reached) { opacity: 0; }
.lane__steps > li { transition: opacity var(--motion-duration-scale-sm) var(--motion-easing-scale-standard); }
.lane__route      { stroke: var(--color-border-strong); stroke-width: 1.5; stroke-dasharray: 2 4; }
.lane__route-lit  { stroke: var(--color-action-primary); stroke-width: 2; }
.lane__comet      { width: 9px; height: 9px; border-radius: 50%; background: var(--color-action-primary);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--color-action-primary) 25%, transparent),
              0 0 12px 2px color-mix(in srgb, var(--color-action-primary) 55%, transparent); }
```

Principe du script (voir `main.js` du portfolio) : construire le SVG (2 rails + polyligne de la route à partir du centre de chaque pastille, avec décrochement de 24 px au changement de rail), mesurer sa longueur totale, puis faire varier `progress` de 0 à 1 dans un `requestAnimationFrame` (ease-in-out, durée `900 + 320 × n` ms) ; à chaque image, régler `stroke-dashoffset = total − total × progress`, placer la comète avec `getPointAtLength`, et marquer `is-reached` les `li` dont la position cumulée est atteinte. `IntersectionObserver` (seuil 0,5) joue l'animation à l'entrée et réarme à la sortie.

## Related components/patterns

`Canvas-dotted`, `Table`, `Tag` (pastilles, à valider), `Step-indicator`, `Timeline` ; patterns `Node-graph` (même fond), `States`.
