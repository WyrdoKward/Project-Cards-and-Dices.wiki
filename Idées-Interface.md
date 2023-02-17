# Dés
* lancer en 3D (comme Slice and Dice)
* Dans une zone prévue à cet effet
* On peut pauser le temps IG pendant le lancer de dés
    * Evite de faire perdre du temps supplémentaire aux joueurs après un timer.
    * Permet de gérer successivement plusieurs timers qui finissent proche en faisant 1 pause-dés à la fois
    * /!\ Dans les Update() vérifier que y'a pas plusieurs timers qui finissent dans la même frame, et bien les faire les successivement