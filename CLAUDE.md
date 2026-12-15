# CLAUDE.md

Ce fichier donne des indications à Claude Code (claude.ai/code) pour travailler sur le code de ce dépôt.

## De quoi il s’agit

Une page unique et statique, support pédagogique d’un live Uncode School sur le flux de travail GitHub. Elle présente « Le Four du Canal », un concours de pâtisserie fictif : une image, un titre, un sous-titre et un bouton « Je participe maintenant ». La page sert à montrer des modifications qui passent par des branches et des pull requests. Le concours est fictif : la page ne doit jamais collecter de données ni créer de vraie inscription.

Il n’y a ni étape de build, ni gestionnaire de paquets, ni linter, ni tests. Les fichiers sont du HTML, du CSS et du JavaScript natif.

## Lancer la page en local

```sh
python3 -m http.server 8000
# puis ouvrir http://localhost:8000/
```

## Structure

- `index.html` contient tout le texte de la page, en français (`lang="fr"`). Garder les textes en français, avec des apostrophes typographiques (’).
- `style.css` définit les couleurs dans `:root` sous forme de variables CSS : `--paper`, `--ink`, `--muted`, `--accent` (orange, utilisé pour « À vous de jouer » et pour le bouton) et `--accent-hover` (survol du bouton). L’affichage mobile tient dans un seul bloc `@media (max-width: 760px)`. Un bloc `prefers-reduced-motion` désactive la transition du bouton.
- `index.html` charge la feuille de style avec `style.css?v=3`. Ce `?v=3` oblige les navigateurs à recharger le CSS : augmenter le numéro quand une modification du CSS doit s’afficher tout de suite, par exemple pendant le live.
- `script.js` se contente d’afficher un message de démonstration dans `#confirmation` (`role="status"`, `aria-live="polite"`) au clic sur `#participate`. Il est chargé avec `defer`.
- `assets/patisseries.jpg` est une photo de Toby Do publiée sur Unsplash. Le pied de page et le README la créditent, et ces deux crédits doivent rester.

## Conventions

- Les messages de commit et les titres de pull request sont en français, à l’infinitif. Exemple : « Passer le CTA en deux verts et préciser son libellé ».
- Les modifications passent par des branches (`feature/...`, `revert/...`) et sont fusionnées dans `main` par pull request.
- Jusqu’ici, la plupart des modifications ont porté sur la couleur et le libellé du bouton. Si le libellé change dans `index.html`, mettre aussi à jour la description du README, qui indique encore « Je participe ».
