# Bugs de l'application

* Correction d'un bug de syntaxe qui empêché l'ajout de tâches :

Trouvé :<br/>
`Controller.prototype.adddItem`<br/>
Remplacé:<br/>
`Controller.prototype.addItem`<br/>

[Fichier controller.js modifié](https://github.com/ClemCornet/todolist_OCR_p8/commit/404ad93937aa41fb31ea360dca9da4bc089f9752#diff-ceb739c986db75454cd0d5c8f22f2928)

* Correction d'un bug qui peut engendrer la création d'une ID déjà existante liée à une tâche (`store.js`) :<br/>






# Optimisations