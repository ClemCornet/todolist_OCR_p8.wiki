# Notre application

L'audit de performance de l'application révèle que la page se charge très rapidement, utilise peu de mémoire et affiche le contenu immédiatement. L'application est basée uniquement sur des ressources **HTML**, **CSS**, **vanilla Javascript**. Aucune librairie javascript, ni CSS n'est chargée. Pas de contenu multimédia annexe chargé (images, vidéos). Une police de caractère présente par défaut dans les systèmes d'exploitation est utilisée.

L'audit a été effectué à l'aide des outils **dev tools** de Google Chrome (Version 73.0, 64bits) sur un ordinateur Windows 10. La page testée est hébergée sur un serveur mutualisé OVH à ce lien : https://clementcornet.fr/todo-list/


## Chargement de l'application
![](http://clementcornet.fr/projet8/img/audit/myapp/loading/chargement.png)

* Nombre de requêtes : **13**
* Transféré : **19.1KB**
* Temps de transfert: **159ms**
* Chargement du DOM: **156ms**
* Page chargée en : **286ms**

_A noter : 2 requêtes avec le status 404, dû à l'absence du fichier learn.json et du favicon_

![performance](http://clementcornet.fr/projet8/img/audit/myapp/loading/peformance.png)

La majorité du temps de chargement est pris par les scripts JS (< 50%). Le chargement du HTML, le rendu et le painting prennent < 15%.

![memory](http://clementcornet.fr/projet8/img/audit/myapp/loading/memory.png)

La mémoire requise par l'application est de **3MB**, ce qui convient à tous les types de périphériques.


## Performances de l'application en fonctionnement

Pour analyser l'application en fonctionnement, nous avons réalisé des opérations basiques d'utilisateur.

**1. Écriture, ajout et suppression de 3 tâches**
* script : **27.5ms**
* rendu : **18.5ms**
* mémoire demandée : **<2%**

![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_01/performance.png)
![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_01/memory.png)

**2. Compléter une tâche**
* script : **7.8ms**
* rendu : **7.2ms**
* mémoire demandée : **<2%**

![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_02/performance.png)
![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_02/memory.png)

**3. Vider 3 tâches complétées**
* script : **10ms**
* rendu : **2.6ms**
* mémoire demandée : **<2%**

![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_03/performance.png)
![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_03/memory.png)

**4. Afficher successivement les vues All, Active et Completed**
* script : **13.8ms**
* rendu : **16ms**
* mémoire demandée : **<2%**

![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_04/performance.png)
![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_04/memory.png)

**Conclusion :**

L'application entièrement chargée nécessite des ressources minimales. Les tests effectués montrent une faible utilisation de la mémoire ainsi que des temps de script et de rendu très courts. Elle maintient la mémoire JS, la puissance de calcul et la mémoire GPU à un niveau bas et constant.

***

# Application TodoListMe

Le site [Todolistme](http://todolistme.net/) est également une solution de gestion de tâches, mais qui présente des fonctionnalités plus poussées. Son interface graphique est plus étoffée et le système de gestion de tâche plus évolué.
Parmi les fonctionnalités supplémentaires nous pouvons retrouver :

* Barres de progression pour évaluer le nombre de tâches restantes et faites
* Système de drag and drop pour compléter une tâche
* Possibilité de planifier une tâche pour le jour suivant ou une date précise
* Création de plusieurs listes de tâches
* Création de catégories pour stocker des listes
* Système de tri des tâches (Alphabétique, Date, Aléatoire)
* Création d'un compte utilisateur

## Chargement de l'application

![](http://clementcornet.fr/projet8/img/audit/todolistme/loading/chargement.png)

* Nombre de requêtes : **86**
* Transféré : **179KB**
* Temps de transfert: **1.43s**
* Chargement du DOM: **799ms**
* Page chargée en: **2.01s**

![](http://clementcornet.fr/projet8/img/audit/todolistme/loading/performance.png)
Les scripts JS occupent la majorité du temps de chargement (> 60%). Le chargement du HTML, le rendu et le painting prennent 15%.

![](http://clementcornet.fr/projet8/img/audit/todolistme/loading/memory.png)
Pour démarrer l'application nécessite en moyenne **12MB** de mémoire.

## Comparaison des temps de chargement

|  | Todo list app | Todolistme |
| --- | --- | --- |
| Nombre de requêtes: | **13** | **86** |
| Transféré: | 19.1KB | 179KB |
| Temps de transfert: | 159ms | 1.43s |
| Chargement du DOM: | 156ms | 799ms |
| Page chargée en: | 286ms | 2.01s |


## Conclusion

En conclusion, les deux applications de gestion de tâches sont différentes sur beaucoup de points. Notre application offre des performances largement supérieures à celle de notre concurrent. En contre-partie, l'interface et les fonctionnalités offertes sont limitées.

### Todo-list-app

**Avantages (+)**

* Temps de chargement très rapides
* Application très performante en fonctionnement
* Usage du vanilla JS sans bibliothèque externe
* Modèle MVC très bien structuré et facile à "scaler"
* Code très bien documenté
* Design de l'interface épuré

**Inconvénients (-)**

* Fonctionnalités limitées
* Stockage des tâches dans le storage du navigateur
* Pas de système de base de données externe

### Todolistme


**Avantages (+)**

* Nombreuses fonctionnalités pour la gestion des tâches
* Interface évoluée
* Possibilité de stocker les tâches sur un serveur


**Inconvénients (-)**

* Temps de chargement
* Consommation de la mémoire 
* Performance globale fortement impactée par le Javascript
* Utilisation de la bibliothèque Jquery (lourde)
* Beaucoup de script tiers chargés (Tags de publicité etc...)




