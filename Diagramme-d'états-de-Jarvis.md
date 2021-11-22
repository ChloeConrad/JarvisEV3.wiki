# Sommaire
* [Diagramme](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d%27%C3%A9tats-de-Jarvis/#diagramme-)
* [Légende](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#l%C3%A9gende-)
  * [Les transitions](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#les-transitions-)
  * [Les états](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#les-%C3%A9tats)
* [Liste détaillée des fonctionnalités](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#liste-d%C3%A9taill%C3%A9e-des-fonctionnalit%C3%A9s)
  * [Fonctionnalités de bas niveau :](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#fonctionnalit%C3%A9s-de-bas-niveau-)
    * [Fonctions relatives aux déplacements](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#fonctions-relatives-aux-d%C3%A9placements-)
    * [Fonctions relatives aux capteurs](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#fonctions-relatives-aux-capteurs-)
    * [Fonctions relatives à la pince](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#fonctions-relatives-%C3%A0-la-pince-)
  * [Fonctionnalités de haut niveau](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#fonctionnalit%C3%A9s-de-haut-niveau-combinaison-de-fonctionnalit%C3%A9s-de-bas-niveau-)
  * [Gestion des erreurs :](https://github.com/ChloeConrad/JarvisEV3/wiki/Diagramme-d'%C3%A9tats-de-Jarvis#gestion-des-erreurs-)

## Diagramme :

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


## Liste détaillée des fonctionnalités

### Fonctionnalités de bas niveau : 

#### _**Fonctions relatives aux déplacements :**_
> * Avancer droit sur une certaine distance donnée
> * Avancer droit jusqu’à l’activation de son capteur sensoriel ou jusqu’à la détection d’un mur par son capteur ultrason
> * Avancer suivant une trajectoire courbée
> * Pivoter d’un certain angle donné

#### _**Fonctions relatives aux capteurs :**_
> * Récupérer les différentes informations données par ses capteurs
> * Récupérer les différentes informations données par les boutons de la brique

#### _**Fonctions relatives à la pince :**_
> * Ouvrir la pince
> * Fermer la pince

### Fonctionnalités de haut niveau (combinaison de fonctionnalités de bas niveau) : 
> * Marquer le premier et le deuxième but de façon automatique. La stratégie utilisée pour marquer ces buts changera en fonction de la position de départ de Jarvis ainsi que la position du robot adverse.
> * Savoir se repérer sur le terrain en déterminant la position des quatre murs et en utilisant les données de la boussole 
> * Savoir déterminer la nature (mur, palet ou adversaire) d’un objet détecté par le capteur ultrason
> * Si Jarvis repère un palet, pouvoir aller le récupérer et l’emmener dans le bon en-but 
> * Fermer la pince lorsque Jarvis récupère un palet
> * Éviter toutes sortes de collision avec un mur, l’adversaire ou un palet non détecté au préalable 

### Gestion des erreurs : 
> * Si désorientation sur le terrain, pouvoir se repérer une nouvelle fois.
> * Si perte d’un palet qui était censé avoir été récupéré ou repéré, être capable de le retrouver, d’aller le chercher et de l’emmener dans l’en-but.
> * Si blocage de Jarvis suite à une collision, être capable de se débloquer et de se repérer à nouveau sur le terrain.


