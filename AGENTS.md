# asma.ds — point d'entrée pour les agents

> Brouillon du 01/12/2026 à valider par Aurélien. Ce fichier n'ajoute aucune règle : il indique où elles sont.

## Sources de vérité
Les fichiers `guidelines/*.yaml` et `components/<nom>/<nom>-component-spec.md` de ce dépôt font foi. Figma et GitHub sont synchronisés à partir d'eux, jamais l'inverse (voir `README.md`).

## Ordre de lecture
1. `guidelines/agent.yaml` : comment un agent lit et applique ce dépôt (ordre de lecture, règles tokens et Figma).
2. Les fichiers qu'il désigne : `core.yaml`, `foundations.yaml`, `decisions.yaml` (`pattern_selection` d'abord), `accessibility.yaml`, puis les specs de patterns, de composants et les tokens utiles.
3. Selon la tâche : `DESIGN.md` (tokens et règles composants), `STYLE.md` (identité graphique, slides, pictogrammes), `guidelines/micro-interactions.md`.

## Avant de modifier
- Chercher dans le dépôt avant de créer un concept ; préférer modifier l'existant.
- Ne pas restructurer les collections de tokens.
- `dist/tokens.css` est généré par `scripts/build_css.py` depuis `tokens/` ; ne pas l'éditer à la main.
- Tenir `CHANGELOG.md` à jour. Ne pas commit ni push : Aurélien pousse à la main.
- En cas d'écart entre deux sources, ne pas trancher seul : signaler et proposer des options.

## Consommateurs
`../asma-os-app`, `../concatenation-site` et `../clm` utilisent asma.ds. Un changement de token ou de spec peut les impacter.

## Espace de travail et contexte partagé
- Ce fichier est la source des règles pour tous les agents (Claude Code, Codex…). `CLAUDE.md` ne fait que l'importer : une règle se modifie ici.
- Dépôts voisins dans `C:\Users\aurel\Projets\` : `asma-ds`, `asma-os`, `asma-os-app`, `concatenation-site`, `clm`, `l214`.
- Contexte transversal (profil, décisions, état des projets) : référentiel AI-CONTEXT sur Proton Drive (`…\My files\AI-CONTEXT-V3`, commencer par `00-INDEX/INDEX.md`). Il ne remplace pas la documentation de ce dépôt.
- Fin de session : le contexte AI-CONTEXT n'est mis à jour que sur demande explicite (Claude : `/update-context` ; ChatGPT/Codex : `05-AGENTS/CHATGPT-UPDATE-PROTOCOL.md`).
