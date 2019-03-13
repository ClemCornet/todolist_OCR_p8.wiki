# Bugs de l'application

* Correction d'un bug de syntaxe qui empêché l'ajout de tâches :

Trouvé :<br/>
`Controller.prototype.adddItem`<br/>
Remplacé:<br/>
`Controller.prototype.addItem`<br/>

[Fichier controller.js modifié](https://github.com/ClemCornet/todolist_OCR_p8/commit/404ad93937aa41fb31ea360dca9da4bc089f9752#diff-ceb739c986db75454cd0d5c8f22f2928)

* Correction d'un bug qui peut engendrer la création d'une ID déjà existante liée à une tâche (`store.js`) :<br/>

[ Création d'un test avec une boucle while pour vérifier que l'ID créée est bien unique.](https://github.com/ClemCornet/todolist_OCR_p8/commit/1b59b945fa0fb2817f538b82b1f81014dcdac2bb#diff-33ff4b4d14285f8f3d55906c0416c235)

Une autre solution consiste à supprimer complètement l'algorithme de création d'ID et le remplacer par un `new Date().getTime()` dans le else de la condition.<br/>


# Optimisations

* Simplification du code pour supprimer les espaces blancs d'un titre d'une tâche éditée (`controller.js`) :

[Suppression des deux boucles while et ajout d'un trim() au titre de la tâche](https://github.com/ClemCornet/todolist_OCR_p8/commit/10c461f8d61fc314709454e8801e73c2b8f05cc0#diff-ceb739c986db75454cd0d5c8f22f2928)

* Suppression du console.log() quand une tâche est supprimée (`controller.js`) :<br/>

[On supprime la variable items, l'appel de la fonction model.read() et la boucle forEach](https://github.com/ClemCornet/todolist_OCR_p8/commit/3e53aa6602a462dfd4c00d16293712d7da0439b3#diff-ceb739c986db75454cd0d5c8f22f2928)

* Suppression de la double boucle for dans la méthode qui permet de supprimer une tâche basé sur l'ID (`store.js`) :  <br/>

[On compare l'ID passé en paramètre directement dans la boucle qui parcours le tableau des tâches.](https://github.com/ClemCornet/todolist_OCR_p8/commit/39b6e7c937461088014b83a5a4611e9d67172c1b#diff-33ff4b4d14285f8f3d55906c0416c235)