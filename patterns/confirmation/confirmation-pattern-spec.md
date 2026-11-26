# Pattern Confirmation

> **Statut** : spec seule (2026-11-19), pas encore de page Figma. Formalise la confirmation déjà exigée par `BulkActions` et `Dialog-toolbar`. Aucun composant nouveau. Les choix marqués « proposé » sont à valider.

## Purpose

Faire confirmer une fois une action destructive ou irréversible, en énonçant la conséquence exacte, puis donner un retour.

## Use when

- Suppression définitive, perte de données, action qui touche d'autres personnes.
- Une action groupée (une seule confirmation pour tout le lot).
- **Abandon de saisie** : fermer un `Dialog` ou un `Drawer` à champs après saisie (voir « Abandon de saisie » ci-dessous).

## Do not use when

- Une action réversible : l'exécuter et proposer Annuler dans un `Toast` plutôt que demander avant.
- Une information non destructive → `Banner` ou `Toast`.

## Components

- `Dialog` (`Dialog-header`, `Dialog-body`, `Dialog-footer`) — la confirmation.
- `Button` — `Destructive` (type de Button ; voir `components/button/`) pour l'action qui confirme, `Ghost`/`Outlined` pour Annuler.
- `Toast` — le résultat, avec Annuler/Restaurer quand c'est possible.

## Structure

En-tête : la question nommant l'objet et le nombre (« Supprimer 5 entreprises ? »). Corps : les conséquences en une ou deux phrases. Pied : Annuler (à gauche de l'action qui confirme) et l'action destructive libellée par le verbe, jamais « OK ».

## Interaction flow

1. L'utilisateur déclenche l'action ; le `Dialog` s'ouvre ; le focus va sur Annuler (l'action sûre).
2. Confirmer exécute l'action une fois ; Échap ou Annuler ferme sans effet.
3. Un seul `Toast` rend compte du résultat pour tout le lot, avec Annuler/Restaurer si l'action est réversible côté serveur.

## Abandon de saisie (ADR-061 d'ASMA OS, 2026-11-26)

Variante de la confirmation pour fermer un conteneur de formulaire sans perdre la saisie par mégarde (clic hors du dialogue, Échap, mauvais clic sur ✕).

1. **Tout `Dialog` et `Drawer` à champs est gardé.** Dès que l'utilisateur a saisi ou choisi quelque chose, fermer demande confirmation. Sans saisie, la fermeture est immédiate (pas de dialogue pour rien).
2. **Ce qui compte comme saisie** : taper dans un champ (texte, zone de texte, select, texte riche, fichier), cocher une case ou un radio, cliquer un choix (chips, options d'une liste). **Les valeurs préremplies ne comptent pas.**
3. **Ce qui est gardé** : ✕ du `Dialog-header`, Échap, clic sur le voile, et le bouton Annuler du pied. Un envoi réussi (Créer…, Enregistrer…) ferme sans confirmation.
4. **La confirmation** : petit `Dialog` centré, titre « Abandonner la saisie ? », corps « Ce que vous avez saisi ne sera pas enregistré. », boutons *Continuer la saisie* (`Button` Ghost, **focus initial** : c'est l'action sûre) et *Abandonner* (`Button` Danger). Échap ou ✕ sur cette confirmation revient au formulaire, saisie conservée.
5. **Portée** : la saisie faite dans un dialogue ouvert par-dessus un autre (ex. « Ajouter une ressource » depuis le volet d'une tâche) ne garde que ce dialogue, pas celui du dessous.
6. **Jamais gardés** : les dialogues de confirmation eux-mêmes (suppression, fin de relation…), qui n'ont aucun champ ; la feuille d'actions mobile (« ⋯ ») et la recherche globale, qui ne sont pas des formulaires.

Intention : éviter qu'un mauvais clic fasse perdre une saisie longue (une note entière, par exemple). Libellés d'ASMA OS ; ce sont des valeurs de microcopie, à adapter dans un autre produit.

## States

Ouvert, en cours de confirmation (action en cours, boutons désactivés), succès, erreur (`Toast` d'erreur, rien n'est modifié).

## Validation/errors

Pour les suppressions à très fort impact, exiger la saisie du nom de l'objet (proposé, seulement là où le produit en a besoin).

## Accessibility

`role="alertdialog"` avec le titre et les conséquences comme nom et description (aussi pour « Abandonner la saisie ? ») ; focus piégé puis rendu au déclencheur à la fermeture ; le bouton d'action nomme le verbe et l'objet.

## Responsive behavior

`Dialog` sur desktop ; en mobile, le même contenu dans un conteneur ancré en bas (proposé).

## Tokens

Aucun propre.

## Related components/patterns

`Dialog`, `Button`, `Toast` ; patterns `BulkActions`, `Form`, `DataTable`.
