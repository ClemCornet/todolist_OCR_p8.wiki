# Analyse technique
## Arborescence du projet
![arborescence](http://clementcornet.fr/projet8/img/spec_techniques/arbo_projet.png)

L'application est composée de : 
* `index.html` , la vue de l'application
* dossier `js` contenant les fichiers javascript pour le fonctionnement de l'application
* dossier `node_modules` pour les packages node (css et framework de test Jasmine) 
* dossier `test` pour les tests unitaires de l'application

## Le Javascript de l'application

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

`function Store(name, callback)`

`Store.prototype.find` Créé une nouvelle base de données dans le `LocalStorage` du navigateur, si elle n'existe pas déjà. La base de données est un tableau d'objets qui représenterons les items de la todolist.

![tableau_localstorage](http://clementcornet.fr/projet8/img/spec_techniques/screen_localstorage.png)

`Store.prototype.findAll`

`Store.prototype.save`

`Store.prototype.remove`

`Store.prototype.drop`

### Model.js




### Template.js

### View.js

### Controller.js



