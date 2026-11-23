# Micro-interactions — catalogue

Micro-interactions réutilisables, issues du portfolio (concatenation.fr) et de la page CLM. Elles sont **réutilisables d'un projet à l'autre** : ce document est la source de vérité, le code des projets en dérive.

Principes communs (valables pour toutes les entrées) :

- **Le mouvement porte un changement d'état, pas de la décoration.** L'état final doit rester lisible sans animation (couleur, bordure, position).
- **Tokens uniquement** : durées `Motion/Duration` sm 240 ms / md 440 ms, courbes `Motion/Easing` spring / standard / accelerate (voir `foundations.yaml` → `motion`). Aucune durée ou courbe littérale, sauf mention explicite.
- **`prefers-reduced-motion` toujours respecté** : règle globale `transition-duration` / `animation-duration` ≈ 0 (0,01 ms) sur tous les éléments ; l'état final s'applique donc instantanément. Les effets pilotés en JS testent `matchMedia` eux-mêmes.
- **Équivalent clavier et lecteur d'écran** pour tout ce qui se déclenche au survol.
- **Pas de boucle ambiante** sans bouton pause (WCAG 2.2.2).
- Un seul effet « actif » à la fois dans un même ensemble.

| # | Micro-interaction | Déclencheur | Origine | Statut |
|---|---|---|---|---|
| 1 | Suivi du scroll d'une timeline | Défilement, clic | Portfolio, CLM | Spécifié (composant Timeline) |
| 2 | Lien graphe ↔ cartes (Spider / Radar) | Survol d'une étape ou d'un point | Portfolio (Compétences), CLM (Pillars) | Documenté ici |
| 3 | Couches (Layers) | Survol / focus d'une couche ou de sa légende | CLM | Documenté ici |
| 4 | Empilement au scroll (Panel-stack) | Défilement | CLM, section « Les irritants du fonctionnement actuel » | Documenté ici |
| 5 | Parcours tracé (Lane) | Entrée dans la vue | Portfolio (Méthode), CLM | Pattern `Lane` |

---

## 1. Suivi du scroll d'une timeline

**Spécification complète : `components/timeline/timeline-component-spec.md` (section « Suivi du scroll »).** Résumé :

- **Déclencheur** : défilement de la page ; clic ou Entrée sur un élément.
- **Comportement** : une ligne de repère invisible est placée à **36 % de la hauteur de la fenêtre** (réglable par liste avec `data-spy-line`). L'élément actif est le **dernier dont le centre du marqueur est sur ou au-dessus de la ligne**. Les éléments déjà passés sont marqués ; le **connecteur** entre deux marqueurs se remplit en continu au passage de la ligne (`--fill` de 0 à 1, appliqué en `scaleY`, origine en haut). Un clic sur un élément fait défiler la page jusqu'à ce que son marqueur vienne sur la ligne.
- **Style** : marqueur passé = anneau `Action/primary` ; marqueur actif = plein `Action/primary` ; connecteur rempli `Action/primary` 2 px sur fond `Border/default`. Transition du marqueur `Duration/sm` + `Easing/standard`.
- **Mouvement réduit** : le calcul de l'élément actif et le remplissage restent (c'est de l'information, pas de l'animation) ; le défilement au clic passe en `auto` (sans lissage) ; les transitions du marqueur sont neutralisées.
- **Accessibilité** : `aria-current="step"` sur l'élément actif ; la liste reste une liste ordonnée lisible sans le suivi ; désactivable par liste avec `data-scroll-spy="off"`.
- **À ne pas faire** : plusieurs timelines suivies en même temps avec la même ligne de repère dans le même écran ; suivi sur une timeline d'un seul élément (désactivé automatiquement).
- **Code de référence** : `concatenation-site/src/js/main.js` (§ Timeline), `apajh/assets/js/main.js` (§ Timeline : suivi du scroll) et `components.css` (`.timeline__item.is-passed|is-active`, `::after` + `--fill`).

---

## 2. Lien graphe ↔ cartes (Spider / Radar)

Un graphe radar de compétences ou de piliers est relié à des cartes d'étapes : survoler l'un met l'autre en évidence.

- **Déclencheur** : survol (`pointerenter` / `pointerleave`) d'une carte d'étape **ou** du point correspondant sur le radar. La même identité (`data-step` / `data-pillar`) relie les deux.
- **Comportement** : l'ensemble passe en état « actif » (`data-active` sur le conteneur, ou `has-active` + `is-active` côté CLM). Une seule étape active à la fois ; quitter le survol retire l'état.
- **Style** :
  - carte active : bordure `Action/primary` 2 px (1 px de bordure + 1 px d'ombre interne `inset`, pour ne pas décaler le contenu) ; les autres cartes passent en `Border/subtle` ;
  - point actif : remplissage et contour `Action/primary`, `scale(1.5)` en `Duration/sm` + `Easing/spring` ;
  - **halo** : cercle `Action/primary` qui part à opacité 0,4 / échelle 1 vers opacité 0 / échelle 3,2, **une seule impulsion** par survol, durée `Duration/md × 2`, `Easing/standard` ;
  - libellé de l'axe actif : `Text/brand` et gras ; les autres restent en `Text/secondary`.
  - curseur `pointer` sur les points du radar.
- **Mouvement réduit** : transitions et halo neutralisés (durée ≈ 0) ; l'état actif (couleur, bordure, échelle du point) s'applique instantanément.
- **Accessibilité** : le survol seul ne suffit pas. Les cartes sont déjà lisibles dans l'ordre 01 → n sans le radar ; le radar est une illustration (`role="img"` + alternative textuelle, ou valeurs en tableau). **Point à finaliser** : l'état actif au focus clavier des cartes (côté CLM `focusin` est prévu pour Layers, pas encore pour Pillars ni pour le portfolio) et au toucher.
- **À ne pas faire** : relier plus d'un point à une carte ; déclencher le halo en boucle ; utiliser l'effet pour porter une information absente de la carte.
- **Code de référence** : `concatenation-site/src/js/main.js` (§ Compétences) + `src/css/layout.css` (`.spider__*`, `@keyframes spider-pulse`) ; `apajh/assets/js/main.js` (§ Pillars) + `components.css` (`.radar__*`, `@keyframes radar-pulse`, `.pillars.has-active`).

---

## 3. Couches (Layers)

Illustration isométrique de couches superposées avec une légende numérotée ; survoler une couche ou sa ligne de légende la soulève.

- **Déclencheur** : `pointerenter` / `pointerleave` **et** `focusin` / `focusout` sur une couche (`data-layer`) ou sur son élément de légende (même identifiant).
- **Comportement** : la couche active **monte de 10 px** ; les autres s'estompent à **45 % d'opacité** (`.layers.has-active`) ; le contour pointillé de repérage (leader) et la pastille d'ancrage passent en `Action/primary`, la pastille grossit (`scale(1.5)`). Côté légende, le nom de la couche passe en `Text/brand` et les autres lignes s'estompent de la même façon.
- **Style** : couche active remplie de `Action/primary` à 10 % mélangé à `Background/elevated` (`color-mix`), contour `Action/primary`. Montée en `Duration/md` + `Easing/spring` ; couleurs et opacités en `Duration/sm` + `Easing/standard`. Les ombres portées (`drop-shadow`) décroissent avec la profondeur de la couche (valeurs littérales assumées, couleur `Shadow/subtle`).
- **Mouvement réduit** : transitions neutralisées (durée ≈ 0) ; l'état actif (montée, couleur, opacité) s'applique instantanément, sans trajet.
- **Accessibilité** : la légende est la version textuelle complète (numéro, nom, description) ; elle est focusable ou contient des éléments focusables pour atteindre l'effet au clavier ; l'illustration est `aria-hidden` ou décrite une fois.
- **À ne pas faire** : plus de 5 couches ; animer au chargement ; mettre de l'information uniquement dans l'illustration.
- **Code de référence** : `apajh/assets/js/main.js` (§ Layers) + `components.css` (`.layers__*`).

---

## 4. Empilement au scroll (Panel-stack)

Des panneaux pleine largeur restent collés (sticky) en haut de page à mesure qu'on défile ; chaque nouveau panneau **recouvre** le précédent, qui recule. Utilisé pour la section « Les irritants du fonctionnement actuel » (une famille d'irritants par panneau).

- **Déclencheur** : défilement de la page.
- **Comportement** : chaque panneau est `position: sticky` avec `top` = `Spacing/section/md`. Quand le panneau suivant arrive, on calcule la progression `p` (0 quand il apparaît, 1 quand il recouvre entièrement le précédent : `p = 1 − (top suivant − top courant) / hauteur du panneau`, bornée à 0–1). Le panneau recouvert est alors réduit et estompé **proportionnellement à `p`** : `scale(1 − 0,06 × p)` et `opacity(1 − 0,6 × p)`, avec `transform-origin: 50% 0`. Le dernier panneau ne recule jamais. Mise à jour dans `requestAnimationFrame`, écouteur de scroll `passive`.
- **Style** : aucune transition CSS (l'effet est piloté en continu par le scroll, pas animé dans le temps) ; `will-change: transform, opacity` ; écart entre panneaux `Spacing/section/xs` (mobile) → `Spacing/section/md` (grand écran). Valeurs d'échelle (6 %) et d'opacité (60 %) littérales assumées.
- **Condition d'activation** : uniquement si l'écran est assez grand pour qu'un panneau tienne en entier — `min-width: 1024px` **et** `min-height: 720px`. En dessous : simple liste verticale de panneaux, sans sticky ni recul.
- **Mouvement réduit** : le JS n'applique plus ni échelle ni opacité (`transform` / `opacity` remis à vide) ; le `sticky` CSS reste, donc les panneaux se recouvrent sans reculer.
- **Accessibilité** : le contenu des panneaux recouverts ne doit pas devenir inaccessible : un panneau recouvert reste dans l'ordre de lecture et de tabulation ; l'effet est purement visuel. Vérifier que le focus d'un élément d'un panneau recouvert fait défiler jusqu'à lui (comportement natif du navigateur avec `sticky`). Contraste conservé : l'estompage ne s'applique qu'à un panneau recouvert, donc non lisible de toute façon.
- **À ne pas faire** : plus de ~7 panneaux ; des panneaux plus hauts que la fenêtre (le contenu du bas ne serait jamais visible) ; le combiner avec un autre effet de scroll sur les mêmes éléments.
- **Code de référence** : `apajh/assets/js/main.js` (§ Panel-stack) + `components.css` (`.panel-stack`, `.panel-stack__item`).

---

## 5. Parcours tracé (Lane)

Documenté comme **pattern** : `patterns/lane/lane-pattern-spec.md`. Déclenchement à l'entrée dans la vue (`IntersectionObserver` 0,5), durée `900 ms + 320 ms × étapes`, réarmement à la sortie, mouvement réduit = tracé complet.

---

## Autres effets recensés (non documentés, à décider)

Présents sur le portfolio ou le CLM, pas encore spécifiés ici : **Tension** (indicateur de SegmentedControl / ThemeSwitcher, déjà dans `foundations.yaml` → `motion`), **Stack-slider** (cartes empilées, `data-pos`), **Dial** (mots en orbite avec profondeur simulée, bouton pause), **Header qui se masque au scroll**, **parallaxe du pied de page**, **bouton « copier l'e-mail »**. À reprendre un par un si tu veux les réutiliser.
