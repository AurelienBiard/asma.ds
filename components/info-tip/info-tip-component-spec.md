# Composant Info-tip

> Ce fichier est la **source de vérité** du composant. Toute modification se fait ici en premier, puis est répercutée dans Figma. Ajouté le 2026-12-03.

Déclencheur d'un `Tooltip`. Le `Tooltip` décrit la **bulle** ; l'`Info-tip` décrit l'**élément sur lequel on la déclenche** : une petite icône d'information, ou un libellé souligné en pointillé. Il rend l'information complémentaire accessible au survol, au focus clavier et au toucher. 8 variantes (2 Style × 4 State).

## Propriétés du composant Figma

- **Style** (variant) : `Icon` / `Text`.
- **State** (variant) : `Default` / `Hover` / `Focus` / `Open`.
- **Label** (Text, défaut `"Délai de paiement"`, variantes `Style=Text`) : le libellé qui sert de déclencheur.

`Trigger` (`Hover` par défaut, `Click`) est un **comportement**, pas une variante Figma : l'apparence est identique. Il se documente en code (`data-trigger="hover|click"`).

## Anatomie

- **Style=Icon** : pictogramme `Info` (instance `Icon`, `Size=Small`, 16 px) centré dans une **zone de 24 × 24** (taille minimale de cible, WCAG 2.2), rayon `Radius/pill`. À placer à droite d'un libellé ou d'une valeur.
- **Style=Text** : le libellé lui-même (`Body/MD`), **souligné en pointillé**, padding 2, rayon 2. À utiliser quand un terme technique est expliqué dans le texte courant.

## Correspondance State → tokens

| State | Icon : pictogramme | Icon : fond | Text : couleur | Contour |
|---|---|---|---|---|
| Default | `Icon/secondary` | aucun | `Text/primary` | aucun |
| Hover | `Icon/primary` | `Background/subtle` | `Text/brand` | aucun |
| Focus | `Icon/primary` | aucun | `Text/primary` | `Border/focus` 2 px, **à l'extérieur** |
| Open | `Icon/brand` | `Background/subtle` | `Text/brand` | aucun |

`Open` = le `Tooltip` associé est affiché. Aucun nouveau token.

## Comportement

- **`Trigger=Hover`** (défaut) : le `Tooltip` s'ouvre au survol (court délai) et au focus clavier ; il se ferme à la sortie du pointeur, au blur et avec Échap. Le `Tooltip` reste ouvert tant que le pointeur est dessus (WCAG 1.4.13).
- **`Trigger=Click`** (toggletip) : le `Tooltip` s'ouvre au clic ou à Entrée / Espace et reste ouvert jusqu'à Échap, un clic extérieur ou un nouveau clic. À utiliser pour un contenu long, avec un lien, ou quand le toucher est la cible principale.
- **Tactile** : un déclencheur `Hover` se comporte comme `Click` (pas de survol).
- Un seul `Tooltip` ouvert à la fois : en ouvrir un ferme l'autre.
- Position du `Tooltip` : celle que le contexte permet (`top-*` par défaut), retournée si elle sort de l'écran ; voir `components/tooltip/`.

## Quand l'utiliser

Pour une explication **courte et non essentielle** d'un libellé, d'une valeur ou d'un terme technique. Ne jamais y placer une information indispensable à la tâche (la mettre dans le texte, le `Message` d'un champ ou un `Banner`), ni une action ou un formulaire. `Info-tip` ne remplace pas le `Tooltip` d'un bouton sans libellé (qui se déclenche sur le bouton lui-même).

## Accessibilité

- Le déclencheur est un **vrai `button`** (ou un élément focusable), jamais une icône décorative survolable.
- `Style=Icon` : **nom accessible obligatoire** (`aria-label`, ex. « Aide : échéance de paiement »). `Style=Text` : le libellé est le nom accessible.
- `Hover` : `aria-describedby` relie le déclencheur au `Tooltip` (`role="tooltip"`). `Click` : `aria-expanded` sur le déclencheur.
- Le focus reste sur le déclencheur à l'ouverture ; Échap ferme sans déplacer le focus.
- Contraste de l'icône `Icon/secondary` sur le fond : vérifié comme élément non textuel (3:1) ; le contour de focus `Border/focus` reste visible sur tous les fonds.

## Code (référence)

```html
<span class="field-label">Échéance de paiement
  <button class="info-tip" type="button" aria-label="Aide : échéance de paiement"
          aria-describedby="tip-1" data-trigger="hover">…Info…</button>
</span>
<div role="tooltip" id="tip-1" class="tooltip" hidden>Délai accordé au client pour régler la facture.</div>
```

```css
.info-tip { width: 24px; height: 24px; border-radius: var(--radius-pill); color: var(--color-icon-secondary); }
.info-tip:hover { color: var(--color-icon-primary); background: var(--color-background-subtle); }
.info-tip:focus-visible { outline: var(--border-scale-medium) solid var(--color-border-focus); outline-offset: 0; }
.info-tip[aria-expanded="true"], .info-tip.is-open { color: var(--color-icon-brand); background: var(--color-background-subtle); }
.info-tip--text { text-decoration: underline dotted; text-underline-offset: 3px; color: var(--color-text-primary); }
```

## Guidelines Figma

Page dédiée `↳ Info-tip` : ComponentSet (8 variantes), exemple libellé + `Info-tip` ouvert + `Tooltip`, section « Guidelines » (variants, comportement, usage, accessibilité, spec technique).

## À valider

- Le délai d'ouverture au survol (proposé : court, ~300 ms) n'est pas encore une valeur de la fondation Motion.
- Retournement automatique de la position du `Tooltip` : décrit ici comme règle, à confirmer côté `Tooltip`.
