En aquesta pràctica hem creat el nostre primer joc amb Phaser.io en conjunt, Influencer Singularity.

En principi volíem implementar quatre minijocs pensats a la classe de DCVJ però per qüestions de temps i personals, només hem tingut temps de fer un petit minijoc on es veuen en funcionament cadascun dels requisits proposats. Hem decidit fer una mena de Cookie Clicker amb temporitzador el qual seria una idea de minijoc. El concepte del joc Influencer Singularity és que tenim 100 dies per aconseguir fans infinits i llençar-los a tots contra un forat negre per parar la seva expansió. Cada dia es proposa un minijoc seleccionat d'una llista dels molts possibles. La idea de la DEMO és que el Cookie Clicker podria ser-ne un d'ells. A falta de temps per implementar l'economia dels fans, perdre el minijoc fa que no avanci el dia mentre que guanyar sí.

_(Algunes decisions de disseny i disposició són similars al memory ja que l'hem agafat de base per no haver de començar des de zero.)_

Hem anat comentant a trets generals el progrés i canvis realitzats a la descripció de cada commit i a les issues però aquesta pàgina conté els aspectes que volem destacar de cada apartat. La modificació del codi ha estat dividida en les següents parts, on expliquem com hem implementat cada mecànica i alguns dels problemes trobats:

***

### MENÚ INICIAL

Segueix quasi la mateixa estructura que el Memory amb l'únic detall del comptador de dies restants i el logo animat al passar el mouse per sobre. Hem intentat animar el logo en svg i en css però per alguna raó cap de les dues ha semblat funcionar. Hem acabat fent un .gif amb 4 dibuixos diferents amb svg. L'animació al passar per sobre, llavors l'hem fet al menu_controller, canviant la src de la imatge. Respecte al comptador de dies restants, encara que fer servir VUE hagués estat més professional i consistent amb la resta del menú (opcions, load), hem trobat innecessari el seu ús i hem optat per posar només 5 línes de codi normal de JS.

***

### ESCENA PRINCIPAL

Respecte l'escena del Cookie Clicker, vodríem destacar la manera en la qual hem implementat el temporitzador. L'objecte time de GameScene (vé per defecte amb l'escena de phaser) té un mètode que permet afegir un event que crida una funció cada vegada que s'acaba el delay que li especifiquem i es repeteix tantes vegades com li posem. Llavors, hem utilitzat les repeticions de l'event com a segons (també van descendent). Com a mil·lèssimes, hem trobat que l'event té el mètode getProgress() que retorna un nombre amb diversos decimals entre 0 i 1 depenent del progrés actual per cridar la funció especificada a l'inicialització de l'event. Fent 1 - aquest progrés ens dona els segons restants abans que es torni a cridar la funció (0.XXXX). Només ens cal truncar a partir de la coma dels decimals per obtenir les mil·lèssimes que volem.

L'execució d'aquesta escena té tres seccions o comportaments diferents separats per una variable anomenada gameStage. A gameStage 0, es mostra una petita animació del que s'ha de fer al minijoc. En el cas del Cookie Clicker, es mostra una bombolla cridant "Click!". A gameStage 1, el jugador ja pot interactuar amb el joc i comencen a moure's els objectes de la pantalla. Passem a gameStage 2 quan el temporitzador arriba a 0:000 o quan el jugador aconsegueix completar el minijoc abans que s'acabi el temps. En aquest stage, es torna a treure el control del jugador i es mostra una petita animació de tancada del minijoc juntament amb un text que indica si el jugador ha guanyat o perdut i amb quin temps final.

Durant el gameStage 2, tots els sprites es posen en moviment. El fons és un sprite de gran tamany que es va desplaçant horitzontalment per la pantalla. La llet de l'animació final es comporta de manera similar amb l'única excepció que també es mou cap amunt. L'"explosió" i la galleta roten en direccions oposades mentre la primera va augmentant i reduïnt el seu tamany de manera sinusoidal. Tots aquests moviments depenen del frame rate actual ja que no disposem de cap component delta (al menys no l'hem utilitzat per un projecte tan simple com aquest). Suposem que en una màquina més feble el gameplay seria el mateix però les animacions es veurien més lentes.

***

### PAUSE

Hem intentat implementar una mena de menú de pausa però només ens ha donat temps d'implementar una pausa del joc en general. Amb la tecla ESC es pot provar que funcioni de la manera esperada.

***

Trobem que ha estat un treball en grup prou divertit, imprevistos de banda. Phaser sembla ser dels millors motors per fer jocs a la web amb JS i, veient els exemples que crea la gent, estem segurs de que té un potencial molt més gran del que hem pogut aprecitar. No trobo que cal sortir d'aquesta pràctica sent experts en Phaser però definitivament serveix com una bona introducció per buscar-hi més a fons.

https://influencer-singularity-org.github.io/InfluencerSingularityGame/

***

### MANUAL D'USUARI

Opcions: Es pot regular la dificultat del joc. Aquesta afecta al temps inicial del temporitzador i a la dificultat en general per completar el minijoc. En el cas del Cookie Cliker, es redueix el tamany de la galleta necessari per guanyar.

Save/Load: Es pot guardar en meitat de la partida o estant en pause. Al carregar, s'arrodoneix a l'alta el nombre de segons restants del temporitzador ja que els jocs tendeixen a ser molt ràpids. També es guarda el progrés realitzat del minijoc (tamany de la galleta).

Exit: No hi ha sortida

Inputs:
> Click: Afecta al tamany de la galleta
> ESC: Pausa el joc

Objectiu: Reduir el suficient el tamany de la galleta abans que s'acabi el temps.
Recompensa: Avança 1 dia.