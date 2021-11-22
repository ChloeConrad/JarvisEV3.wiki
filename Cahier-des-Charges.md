# Sommaire
* [1. Introduction](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#1introduction)
  * [a. Contexte](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#a-contexte-)
  * [b. Historique](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#b-historique-)
* [2. Description de la demande](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#2-description-de-la-demande)
  * [a. Les objectifs](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#a-les-objectifs-)
  * [b. Produit du projet](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#b-produit-du-projet-)
  * [c. Les fonctions du produit](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#c-les-fonctions-du-produit-)
* [3. Contraintes](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#3-contraintes)
  * [a. Contraintes de délais](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#a-contraintes-de-d%C3%A9lais-)
  * [b. Contraintes matérielles](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#b-contraintes-mat%C3%A9rielles-)
  * [c. Autres contraintes](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#c-autres-contraintes-)
* [4. Déroulement du projet](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#4-d%C3%A9roulement-du-projet)
  * [a. Planification](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#a-planification)
  * [b. Ressources](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#b-ressources)
  * [c. Organisation](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges#c-organisation)

## 1. Introduction

Ce cahier des charges rassemble les obligations, éléments nécessaires et principales contraintes pour réaliser notre projet.

### a. Contexte :

Ce projet s’inscrit dans le cadre de l’introduction à l'intelligence artificielle qui est l'UE d'approfondissement en informatique au sein du semestre 5 de la licence MIASHS à l’UGA. Ce projet vise à familiariser les étudiants à certains enjeux de l’intelligence artificielle embarquée. Ce domaine étant à la frontière entre les mathématiques, l’informatique et les sciences cognitives, il est d’un intérêt particulier pour notre profil universitaire. 
La finalité de cette UE est la mise en compétition des programmes embarqués dans un concours entre étudiants.

### b. Historique : 

Cette compétition initialement créée par les professeurs Pellier et Janizsek pour leurs étudiants de licence MIA à l’université Paris Descartes en 2011/2012 a persisté et évolué pour en arriver à cette édition 2021/2022 à L’UGA.
Concernant les étudiants, il s’agit pour la majorité d’entre eux de leur premier contact avec des notions d’intelligence artificielle et de robotique. Le prérequis est une maîtrise de la programmation orientée objet en langage Java. 

## 2. Description de la demande 

### a. Les objectifs : 

L’objectif de ce projet est de développer un programme embarqué, dans un robot standardisé, capable de trouver en autonomie des palets sur un terrain de jeu imposé et de les emporter dans sa zone d'en-but attribuée. Celui ci se devra de respecter un certain nombre de contraintes stipulé au sein du règlement du tournoi (cf. autres contraintes ci-dessous). 

### b. Produit du projet : 

Ainsi, nous devons livrer le code source commenté du programme accompagné de différents livrables écrits :
> * [Cahier des charges](https://github.com/ChloeConrad/JarvisEV3/wiki/Cahier-des-Charges/)
> * [Diagramme d'état](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis)
> * [Plan de tests](https://github.com/ChloeConrad/JarvisEV3/wiki/Plan-de-tests) 
> * [Documentation Interne](https://github.com/ChloeConrad/JarvisEV3/wiki/Documentation-interne-(**Page-en-construction,-revenez-plus-tard-**)) 
> * [Rapport Final](https://github.com/ChloeConrad/JarvisEV3/wiki/Rapport-de-Projet)
> * [Echeancier et Diagramme de Gantt](https://github.com/ChloeConrad/JarvisEV3/wiki/%C3%89ch%C3%A9ancier-et-Diagramme-de-Gantt)

La plateforme de rendu utilisée sera GitHub.

### c. Les fonctions du produit : 

Le produit devra pouvoir de manière autonome réaliser les fonctions suivantes tout gérant de possibles erreurs : 
> * Repérer un palet
> * récupérer un palet
> * le déposer dans le bon en-but
> * éviter toute forme de collision (mur, robot adverse)
Vous pourrez retrouver les fonctionnalités plus détaillées sur le diagramme d’états de [Jarvis](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis)

## 3. Contraintes 

### a. Contraintes de délais : 

En plus de la stratégie à établir et coder avant le tournoi, plusieurs documents sont à rendre sur le Wiki de notre GitHub aux dates indiquées ci-dessous :
> * Semaine 3 : Cahier des charges
> * Semaine 5 : plan de développement/diagrammme d'état
> * Semaine 10 : plan de tests
> * Semaine 11 : Code source et documentation interne
> * Semaine 12 : rapport final

La compétition aura quant à elle lieu la dernière séance, avec possibilité de décaler cette dernière d’une semaine afin de peaufiner notre code.

### b. Contraintes matérielles : 

La forme du robot et ses composants nous sont imposés d’office. Nous devrons également prendre en main Git afin d’être plus performant dans notre travail, mais également de répondre aux exigences concernant le rendu des documents sur le wiki de notre Git.
De plus, le programme conçu pour la compétition devra être embarqué sur le robot qui devra être autonome, et non contrôlé à distance.

### c. Autres contraintes : 

De plus, ce projet devra être réalisé en groupe de 4 à 6 étudiants. De ce fait, une méthodologie de gestion de projet devra être mise en place.
La stratégie de notre robot devra prendre en compte les contraintes stipulées dans le règlement du tournoi que vous trouverez ici : (hyperlien vers la page règlement du tournoi)
Les documents demandés seront soumis à certaines contraintes de formes et de contenus.

## 4. Déroulement du projet

### a. Planification

Le projet a commencé le lundi 6 septembre et doit être terminé 11 semaines plus tard pour la compétition. Vous trouverez le détail du plan de développement sur la page de l’échéancier.(lien hyperlien)

### b. Ressources

Les quatre étudiants en charge du développement du projet auront à leur disposition des cours d’introduction à l'intelligence artificielle dispensés par Damien Pellier. Ils ont également accès aux locaux du FabLab sur réservation en plus des quatre heures mandataires hebdomadaires. De plus, ils ont également la possibilité de faire des recherches à la bibliothèque universitaire ou sur internet afin de parfaire leurs connaissances. 

En termes de matériel, les étudiants disposent d’un robot LEGO© Mindstorms EV3. Ce robot est déjà monté, et la façon dont il a été assemblé ne peut pas être modifiée (les éléments mécaniques sont deux roues et une pince). Il a été créé à partir du MINDSTORMS EV3 Core Set (45544).

Le robot préassemblé est composé de ces éléments  :
> * un capteur tactile, sans mesure d’intensité de pression
> * un capteur à ultrasons, avec une portée théorique de 2,5m
> * un capteur de couleurs et de lumières, différenciant 8 couleurs
> * Deux moteurs faisant tourner les deux roues 
> * Un petit moteur permettant d’ouvrir et fermer la pince.

Tous ces éléments sont mis en relation à l’aide d’une brique programmable de dimensions  112 × 72 × 40 mm. Elle est équipée de :

> * un microprocesseur 32 bits ARM7 d’ATMEL, 
> * une fonction bluetooth, 
> * un port usb 2.0, dans lequel est branché une clef wifi,
> * 4 ports pour les capteurs, nommés 1-4,
> * 3 ports pour les moteurs, A,B,C,
> * un écran à cristaux liquides 100 × 64 pixels,
> * un haut-parleur
et est alimentée par une batterie rechargeable de 9V.

Une documentation complète est disponible [ici](https://web.suffieldacademy.org/cs/lejos_ev3_api/), expliquant quelles librairies utiliser afin de programmer ce robot. Des ressources liées à la programmation java en général sont disponibles en ligne. 


### c. Organisation

Les quatres étudiants en charge sont Cheriti Yazid, Conrad Chloé, Pavlov Matvei et Szabo Rebecca. Ils sont supervisés par Damien Pellier.





