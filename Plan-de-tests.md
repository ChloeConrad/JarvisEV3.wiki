# Sommaire
* [1. Présentation de tests](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [a. Objectifs et méthodes]()
  * [b. Documents de référence]()
* [2. Tests Fonctionnels]()
  * [a. Sensors]()
  * [b. Se déplacer]()
  * [c. Tourner angler]()
  * [d. Ouvrir/Fermer pinces]()
  * [e. Repérer palet]()
  * [f. Reconnaître adversaire]()
  * [g. Repérer cassure]()
  * [h. Accélérations]()
  * [i. Homologation - Déplacement jusqu'à la zone adverse]()
  * [j. Homologation - Aller marquer]()
  
* [3. Description des tests d'intégration]()
* [4. Description des tests unitaires]()


## 1. Présentation de tests

Ce document sert à présenter et expliciter les tests utilisés afin d'attester du bon fonctionnement de notre programme, ainsi que son efficacité dans le cadre de sa participation au concours.

### a. Objectifs et méthodes

Le programme Jarvis à pour objectif de guider notre robot dans le cadre d'une compétition de "football". Dans des matchs opposants deux robots, ceux-ci devront essayer de ramener le plus de palets dans les cages adverses dans la limite du temps impartit (5 min). 

Le programme doit donc être capable de se déplacer (avancer droit, se tourner), d'interagir avec son environnement (identifier les couleurs, attraper un palet) et de fonctionner dans le cadre du concours (aller marquer, éviter l'adversaire). 

### b. Documents de référence 

Tous les documents ayant servi à l'élaboration de ce plan de test, ainsi qu'à travers tout le projet sont présents sur ce GitHub et accessible ci-dessous : 

> * [Cahier des charges](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges) 
> * [Diagramme d'états de Jarvis](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis)
> * [Échéancier/Diagramme de Gantt](https://github.com/ChloeConrad/JarvisEV3/wiki/%C3%89ch%C3%A9ancier----Diagramme-de-Gantt)

### c. Liste des tests

> * Se déplacer
> * Tourner angle
> * Ouvrir/Fermer pinces
> * Sensors
> * Repérer Palet
> * Reconnaître Adversaire
> * Repérer Cassure (mur)
> * Accélérations
> * Homologation - Déplacement jusqu'à la zone adverse
> * Homologation - Aller marquer

## 2. Tests fonctionnels 

Cette partie décrit les scénarios (et enchaînements) permettant de répondre aux contraintes de projet, notamment lié à la phase d'homologation le jour du concours. 

### a. Sensors

* **Identification**


* **Description**


* **Contraintes**


* **Dépendances**


* **Procédure de test**

### b. Se déplacer 

* **Identification**

Se déplacer d'une certaine distance

* **Description**

Permet de vérifier que le robot est capable de se déplacer d'une distance donnée. 
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à avancer d'une distance précise (la variabilité du robot est prise en compte dans le résultat attendu), mais aussi à s'arrêter en cas d'obstacle.

* **Contraintes**

Le match se passant dans une arène (= murs), le robot doit être capable de s'arrêter en cas d'obstacle. 

* **Dépendances**

Il n'y a aucun test à mener préalablement 

* **Procédure de test**

### c. Tourner angle 

* **Identification**


* **Description**


* **Contraintes**


* **Dépendances**


* **Procédure de test**

### d. Ouvrir/Fermer Pinces

* **Identification**


* **Description**


* **Contraintes**


* **Dépendances**


* **Procédure de test**


### e. Repérer Palet

* **Identification**

Repérer un palet

* **Description**

Permet de vérifier que le robot est capable de repérer un palet.
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à se tourner en direction du palet le plus proche. 

* **Contraintes**


* **Dépendances**

Afin de rechercher un palet, le robot doit être capable d'effectuer un 360° afin de couvrir une large zone de recherche. 

* **Procédure de test**

### f. Reconnaître Adversaire

* **Identification**


* **Description**


* **Contraintes**


* **Dépendances**


* **Procédure de test**

### g. Repérer Cassure (mur)

* **Identification**


* **Description**


* **Contraintes**


* **Dépendances**


* **Procédure de test**

### h. Accélération

* **Identification**


* **Description**


* **Contraintes**


* **Dépendances**


* **Procédure de test**


### i. Homologation - Déplacement jusqu'à la zone adverse

* **Identification**

Déplacement jusqu'à la zone adverse

* **Description**

Permet de vérifier que le robot est capable de se déplacer de son point de départ à la zone d'en-but adverse.
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à accomplir sa traversée. 

* **Contraintes**

Le robot constitue une variable lors de l'exécution de ce test. En effet, les deux roues ne tournent pas à la même vitesse/puissance, ce qui peut dévier la trajectoire du robot. Une fois cette variable prise en compte, il est toutefois possible de rectifier cette variation. 

* **Dépendances**

Aucun test n'est à réaliser 

* **Procédure de test**

Le robot est placé sur l’un des points de départ du terrain. Le programme lui est ensuite transmis, et nous considérons le test réussi lorsqu’il s’arrête dans l’en-but adverse, av

### j. Homologation - Aller marquer 

* **Identification**


* **Description**


* **Contraintes**


* **Dépendances**


* **Procédure de test**





## 3. Description des tests d'intégration

Nous ne sommes pas en mesure de réaliser et de proposer de test d'intégration dans la mesure où nous apprenons la pertinence de ces tests en fin de projet.

## 4. Description des tests unitaires 

Les tests unitaires concernant les tests des classes, fonctions et méthodes au fur et à mesure de la programmation du code, cela ne serait plus utile/réalisable d'en réaliser au moment où nous apprenons leur pertinence. 



