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

La majorité du temps de chargement est pris par les scripts JS (< 50%). Le chargement du HTML, le rendu et le painting prennent > 15%.

![memory](http://clementcornet.fr/projet8/img/audit/myapp/loading/memory.png)

La mémoire requise par l'application est de **3mo**, ce qui convient à tous les types de périphériques.


## Performances de l'application en fonctionnement

Pour analyser l'application en fonctionnement, nous avons réalisé des opérations basiques d'utilisateur.

**1. Écriture, ajout et suppression de 3 tâches**
* script : **27.5ms**
* rendu : **18.5ms**
* mémoire demandée : **>1%**

![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_01/performance.png)
![](http://clementcornet.fr/projet8/img/audit/myapp/operating/tache_01/memory.png)

**2. Compléter une tâche**
**3. Vider 3 tâches complétées**
**4. Afficher successivement les vues "All", "Active" et "Completed" **


***


# Application TodoListMe

## Chargement de l'application
## Comparaison des temps de chargement
## Pour & Contre  