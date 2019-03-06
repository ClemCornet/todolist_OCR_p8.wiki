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

* `qs` Simplifie la méthode `querySelector` qui permet de retourner le premier élément dans le document correspondant au sélecteur 
* `qsa`
* `$on`
* `$delegate`
* `$parent`
* `NodeList.prototype.forEach = Array.prototype.forEach;`


    
### App.js
### Controller.js
### Model.js
### Store.js
### Template.js
### View.js