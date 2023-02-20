# Les Dés des cartes
Un lieu a un dé constitué de 6 faces, chacune correspondant à une liste de loot.
Chaque objet dans la liste doit correspondre à un Tier.
La face obtenue détermine parmi quelle liste de loot la nouvelle carte sera spawned.

## Exemple de Lieu : Forest
> ## Faces du dé 
> `R,R,R,T,P,x`
>
> _Le `x` indique un échec ?_
> ## Listes de loot
> * Ressources 
>     * Stone T1
>     * Diamond T4
> * Enemies  
>     * Rat, T1
>     * Thief, T2
> * PNJ 
>     * Merchand, T1
>     * Informateur, T2
>     * Gérard (Unique, => F ), T3


Le follower qui explore le lieu a aussi son dé à 6 faces numériques, chaque valeur correspondant à un Tier.
Au début du jeu, seuls les Tiers bas sont accessibles. Ex de dé de début de jeu  : `1,1,1,1,1,2`. _On peut imaginer des objets ou autres modificateurs qui changeraient ces valeurs de base._

* Le résultat des 2 dés donne la liste et l'item à spawn.
* Si aucun objet correspond au Tier obtenu, on loot l'objet du précédent Tier disponible. Ex : un résulat `R2` sur le lieu en exemple donne la Ressource de Tier 1 (Stone)
* Chaque liste doit donc avoir obligatoirement un item de Tier 1. _Ajouter une validation sur ça sur les SO, ou bien un TU qui test tous les SO paramétrés ?_