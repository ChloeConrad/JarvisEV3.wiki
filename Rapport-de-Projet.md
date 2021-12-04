# Sommaire
* [1. Introduction](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#1-introduction)
  * [a. Vue d'ensemble du projet](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#a-vue-densemble-du-projet)
  * [b. Stratégie](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#b-strat%C3%A9gie)
  * [c. Résultats du tournoi](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#c-r%C3%A9sultats-du-tournoi)
    * [Poule 1](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#poule-1---vainqueurs--groupe-3-et-groupe-8)
    * [Poule 2](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#poule-2---vainqueurs--groupe-5-et-groupe-6)
    * [Demi-Finale](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#demi-finale--vainqueurs--groupe-5-et-groupe-3)
    * [Petite Finale](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#petite-finale---vainqueur--groupe-8)
    * [Finale](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#finale---vainqueur--groupe-5)
* [2. Pour aller plus loin](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#2-pour-aller-plus-loin)
  * [a. Contraintes et difficultés rencontrées](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#a-contraintes-et-difficult%C3%A9s-rencontr%C3%A9es)
  * [b. Réflexions sur le tournoi](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#b-R%C3%A9flexions-sur-le-tournoi) 
  * [c. Retours](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet#c-Retours)


## 1. Introduction

Le rapport de projet sert à revenir sur l'ensemble de l'UE d'intelligence artificielle. Il sert du bilan sur la totalité du projet, en évoquant les stratégies adoptées, les problèmes survenues, une réflexion sur le tournoi, mais aussi sur notre ressentie vis-à-vis de cette expérience.

### a. Vue d'ensemble du projet

* **Mise en place**

La mise en place du projet s'est fait par la mise en place d'outils de communication, ainsi que des débuts de tests sur le robot. Nous nous sommes établis à en essayer d'en comprendre les fonctions de bases, ou tout du moins celles qui nous paraissaient pertinentes (nous y reviendrons par la suite).

* **Organisation**

L'organisation du groupe a, de l'avis de chacun, laissé à désirer. 
Après discussion, il aurait été préférable de passer en revue les ressources et la bibliothèque Lejos, avant de nous lancer dans le codage. 

En effet, certaines méthodes ont fini par se révéler présente dans les packages de base, nous faisant en dernier lieu perdre du temps.

***

### b. Stratégie

Plusieurs stratégies ont émergés tour à tour lors du projet. 

Très vite, la décision a été prise de concevoir un robot qui serait capable de s'orienter et de repérer les palets de façon autonome, sans se servir des lignes de couleurs présentes sur le terrain. 

Plus tard, a été ajouté à cette stratégie la méthode "premier palet", qui permettait au robot d'aller marquer son premier but de façon planifié. Elle prenait en paramètre la position du robot et celle de son adversaire, de manière à diminuer les risque de collisions. Le trajet se voulait ample pour éviter de trop bouger les autres palets présents sur le terrain.
Automatiser ce premier but permettait de gagner en rapidité, et donc de nous assurer théoriquement les 3 points associés au premier but.

Vers la mi-octobre, en ayant appris l'existence d'une caméra pouvant repérer les palets et robots, nous avons concentré une partie de nos forces dans la création d'un programme censé nous assurer un avantage certain. 

Toutefois, au vu des problèmes de connexion à la caméra, nous avons préféré miser notre stratégie finale pour le tournoi sans nous servir de cette dernière. Le code faisant appel à la caméra existe toujours cependant dans le rendu final. 

***

### c. Résultats du tournoi

#### Poule 1 - vainqueurs : Groupe 3 et Groupe 8

![](https://i.ibb.co/M6TFQkH/Poule-1.png)

#### Poule 2 - vainqueurs : Groupe 5 et Groupe 6

![](https://i.ibb.co/bB2QWCm/Poule-2.png)

#### Demi-Finale -Vainqueurs : Groupe 5 et Groupe 3

![](https://i.ibb.co/b363Grw/demi-finale.png)

#### Petite Finale - Vainqueur : Groupe 8

![](https://i.ibb.co/wNYSfT5/Petite-Finale.png)

#### Finale - Vainqueur : Groupe 5

![](https://i.ibb.co/LknCtz6/Finale.png)


## 2. Pour aller plus loin

### a. Contraintes et difficultés rencontrées

Une difficulté matérielle a été soulevée a de nombreuses reprises. Le robot avait parfois du mal à démarrer, s'éteindre, et nous avons été forcés de le rebooter à de nombreuses reprises. 
Certaines pièces ont aussi dû être remplacées, comme la brique EV3. 

Nous avons appris à faire avec ces petits inconvénients (apprenant à couper un programme depuis l'ordinateur, à remettre l'ouverture des pinces manuellement...).
De plus, le capteur couleur de notre robot de fonctionner pas, ce qui nous a obligé à contourner le problème (impossibilité de détecter la ligne blanche de l'en but).

***

### b. réflexions sur le tournoi

> * Notre Classement Final : 6ème   -   nbr de points totaux : 9

* **Préparation et déroulé du tournoi**

L'arbre du tournoi était le suivant :

<img src="https://i.ibb.co/m0GXpMW/Poules-Mieux.png" width="500">

La première manche du tournoi s'est déroulé de manière correcte : notre robot a été capable de deux palets durant le temps impartit, nous octroyant 4 points, malgré une défaite face à l'équipe 5.

Toutefois, durant le laps de temps avec le deuxième match, une erreur de manipulation à conduit au débranchement du capteur du moteur des pinces de notre robot. Le problème ne fut résolu qu'après le deuxième match, ce qui nous conduit à ne marquer aucun point.

Notre troisième et dernier match fut le plus performant, le robot parvenant à marquer deux palets, dont le premier de la partie, nous octroyant 5 points et notre première victoire.

* **Réflexions sur le classement**

Nous ne sommes malheureusement pas parvenu à sortir de notre poule, mais notre moyenne de 4 à 5 points marqués par match nous ont un peu rassuré quant à l'efficacité de notre programme. Au regard du comportement des robots adversaire, il aurait semblé judicieux de coder en dur plus que la récupération du premier palet, afin de nous assurer un maximum de points.

***

### c. retours

Le projet donné dans le cadre de ce cours nous a permis de nous familiariser avec les bases de l'intelligence artificielle. Le bilan reste positif, et nous avons été capables de tirer des leçons des difficultés rencontrées. 
