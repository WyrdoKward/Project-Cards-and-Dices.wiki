## Général
Pas forcément un "monstre" mais peut représenter une menace + abstraite (météo, maladie, malédiction...).
Possède son propre timer, qui déclenche une action à la fin (Combat, Consommation d'une ressource, blessure d'un follower, spawn d'une autre menace...).
Un follower (ou autre -invocation...) peut snapper sur la menace avant la fin du temps imparti pour tenter de la neutraliser.

A la fin de son timer, peut disparaître après avoir causaé son méfait, ou bien réinitialiser le timer et recommencer jusqu'à ce que la menace soit gérée.

## Fin du timer
* Si menace laissée seule : `ExecuteThreat()`
* Si gérée : Test si Failure ou Success
  * réussite : neutralisation de la menace
  * échec : conséquence négative propre à cette menace sur le follower ou autre

## Attributs pour le Scriptable Object : 
* 
* threatTime : Temps imparti avant que la menace fasse effet
* color : couleur de la carte
* isLoop : true si le timer doit recommencer tant qu'elle n'est pas neutralisée
* dices : les dés pour son test