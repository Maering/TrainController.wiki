# Rapport

## Introduction
L'objectif de ce projet est de prendre le contrôle d'un réseau miniature Märklin au travers d'une API écrite en python avec la bibliothèque pySerial.\
L'API mise à disposition fonctionne sous GNU/Linux. Le développement ainsi que le déploiement ont été réalisé sur une Raspberry Pi 3.\
Au travers de diverses commandes se reposant sur le protocole de communication P50X créé par Uhlenbrock pour l'Intellibox, il est possible d’interagir avec le matériel roulant miniature au travers de l'API python TrainController.

## Conception
La motivation première pour la réalisation de ce projet n'est autre que la possession de matériel roulant miniature.
Contrôler plus de 2 trains simultanément avec l'Intellibox est une tâche complexe, ce que l'API en python pallie.
De plus via un logiciel de la sorte il serait également possible de dessiner un tracé pour obtenir un suivi à l'écran des trains et de l'état des aiguillages ou autres dispositifs ferroviaires comme les feux.
Plusieurs applications semblables existent cependant elles ne sont ni open-source ni gratuite et bien souvent ancienne.\

La conception s'est effectuée en deux temps, le plus important était de réunir tout le nécessaire permettant de comprendre le fonctionnement de l'Intellibox et sa manière de communiquer avec le réseau ferroviaire miniature.
Puis dans un second temps de réaliser la conception de l'API python TrainController.

## Fonctionnalités
TrainController réplique les actions que l'utilisateur pourraient entreprendre en interagissant physiquement avec l'Intellibox.\
Cependant, l'avantage de TrainController est l'abstraction avec les interactions physiques permettant de gérer un nombre plus élevé de matériel simultanément et d'obtenir des informations en temps réel sur l'ensemble du réseau ferroviaire.

La mise en mouvement d'un train, le contrôle de sa direction, ses feux et autres paramètres ainsi que de l'Intellibox sont des actions disponibles dans la version actuelle de TrainController.\
Dans le futur pourraient venir s'y ajouter les fonctionnalités permettant de gérer les aiguillages et les feux directement.

![](./img/dashboard.png)

Sur le dashboard on retrouve la mise à disposition de toutes ses commandes sous la forme de multiples boutons pour chaque train présent sur le réseau et enregistré au préalable au près de l'API TrainController.
Ici on peut notamment voir un train s'appelant _Tractor_ possédant comme _lokAdress_ la valeur 24.
Sur la droite de ces informations figurent 3 boutons, le premier permet de ralentir le train, le second d'augmenter sa vitesse et le dernier d'effectuer un arrêt d'urgence.\
La vitesse d'un train est défini par des paliers, un total de 14 paliers permet une gestion fine de la vitesse.

Les boutons _Go!_ et _Stop!_ remplisse les mêmes fonctionnalités que ceux présent en haut à droite de la véritable Intellibox.

## Prise en main
Pour exploiter TrainController, soit l'API en python, il suffit de l'intégrer au projet souhaité.
En l'occurrence, dans le cadre de ce projet, un site web Django hébergé en local permettant une gestion simplifiée des commandes et du matériel miniature.\
L'API met dispose de plusieurs classes facilitant l'exploitation du réseau ferroviaire miniature.\
Afin de transmettre les ordres P50X à L'Intellibox un câble RS232 est nécessaire. Celui-ci devant relier l'Intellibox à la Raspberry Pi.

---

* SerialHandler : S'occupe de la connexion à l'Intellibox, l'envoie et la réception de données
* Controller    : Gère les ordres envoyés, les trains et tous le matériel annexe au réseau.
* Train         : Une instance par train circulant, permet de le contrôler
* P50XOrder     : Représente un ordre devant être transmis à l'Intellibox. Cette classe est héritée par plusieurs autres implémentant chacune une commande spécifique.

_Pour des informations supplémentaires voir l'annexe **API-Python**_

## Difficultés rencontrées
Les principales difficultés rencontrées se sont situées dans le domaine de l'embarqué et de la communication entre technologie récente et ancienne.\
La collecte d'informations sur le fonctionnement de l'Intellibox et des commandes s'est également montré chronophage. Notamment car Uhlenbrock ne fournit plus le manuel pour développeur pour les Intellibox d'anciennes générations ni les protocoles P50x et déclinaisons comme P50Xb ou P50Xa avec leurs documentations.

Le déploiement du site web en local s'est révélé trop complexe pour un projet ne portant pas cette technologie d'interaction, cette solution a donc été abandonné au profit d'un site fonctionnant en _Debug_ afin de ne pas avoir recours à _Nginx_ et aux problèmes liés aux fichiers "static".

## Conclusion
TrainController est prêt à l'utilisation cependant pour des raisons obscures les ordres ne transitent pas jusqu'à l'Intellibox malgré que _pySerial_ retourne un nombre valide de byte écrits sur le port série câblé à celle-ci.
Le site web est également fonctionnel et le dashboard permettrait de contrôler les trains présents sur le réseau si le transit des données était fonctionnel.