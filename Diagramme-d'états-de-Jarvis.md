# Sommaire
* [Légende](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#l%C3%A9gende-)
  * [Les transitions](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#les-transitions-)
  * [Les états](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#les-%C3%A9tats)
* [Liste détaillée des fonctionnalités](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#liste-d%C3%A9taill%C3%A9e-des-fonctionnalit%C3%A9s1ere-version)
  * [Gestion des erreurs](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#gestion-des-erreurs-)
  * [IA](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#ia-)
  * [Déplacement](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#d%C3%A9placement)
  * [Repérage](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#rep%C3%A9rage-)
  * [Recherche](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/_edit#recherche-)


<img src="https://i.ibb.co/5WWBVZk/unknown.png" width="800">

## Légende :

### **Les transitions :**
* a : méthode automatique pour marquer le premier en fonction de la position de départ des deux robots
* b : méthode automatique pour marquer le second en fonction de la position de départ des deux robots
* c : Méthode renvoyant vers l’état recherche du palet le plus proche 
	cBis/cTiers: Variation de la méthode de recherche
* d : Identification de l’objet le plus proche
* e :  Attraper le palet repéré
* f :  Méthode pour aller marquer un but 

### **Les états:**
* Départ : Jarvis est sur la ligne de départ, connaît sa position et celle de son adversaire.
* 1er but : Jarvis a marqué son premier but et se trouve sur la ligne d’en-but : il connaît sa position.
* 2e but :  Jarvis a marqué son deuxième but et se trouve sur la ligne d’en-but : il connaît sa position.
* Rech : Jarvis essaie de déterminer sa position relativement à l’objet le plus proche 
* PT : Jarvis a repéré un  palet et connaît sa position relative à lui.
* NPT : L’objet repéré par Jarvis n’est pas un palet.
* palet : Jarvis tient un palet dans ses pinces
* no pale: Jarvis ne tient de palet dans ses pinces alors qu’il devrait en tenir un.
* But : Jarvis vient de marquer un but différent des deux premiers buts. Il connaît sa position sur le terrain.


## Liste détaillée des fonctionnalités(1ere version)

### **Gestion des erreurs :**
* Dépassement de la distance prévue
* erreur positionnelle/déviation
* collision


### **IA :**
_Avoir conscience de son environnement _
> * Connaître la taille du terrain
> *Connaître la position de départ de l’adversaire
> * Connaître sa propre position de départ
> * Avoir une estimation des palets restants
> * Se souvenir des palets déjà pris 

_Avoir conscience de sa position_
> * Connaître sa position de départ
> * La mettre à jour en permanence avec déplacement 
> * Vérifier sa position par rapport à des repères fixe(mur lignes de couleurs)

_Être autonome_
> * Calculer sa stratégie optimale de déplacement
> * Avoir un historique de ce qui a déjà été fait
 
_Reconnaître un palet_
* Utiliser les données du capteur “toucher”
* Différencier un autre robot

_Premier palet :_ comportement déterministe

### **Déplacement :**
* Tourner (degré) 
* Avancer droit 
* D’une certaine distance
* Reculer
* S'arrêter à une certaine distance d’un objet
* S'arrêter à une certaine du robot adverse
* Gestion de la pince
* Fermer pour prendre un palet
* Ouvrir le reste du temps

### **Repérage :**
* Déterminer la position actuelle
* Déterminer la direction de la cage adverse (comme le prof disait de tourner à 90 face à un mur pour trouver le mur a coté de nous etc)
* Trouver l’objet le plus proche

### **Recherche :**
* Utilisation des lignes
* Reconnaissance couleur
* Cartographie du terrain
* Stratégies
* Multithreading/processus simultané 