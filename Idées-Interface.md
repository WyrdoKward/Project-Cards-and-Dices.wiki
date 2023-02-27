# Dés
* lancer en 3D (comme Slice and Dice)
* Dans une zone prévue à cet effet => Panel en popup qui pause le jeu durant le lancer  
    [Unity Panel Manager - Panels & Popups the RIGHT WAY! (Unity 2021)](https://www.youtube.com/watch?v=texonivDsy0)
* Pauser le temps IG pendant le lancer de dés
    * Evite de faire perdre du temps supplémentaire aux joueurs après un timer.
    * Permet de gérer successivement plusieurs timers qui finissent proche en faisant 1 pause-dés à la fois
    * /!\ Dans les Update() vérifier que y'a pas plusieurs timers qui finissent dans la même frame, et bien les faire les successivement