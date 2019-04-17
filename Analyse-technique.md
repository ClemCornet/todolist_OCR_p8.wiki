# Analyse technique
## Arborescence du projet
![arborescence](http://clementcornet.fr/projet8/img/spec_techniques/arbo_projet.png)

L'application est composée de : 
* `index.html` , la vue de l'application
* dossier `js` contenant les fichiers javascript pour le fonctionnement de l'application
* dossier `node_modules` pour les packages node (css et framework de test Jasmine) 
* dossier `test` pour les tests unitaires de l'application

## Le Javascript de l'application

L'architecture de l'application est basée sur le **modèle MVC:** 
![model_mvc](http://clementcornet.fr/projet8/img/controller.js.jpg)


### Helpers.js

Ce fichier permet la simplification de la syntaxe javascript de certaines méthodes. A l'aide de fonctions, il redéfini les appels et évite de charger une bibliothèque lourde comme JQuery :

* `qs` Simplifie la méthode `querySelector`
* `qsa` Simplifie la méthode `querySelectorAll`
* `$on` Ajoute un `eventlistener ` à une cible
* `$delegate` Attache un gestionnaire d'événements à un élément cible
* `$parent` Récupère le parent d'un élément html
* `NodeList.prototype.forEach = Array.prototype.forEach;` Simplification de la boucle `forEach` sur des éléments HTML (remplacement de la nodeList par un array)

### App.js

Fichier d'initialisation de l'application. Création de la base de données, du template, de la vue et du controller.

`function Todo(name)` Fonction qui initialise l'ensemble de l'application. Elle permet de créer une instance du model de la base de donnée. Les données pourront être ensuite stockées dans le store. Le template HTML est également créé et la vue est liée à celui-ci. Le controller pourra effectuer les opérations de CRUD en faisant le lien entre le model et la vue. 

`function setView()` Fonction qui gère le routing de l'application. Elle permet de charger la bonne vue  en fonction de l'url (#/ , #/active, #/completed).


### Store.js
Fichier qui permet la création de la base de données de l'application. Le projet utilise l'API web `Storage` qui donne accès au stockage local `LocalStorage` du navigateur. Les données de la todolist vont être stockées grâce à ce système.

* `function Store(name, callback)` Créé une nouvelle base de données dans le `LocalStorage` du navigateur, si elle n'existe pas déjà. La base de données est un tableau d'objets qui représenterons les items de la todolist.

![tableau_localstorage](http://clementcornet.fr/projet8/img/spec_techniques/screen_localstorage.png)

* `Store.prototype.find` Permet de trouver un item dans la base à partir d'une propriété de celui-ci.  

* `Store.prototype.findAll` Récupère l'ensemble des items de la base de données (en parsant le tableau JSON du LocalStorage).

* `Store.prototype.save` Enregistre un nouvel item dans la base avec un **ID** unique. Si l'**ID** existe déjà, la fonction met à jour les propriétés de l'item. 

* `Store.prototype.remove` Supprime un item de la base de données d'après son **ID**

* `Store.prototype.drop` Vide entièrement la base de données de tous les items.

### Model.js
Ce fichier créé un nouveau model de base de donnée. Il se connecte au `LocalStorage` du navigateur par le biais de l'objet storage. Il utilisera les méthodes du fichier `Store.js` pour effectuer les opérations sur la base de données, qui seront appelées via la controller.

* `Model` Créé une nouvelle instance de Model, d'après l'objet storage passé en paramètre.
* `Model.prototype.create` Créé un nouveau model d'item pour la todo. Le model est enregistré dans le storage.     
* `Model.prototype.read` Récupère un ou plusieurs models d'après leurs ID ou leurs propriétés.   
* `Model.prototype.update` Mise à jour d'un model dans la base de données.
* `Model.prototype.remove` Supprime un model du storage.  
* `Model.prototype.removeAll` Supprime tous les models du storage.   
* `Model.prototype.getCount` Permet de récupérer le nombre d'items total et le nombre d'items actifs et complétés dans la base.  


### Template.js

Ce fichier fourni le code HTML de l'application et injecte les données relatives à chaque item de la todolist. Le rendu s'effectue dans le fichier `View.js` via le controller.

* `function Template()` Fourni le template HTML de la todolist.
* `Template.prototype.show ` Permet d'injecter les données du LocalStorage dans le template html.
* `Template.prototype.itemCounter` Permet l'affichage du nombre de tâches actives.
* `Template.prototype.clearCompletedButton` Permet l'affichage ou non de bouton "Clear Completed". 

### View.js

Le rendu visuel de l'application se situe dans ce fichier. Il fourni les méthodes au controller pour l'affichage de l'interface. Les changements d'états du template html s'effectuent ici.

* `function View` Récupère le template à utiliser et défini les éléments html dans des variables via les "helpers".
* `View.prototype._removeItem` Supprime un item dans la liste suivant son ID.
* `View.prototype._clearCompletedButton` Affiche ou dissimule le bouton "Clear Completed".
* `View.prototype._setFilter` Met en surbrillance le filtre sélectionné selon l'url de la page.
* `View.prototype._elementComplete` Permet de barrer une tâche complétée.
* `View.prototype._editItem` Affiche l'input text qui permet d'éditer une tâche existante. 
* `View.prototype._editItemDone` Restaure l'affichage initial d'une tâche après son édition.
* `View.prototype.render` Cette fonction est appelée via le controller. Elle prend en premier paramètre une fonction callback et en deuxième paramètre les données de la todolist.
  * `showEntries` Insère le template html de la todolist avec les données associées.
  * `removeItem` Supprime un item de la liste.
  * `updateElementCount` Met à jour le nombre d'items dans la liste.
  * `clearCompletedButton` Met à jour l'affichage du bouton "Clear Completed".
  * `contentBlockVisibility` Affiche ou masque le footer en fonction de la présence ou non d'items dans la liste. 
  * `toggleAll` Ajoute la statut "completed" à tous les items de la liste.
  * `setFilter` Gère la surbrillance des filtres.
  * `clearNewTodo` Vide l'input text pour ajouter une nouvelle tâche.
  * `elementComplete`Gère l'affichage d'une tâche complétée.
  * `editItem` Gère l'affichage d'une tâche en cours d'édition (affiche un input avec le titre de la tâche).
  * `editItemDone` Gère l'affichage après l'édition d'une tâche (supprime l'input d'édition).
* `View.prototype._itemId` Retourne l'ID d'une tâche.
* `View.prototype._bindItemEditDone` Gère l'affichage à la perte du focus d'une tâche en édition.
* `View.prototype._bindItemEditCancel`Gère l'affichage si une tâche en édition est annulée.
* `View.prototype.bind` Gestionnaire d'événements qui permet le rendu en fonction des actions effectuées par l'utilisateur.

### Controller.js
Ce fichier permet de faire le lien entre les données de la base (Model) et l'interface du site (View). Quand il y a une action de l'utilisateur, le controller permet de mettre à jour la base et l'interface.

* `function Controller(model, view)` Cette fonction fait le lien entre le model et la view.
* `Controller.prototype.setView` Initialise la view en fonction de l'url.
* `Controller.prototype.showAll` Effectue le rendu de toutes les tâches dans la base
* `Controller.prototype.showActive` Effectue le rendu de toutes les tâches actives dans la base
* `Controller.prototype.showCompleted` Effectue le rendu de toutes les tâches complétées dans la base
* `Controller.prototype.addItem` Ajoute une nouvelle tâche dans la base.
* `Controller.prototype.editItem` Déclenche le mode édition d'une tâche.
* `Controller.prototype.editItemSave` Enregistre une tâche modifiée dans la base et fait le rendu.
* `Controller.prototype.editItemCancel` Annule la modification d'une tâche.
* `Controller.prototype.removeItem` Supprime une tâche et effectue le rendu.
* `Controller.prototype.removeCompletedItems` Supprime toutes les tâches complétées.
* `Controller.prototype.toggleComplete` Complète ou active une tâche.
* `Controller.prototype.toggleAll` Complète toutes les tâches.  
* `Controller.prototype._updateCount` Met à jour le nombre de tâches dans la liste.
* `Controller.prototype._filter` Filtre les tâches, en fonction de la route.
* `Controller.prototype._updateFilterState` Mets en surbrillance le filtre en fonction de la route.


