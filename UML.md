![uml version 8](https://github.com/projet2019/MemoryGame/blob/joel/UML/UML_V9.JPG)


Le classe Game représente le lieu de déroulement de la partie pour les joueurs. A chaque fois qu’un joueur retourne une carte (showCard), il la conserve si paire ou la retourne.initialement les cartes sont mélangées (shuffle) et puis comparer (isOnBoard)au tour d’un joueur.La partie se termine quand un des joueurs gagne (gainScore).
* N.B: Ce diagramme évoluera au fur et à mesure que nous ajouterons  d'autres fonctionnalités et création d’interactions.

Legende :

---> sens de lecture (gauche vers la droite)

Relation
* Card  ---> Board
* Game ---> Board
* Game ---> Card
* Player ---> Game
* Player --->Board
* Player  --->  Card

