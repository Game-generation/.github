## Travailler depuis une organisation

| Dépôt d’origine | Fork de travail |
| --- | --- |
| [ThomasValbret/Le-vaisseau](https://github.com/ThomasValbret/Le-vaisseau) | [Game-generation/Le-vaisseau](https://github.com/Game-generation/Le-vaisseau) |
| [ThomasValbret/nimGen_pyGen](https://github.com/ThomasValbret/nimGen_pyGen) | [Game-generation/nimGen_pyGen](https://github.com/Game-generation/nimGen_pyGen) |
| [ThomasValbret/noyau-universel](https://github.com/ThomasValbret/noyau-universel) | [Game-generation/noyau-universel](https://github.com/Game-generation/noyau-universel) |
| [ThomasValbret/LeGerme](https://github.com/ThomasValbret/LeGerme) | [Game-generation/LeGerme](https://github.com/Game-generation/LeGerme) |

Un fork conserve un instantané. Vérifier la branche de départ dans la demande de fusion d’origine. Pour `main`, utiliser **Sync fork → Update branch** si GitHub propose une avance simple. En cas de divergence, conserver les deux historiques et examiner les écarts.

1. Partir de la branche et du commit visés par la tâche. Créer une branche de travail distincte.
2. Lire les consignes du dépôt concerné, effectuer le changement et relancer les tests associés.
3. Vérifier la destination de la pull request. Cibler le dépôt d’origine et la branche prévue par le projet. Indiquer la commande, le résultat et les limites.

Les branches du fork n’actualisent pas les pull requests déjà ouvertes sur le dépôt d’origine. Pour reprendre une pull request existante, travailler sur sa branche source si l’accès le permet.
