# Bugs de l'application

* Correction d'un bug de syntaxe qui empêché l'ajout de tâches :

Trouvé :<br/>
`Controller.prototype.adddItem`<br/>
Remplacé:<br/>
`Controller.prototype.addItem`<br/>

[Fichier controller.js modifié](https://github.com/ClemCornet/todolist_OCR_p8/commit/404ad93937aa41fb31ea360dca9da4bc089f9752#diff-ceb739c986db75454cd0d5c8f22f2928)

* Correction d'un bug qui peut engendrer la création d'une ID déjà existante liée à une tâche (`store.js`) :<br/>

[ Création d'un test avec une boucle while pour vérifier que l'ID créée est bien unique.](https://github.com/ClemCornet/todolist_OCR_p8/commit/1b59b945fa0fb2817f538b82b1f81014dcdac2bb#diff-33ff4b4d14285f8f3d55906c0416c235)

Une autre solution consiste en supprimer l'algorithme de création d'ID et le remplacer par un `new Date().getTime()` :<br/>

`else {

// Assign an ID
    updateData.id = new Date().getTime();
    todos.push(updateData);
    localStorage[this._dbName] = JSON.stringify(data);
    callback.call(this, [updateData]);
}`





# Optimisations