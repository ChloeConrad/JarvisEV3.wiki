# Sommaire
* [1. Présentation de tests](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [a. Objectifs et méthodes]()
  * [b. Documents de référence]()
* [2. Tests Fonctionnels]()
  * [a. Identification]()
  * [b. Description]()
  * [c. Contraintes]()
  * [d. Dépendances]()
  * [e. Procédure de test]()
* [3. Description des tests d'intégration](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [a. Description du test](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [b. But du test](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [c. Principe de réalisation](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
* [4. Description des tests unitaires](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [a. Mise en œuvre](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [b. Données d'entrées, résultats attendues, critère d'évaluation](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)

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

> * Avancer droit 
> * Avancer courbé 
> * Pivoter d'un certain angle 
> * Différencier mur/palet
> * Aller chercher un palet
> * Marquer un but
> * Reconnaître couleur 
> * Marquer premier but 
> * Marquer deuxième but 

## 2. Tests fonctionnels 

Cette partie décrit les scénarios (et enchaînements) permettant de répondre aux contraintes de projet, notamment lié à la phase d'homologation le jour du concours. 

### a. Identification

Traverser Terrain 

### b. Description

Permet de vérifier que le robot est capable de se déplacer de son point de départ à la zone d'en-but adverse.
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à accomplir sa traversée. 

### c. Contraintes

Le robot constitue une variable lors de l'exécution de ce test. En effet, les deux roues ne tournent pas à la même vitesse/puissance, ce qui peut dévier la trajectoire du robot. Une fois cette variable prise en compte, il est toutefois possible de rectifier cette variation. 

### d. Dépendances

Aucun test n'est à réaliser 

### e. Procédure de test


## 3. Description des tests d'intégration

Description des tests d’intégration. Pour chaque test :

### a. Description du test : 

Décrire le test de façon externe

### b. But du test :

Décrire ce que prouve le test

### c. Principe de réalisation

Décrire la procédure de test ainsi que les paramètres et

## 4. Description des tests unitaires 

Pour chaque module/classe :

### a. Mise en œuvre 

### b. Données d'entrées, résultats attendues, critère d'évaluation
