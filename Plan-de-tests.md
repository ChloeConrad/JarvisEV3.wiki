# Sommaire
* [1. Présentation de tests](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#1-pr%C3%A9sentation-de-tests)
  * [a. Objectifs et méthodes](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#a-objectifs-et-m%C3%A9thodes)
  * [b. Documents de référence](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#b-documents-de-r%C3%A9f%C3%A9rence)
  * [c. Liste des tests](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#c-liste-des-tests)
* [2. Tests Fonctionnels](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#2-tests-fonctionnels)
  * [a. Sensors](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#a-sensors)
  * [b. Se déplacer (+ s'arrêter en cas d'obstacle)](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#b-se-d%C3%A9placer--sarr%C3%AAter-en-cas-dobstacle)
  * [c. Tourner angler](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#c-tourner-angle)
  * [d. Ouvrir/Fermer pinces](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#d-ouvrirfermer-pinces)
  * [e. Repérer palet](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#e-rep%C3%A9rer-palet)
  * [f. Reconnaître adversaire](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#f-reconna%C3%AEtre-adversaire)
  * [g. Accélérations](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#g-acc%C3%A9l%C3%A9ration)
  * [h. Homologation - Déplacement jusqu'à la zone adverse](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#h-homologation---d%C3%A9placement-jusqu%C3%A0-la-zone-adverse)
  * [i. Homologation - Aller marquer](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#i-homologation---aller-marquer)
  
* [3. Description des tests d'intégration](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#3-description-des-tests-dint%C3%A9gration)
* [4. Description des tests unitaires](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests#4-description-des-tests-unitaires)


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

> * Sensors
> * Se déplacer (+ s'arrêter en cas d'obstacle)
> * Tourner angle
> * Ouvrir/Fermer pinces
> * Repérer Palet
> * Reconnaître Adversaire
> * Accélérations
> * Homologation - Déplacement jusqu'à la zone adverse
> * Homologation - Aller marquer

## 2. Tests fonctionnels 

Cette partie décrit les scénarios (et enchaînements) permettant de répondre aux contraintes de projet, notamment lié à la phase d'homologation le jour du concours. 



### a. Sensors

* **Identification**

Sensors

* **Description**

Test des différents sensors du robot, lui permettant de récupérer des informations sur son environnement.

3 seront majoritairement utilisé dans notre programme : 

> * Color Sensor
> * Touch Sensor
> * Ultra Sonic Sensor 

Le robot sera testé directement en condition de match, c'est-à-dire dans l'arène du tournoi.
Pour tester le capteur couleur, il suffira de déplacer le robot au-dessus des lignes de couleur tracé sur le terrain. 
Le capteur Ultra Sonic sera quant à lui tester en mesurant des distances (nécessite un mètre afin de pouvoir valider les observations du robot).
Le Touch Sensor sera tout simplement déclenché manuellement. 

* **Contraintes**

Les capteurs dépendent grandement de la variabilité propre au robot. Il est donc nécessaire de prendre en compte leurs branchements (ports).

* **Dépendances**

Aucun test n'est à mener avant ceux effectué sur les sensors.

* **Procédure de test**

Les tests consisteront à présenter différents éléments au robot (couleur, obstacle, pression) et à comparer ses observations (couleur, distance, pression détectée) aux réponses attendues.

***

### b. Se déplacer (+ s'arrêter en cas d'obstacle)

* **Identification**

Se déplacer d'une certaine distance

* **Description**

Permet de vérifier que le robot est capable de se déplacer d'une distance donnée. 
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à avancer d'une distance précise (la variabilité du robot est prise en compte dans le résultat attendu), mais aussi à s'arrêter en cas d'obstacle.

* **Contraintes**

Le match se passant dans une arène (= murs) et avec un adversaire dont il est difficile de prévoir les mouvements, le robot doit être capable de s'arrêter en cas d'obstacle. 

* **Dépendances**

Afin de détecter la distance à laquelle s'arrêter, nous avons besoin que le Ultra Sonic Sensor soit opérationnel (test Sensor).

* **Procédure de test**

Le robot est placé dans l'arène et une distance lui est donné. S'il arrive à la parcourir et à s'arrêter sans problème détecté, l'opération est réitérée en plaçant cette fois ci un obstacle devant lui. Cette fois, le robot doit être capable d'avancer jusqu'à se trouver à une distance raisonnable de l'obstacle et s'arrêter avant de le percuter. 

***

### c. Tourner angle 

* **Identification**

Tourner angle 

* **Description**

Permet de vérifier que le robot est capable de pivoter d'un angle donné.
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera la capacité du robot à effectuer une rotation à partir d'un chiffre (degré) donné. 

* **Contraintes**

Aucune contrainte n'a été relevé lors de ce test.

* **Dépendances**

Aucun test n'est nécessaire avant de procéder à celui-là. 

* **Procédure de test**

Le robot est placé dans l'arène prévue pour la compétition, et on lui donne un degré duquel il est censé pivoter (180° la plupart du temps, afin d'être capable de mesurer s'il est parvenu à effectuer un demi-tour). 

***

### d. Ouvrir/Fermer Pinces

* **Identification**

Ouvrir/Fermer Pinces

* **Description**

Permet de tester que le robot est capable d'ouvrir et ferme ses pinces quand demander et/ou nécessaire.
Le robot est mis en condition dans l'arène prévue pour la compétition.

* **Contraintes**

La capacité d'ouverture des pinces du robot est à prendre en compte. Une attention particulière est nécessité afin d'éviter de casser les pinces en les fermant/ouvrant trop fort.

* **Dépendances**

Le test des sensors est nécessaire avant celui-ci, dans l'optique où le Touch Sensor peut être utilisé afin de déclencher la fermeture des pinces.

* **Procédure de test**

Le programme donnant l'ordre au robot d'ouvrir et de fermer ses pinces et lancés. En cas de succès, on procède une nouvelle fois à l'ouverture des pinces, puis à sa capacité à fermer ses pinces en cas de déclenchement du capteur sensoriel (détection de palet).

***

### e. Repérer Palet

* **Identification**

Repérer un palet

* **Description**

Permet de vérifier que le robot est capable de repérer un palet.
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à se tourner en direction du palet le plus proche. 

* **Contraintes**

Le robot doit être capable de s'orienter vers le palet le plus proche, de la manière la plus efficace possible (tourner dans un sens ou dans l'autre afin d'être le plus efficace possible). 
Prêt des angles de l'arène, le robot peut détecter une cassure à cause d'un effet de "rebond" du capteur ultra sonique.

* **Dépendances**

Le test des sensors est nécessaire afin de pouvoir mesurer les distances, et ainsi repérer le palet le plus proche du robot. Le test de rotation est également utile, permettant au robot d'effectuer un 360° degré dans l'optique de localiser les éléments prêt de lui. 

* **Procédure de test**

Le robot est placé dans l'arène, ainsi qu'un palet. Le programme est lancé. L'opération est considérée comme un succès si le robot est capable de localiser le pavé, puis de s'orienter dans sa direction à la fin de son 360° degré, de préférence de la manière la plus efficace possible (si le palet est sur la gauche du robot à 10° par exemple, il est attendu qu'il tourne de ce côté-là plutôt que d'initier un 350° vers la droite).

***

### f. Reconnaître Adversaire

* **Identification**

Reconnaître Adversaire

* **Description**

Permet de tester que le robot est capable de différencier un palet et un adversaire potentiel (autre robot).
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à reconnaître et éviter le robot adverse. 

* **Contraintes**

Il est impossible de prévoir la trajectoire du robot adverse, ce qui complique le nombre de scénario à envisager. 

* **Dépendances**

Nécessite le test des sensors, puisque la détection passe par le bon fonctionnement du Ultra Sonic Sensor. 

* **Procédure de test**

Le robot est posé face à un adversaire, parcourant une ligne droite. LE test est considéré comme réussi si le robot est capable de percevoir la distance à l'obstacle (robot adverse) diminuer plus rapidement que prévu, et ainsi réussir à l'éviter.

***

### g. Accélération

* **Identification**

Accélération

* **Description**

Test d'une accélération progressive du robot, lui permettant d'atteindre une vitesse de croisière nous semblant suffisament rapide sans provoquer de problème lors de l'exécution du programme.

* **Contraintes**

Nécessite de tester préalablement la vitesse maximale que le robot peut atteindre. 

* **Dépendances**

Le test de Se déplacer est nécessaire, ainsi que celui des Sensors afin de prévenir d'une colision. 

* **Procédure de test**

On demande au robot d'effectuer des traversés à plusieurs reprises, ainsi que certains manoeuvres simples, en modifiant les valeurs d'accélération jusqu'à obtenir une vitesse raisonablement élevé et fonctionnelle.

***

### h. Homologation - Déplacement jusqu'à la zone adverse

* **Identification**

Déplacement jusqu'à la zone adverse

* **Description**

Permet de vérifier que le robot est capable de se déplacer de son point de départ à la zone d'en-but adverse.
Le robot est mis en condition dans l'arène prévue pour la compétition.
On observera le comportement du robot lors de l'exécution du programme et sa capacité à accomplir sa traversée. 

* **Contraintes**

Le robot constitue une variable lors de l'exécution de ce test. En effet, les deux roues ne tournent pas à la même vitesse/puissance, ce qui peut dévier la trajectoire du robot. Une fois cette variable prise en compte, il est toutefois possible de rectifier cette variation. 

* **Dépendances**

Nécessite le bon fonctionnement de Se déplacer, ainsi que des Sensors.

* **Procédure de test**

Le robot est placé sur l’un des points de départ du terrain. Le programme lui est ensuite transmis, et nous considérons le test réussi lorsqu’il s’arrête dans l’en-but adverse, avant de percuter le mur.

***

### i. Homologation - Aller marquer 

* **Identification**

Aller marquer

* **Description**

Le robot doit être capable d'attraper un palet en face de lui, afin d'aller marquer dans l'en-but adverse. 
Le robot est mis en condition dans l'arène prévue pour la compétition.
Le test est réussi si le robot arrive à marquer.

* **Contraintes**

Afin d'être efficace, il est nécessaire de faire appel à du multitasking, afin de permettre au robot d'ouvrir et de fermer ses pinces tout en continuant à se déplacer jusqu'à l'en-but adverse, pour gagner en rapidité. 

* **Dépendances**

Nécessite le bon fonctionnement de Se déplacer, des capteurs (afin de savoir quand fermer ses pinces, mais aussi repérer l'en-but grâce à la ligne blanche) et d'ouvrir/Fermer pinces.

* **Procédure de test**

Le robot est placé en face du palet cible, dans l'en-but de son camp. Il doit ensuite être capable de récupérer le palet en face de lui, et d'aller marquer.



## 3. Description des tests d'intégration

Nous ne sommes pas en mesure de réaliser et de proposer de test d'intégration dans la mesure où nous apprenons la pertinence de ces tests en fin de projet.

## 4. Description des tests unitaires 

Les tests unitaires concernant les tests des classes, fonctions et méthodes au fur et à mesure de la programmation du code, cela ne serait plus utile/réalisable d'en réaliser au moment où nous apprenons leur pertinence. 



