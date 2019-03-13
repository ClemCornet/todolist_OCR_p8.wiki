# Bugs de l'application

* Correction d'un bug de syntaxe qui empêché l'ajout de tâches (`controller.js`) :

Trouvé :<br/>
`Controller.prototype.adddItem`<br/>
Remplacé:<br/>
`Controller.prototype.addItem`

* Correction d'un bug qui peut engendrer la création d'une ID déjà existante liée à une tâche (`store.js`) :<br/>
Trouvé :<br/>

`	    var newId = ""; 
	    var charset = "0123456789";

        for (var i = 0; i < 6; i++) {
     		newId += charset.charAt(Math.floor(Math.random() * charset.length));
		}`



Remplacé (deux solutions possibles): 





# Optimisations