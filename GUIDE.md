## Travailler depuis une organisation

| Dépôt d’origine | Fork de travail |
| --- | --- |
| [ThomasValbret/Le-vaisseau](https://github.com/ThomasValbret/Le-vaisseau) | [Game-generation/Le-vaisseau](https://github.com/Game-generation/Le-vaisseau) |
| [ThomasValbret/nimGen_pyGen](https://github.com/ThomasValbret/nimGen_pyGen) | [Game-generation/nimGen_pyGen](https://github.com/Game-generation/nimGen_pyGen) |
| [ThomasValbret/noyau-universel](https://github.com/ThomasValbret/noyau-universel) | [Game-generation/noyau-universel](https://github.com/Game-generation/noyau-universel) |
| [ThomasValbret/LeGerme](https://github.com/ThomasValbret/LeGerme) | [Game-generation/LeGerme](https://github.com/Game-generation/LeGerme) |
| [ThomasValbret/Talevyr](https://github.com/ThomasValbret/Talevyr) | [Game-generation/Talevyr](https://github.com/Game-generation/Talevyr) |

[Comparer les branches sans modifier le code](https://github.com/ForgeandCraps/.github/blob/main/BRANCHES.md)

Un fork conserve un instantané. Vérifier la branche de départ dans la demande de fusion d’origine. Pour `main`, utiliser **Sync fork → Update branch** si GitHub propose une avance simple. En cas de divergence, conserver les deux historiques et examiner les écarts.

1. Partir de la branche et du commit visés par la tâche. Créer une branche de travail distincte.
2. Lire les consignes du dépôt concerné, effectuer le changement et relancer les tests associés.
3. Vérifier la destination de la pull request. Cibler le dépôt d’origine et la branche prévue par le projet. Indiquer la commande, le résultat et les limites.

Les branches du fork n’actualisent pas les pull requests déjà ouvertes sur le dépôt d’origine. Pour reprendre une pull request existante, travailler sur sa branche source si l’accès le permet.

## Choisir une branche de simulation

Les branches divergent volontairement. Le 27 décembre 2026, les branches des trois projets ci-dessous ont été reprises séparément, sans fusion. Les liens donnent la liste courante.

| Projet | Branches à comparer | Question à poser avant de travailler |
| --- | --- | --- |
| [Le Vaisseau](https://github.com/Game-generation/Le-vaisseau/branches/all) | `quentin/playtest-3d`, `cursor/integration-hybride-complete-ec88`, branches `claude/` | Quel moteur et quel parcours de jeu sont visés ? |
| [Noyau universel](https://github.com/Game-generation/noyau-universel/branches/all) | `analyses-et-critique`, branches `codex/` et `claude/` | S’agit-il d’une analyse, d’un composant ou d’une intégration ? |
| [worldfit](https://github.com/Game-generation/nimGen_pyGen/branches/all) | `product/lost-humanity`, `lh-germes-integration`, `prototype/ville-procedurale-166`, branches `audit/` | Travaille-t-on sur le produit, un prototype ou une expérience à reproduire ? |

Pour [LeGerme](PLAYTEST.md), ouvrir la branche [lh-germes-playtest-01](https://github.com/Game-generation/LeGerme/tree/lh-germes-playtest-01).

Pour comparer les copies avant un essai, remplacer les deux premières valeurs par le dépôt et la branche choisis. Ces commandes ne modifient rien.

```sh
repo=nimGen_pyGen
branche=product/lost-humanity
git ls-remote --exit-code "https://github.com/ThomasValbret/$repo.git" "refs/heads/$branche"
git ls-remote --exit-code "https://github.com/Game-generation/$repo.git" "refs/heads/$branche"
```

Deux empreintes différentes indiquent deux états distincts. Identifier le commit attendu avant de lancer un essai.
