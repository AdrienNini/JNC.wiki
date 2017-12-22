# Composition du groupe

* Xavier De Beck ([zarrlock](https://github.com/zarrlock))
* Adrien Nini Pereira ([AdrienNini](https://github.com/AdrienNini))

# Cahier des charges

* ~~Calcul d'addresses Ipv4~~ ✔️ 
* ~~Calcul de masque de sous-réseau~~ ✔️ 
* ~~Collection (ArrayList) de sous-réseaux~~ ✔️ 
* ~~Structure MVC~~ ✔️ 
* ~~Simulateur d'ISP~~ ️️✔️
* ~~Connection Socket entre programme client et l'ISP~~ ✔️
* ~~Interface console~~ ✔️ 
* ~~Interface Graphique~~ ✔️

## But du projet
L’application permettra de générer un tableau d’adressage  IP sur base d’une adresse IP et un masque fourni par un FAI. Une requête sera envoyée à un FAI (logiciel de simulation) qui attribuera une adresse disponible sur base sur la taille du réseau de l’entreprise. 

Le client pourra générer une configuration de sous-réseaux via une interface graphique ou une interface console. Il pourra alors exporter le tableau d’adressage à un format CSV et donc l’importer dans n’importe quel autre logiciel supportant le format (Excel, LibreOffice, …).  

## Diagramme uml
![uml diagram](https://github.com/AdrienNini/JNC/blob/master/uml/Main.png)
[Graphique uml](https://github.com/AdrienNini/JNC/wiki/UML-Diagram)

# How to

## Installation

Rendez-vous sur [la page des releases](https://github.com/AdrienNini/JNC/releases), sélectionnez la plus récente et télécharger tout les fichers .Jar (ISP.jar & JNC.jar).

## Utilisation

Commencez par démarrer le serveur ISP en tapant la commande suivante dans le dossier où se trouve le fichier .jar: `java -jar ISP.jar`
Ensuite démarrez le client en tapant la commande `java -jar JNC.jar` ou en double-clickant sur l'icone.
