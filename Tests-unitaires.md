# Tests unitaires

![](http://clementcornet.fr/projet8/img/jasmine/screen_jasmine.png)

1. Durant les **tests manuels**, 2 bugs ont été trouvés :
* Erreur de syntaxe dans la déclaration de la fonction `addItem`
* Un possible conflit d'ID identiques à la création d'une nouvelle tâche

2. Des **tests automatiques** avec le framework Jasmine étaient déjà écrits. D'autres étaient à compléter pour vérifier les cas suivants : 

* [Vérification de l'affichage des tâches au démarrage de l'application](https://github.com/ClemCornet/todolist_OCR_p8/commit/8c6da05a0df09c587ba2e032a99cf79fbadfcb1a#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Vérification de l'affichage des tâches actives avec la route ('#/active')](https://github.com/ClemCornet/todolist_OCR_p8/commit/ea71584276f574352367a74cf3b928b243c54ec1#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Vérification de l'affichage des tâches complétées avec la route ('#/completed')](https://github.com/ClemCornet/todolist_OCR_p8/commit/24aaa24339ceb83402be10a28f2691c106f2d053#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Vérification de la surbrillance du filtre "All" à l'affichage par défaut](https://github.com/ClemCornet/todolist_OCR_p8/commit/6efb438417ac3043426ce73ea71f69f9cf9aa680#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Vérification de la surbrillance du filtre "Active" avec la route ('#/active') ](https://github.com/ClemCornet/todolist_OCR_p8/commit/d0da0bad49c9a38e26133fe0f34236f97f500809#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Devrait basculer toutes les tâches avec le statut "completed" dans la base](https://github.com/ClemCornet/todolist_OCR_p8/commit/83249a3d0092258a3e29d94ced569d42bd08b07c#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Devrait mettre à jour la vue avec les tâches complétées ](https://github.com/ClemCornet/todolist_OCR_p8/commit/148863378b0423a941864b9084136bc6662aa85b#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Vérification de l'ajout d'une tâche au model](https://github.com/ClemCornet/todolist_OCR_p8/commit/58a7fcb077d34baa389b688286f214f5c1377344#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)
* [Devrait supprimer une tâche du model à l'action de l'utilisateur](https://github.com/ClemCornet/todolist_OCR_p8/commit/682bc5d0713f9d4c1dffccf3725839e8a138a9dd#diff-20ee35d451fc34c5e69aa7ed64c2b2d7)