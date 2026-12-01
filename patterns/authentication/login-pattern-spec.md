# Pattern Login

> **Statut** : construit dans Figma avant que cette spec n'existe — rédigée le 2026-09-25 à partir d'une relecture de l'état Figma réel.

Page de référence `💻 PATTERNS / ↳ Authentication`. Démontre la bonne façon de composer un formulaire labellisé à partir de vraies instances de composants plutôt que d'un layout reconstruit à la main.

## Composition

- Titre du formulaire (ex. « Connexion ») — Text Style `Heading/SM`, comme le titre d'une `Card` ou d'un `Dialog`. `Display/*` est réservé aux grands titres de page (`foundations.yaml` › `typography.usage`). Ajouté le 2026-12-01.
- Instance `field` — Email — slot rempli par une instance `TextInput`.
- Instance `field` — Password — slot rempli par une instance `PasswordInput`.
- `Button` (Type=Primary) — action de soumission.
- `Link` — actions secondaires **facultatives** ("mot de passe oublié", "créer un compte"), selon le produit. Exemple : ASMA OS les exclut, les comptes et les mots de passe y étant gérés en ligne de commande (ADR-069 d'ASMA OS). Sans ces liens, le formulaire reste conforme au pattern. Précisé le 2026-12-01.

## Pourquoi cette référence compte

Une première version avait reconstruit à la main la structure label+gap+input au lieu d'utiliser `field` — corrigé une fois l'erreur repérée. La version actuelle dans Figma est la version corrigée. **Toujours composer les formulaires à partir de vraies instances `field`**, jamais reconstruire label/gap/input manuellement.
