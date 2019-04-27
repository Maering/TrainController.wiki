# Journal de bord
> Ce document regroupe succinctement les étapes du développement de l'application.
NB: Les heures indiquées sont approximées car celles-ci n'ont pas été relevées.

## Phase 0
> Recherche : 8h

* Rédaction du cahier des charges
* État de l'art
  * JMRI
  * Divers
* Recherche et documentation
  * Intellibox Uhlenbrock
  * Protocole de communication (p50 et p50x)
  * Utilisation d'un port série en C#
  * Formattage des données
  * Sérialisation

## Phase 1
> Travail : 6h

- Création du projet en C#
    * Mise en place de la structure
- Portage du projet en python depuis C#
    * Raison : projet doit être déployable sur Linux or .NET Core ne supporte pas le port série

## Phase 2
> Travail : 5h

* Problèmes rencontrés pour obtenir un port série fonctionnel sous Windows
  * Pas de driver sous Windows
  * Recherche de drivers et installations/configurations
  * Machine virtuelle (non fonctionnelle car la couche OS (win10) ne reconnait pas le périphérique)
* Installation de Debian sur un Raspberry pi3
  * Perte de temps lors de l'installation de Debian sans interface graphique
  * Perte de temps avec la reconfiguration de python (passage de 2 à 3.7)
    * Réinstallation et indexage de tous les paquets

## Phase 3
> Travail : 4h

* Transmission de données sur le port com et écriture dans un fichier
* Recherche de logiciel permettant d'ouvrir une session sur un port série
  * Essaie de **screen**
  * Utilisation de **minicom** (configuration)

## Phase 4
> Travail : 10h

* Développement de l'application python
* Problèmes d'encodage des données lors du passage au port série
* Passage de commande en _P50Xa_ via le port série et le **minicom** fonctionnel
* Tentative de debug de l'API en python
* L'Intellibox passe en **STOP** lorsqu'elle reçoit une commande
  * Mauvais formatage du tableau des bits transmis ?
  * Mauvaise configuration du port série ?

## Phase 5
> Travail : 4h (mise en place de l'architecture du site-web)

* Création d'un site web
  * Chaque utilisateur possède ses propres trains
  * L'utilisateur peut sauvegarder des trains et les modifier
  * L'utilisateur peut consulter toutes les commandes existantes et supportées
* Design sommaire du site

## Phase 6
> Travail : 10h

* Création du panel de gestion des trains en direct
  * Altération des trains en marche
* Mise en place d'un controller en js ainsi qu'une classe train contenant les mêmes informations que celle en python dans l'API
  * Complications lors de l'implémentations, notamment pour la cohérence des données et le formatage de celle-ci entre l'API python et le front-end en JS.
* Inclusion du code python de gestion des trains au site web
* Etablissement d'un [protocole](#) de communication avec l'API en python pour gérer les trains

## Phase 7
> Travail : 2h

* Modification des commandes en _P50Xa_ depuis _P50Xb_
* Déploiement sur le Raspberry Pi3
    * Problèmes avec Apache
    * Problèmes avec NGINX
    * Problèmes avec les fichiers static de Django
* Tests
	* N'arrive pas à lire depuis le port série
	* les ordres semblent ne pas s'envoyer

## Phase 8
> Travail : 3h

* Amélioration de l'ergonomie du dashboard
* Ajout de la fonction Stop aux trains
* Ajout du onclick pour Go et Stop (Intellibox)
* Rédaction du protocole de communication
* Rédaction de la communication inter-façade
* Ajout du retour chariot pour chaque envoie sur le port série

## Phase 8.1
> Travail : 1h30
- Validation à effectuer
    - Ne fonctionne pas
    - Le port série est bien configuré
    - Fin de ligne, timeout et break sont transmis
    - Pipeline flush après écriture
- Changer la sortie _ttyUSB0_ par un fichier quelconque impossible avec la bibliothèque pySerial

## Phase 8.2
> Travail : 3h

* Tentative de correction la communication via RS232 (2h)
    * [Problème semblable](https://stackoverflow.com/questions/20596908/serial-communication-works-in-minicom-but-not-in-python)
    * [UART](https://www.raspberrypi.org/forums/viewtopic.php?t=97499)
    * [UART](https://stackoverflow.com/questions/36551036/utf-8-problems-in-writing-a-uart-console-on-a-microcontroller)
    * [Gestion RS232](https://unix.stackexchange.com/questions/355853/find-and-kill-the-process-that-is-using-a-serial-port)
    * [pySerial](https://stackoverflow.com/questions/22275079/pyserial-write-wont-take-my-string)
    * [pySerial documentation](https://pyserial.readthedocs.io/en/latest/shortintro.html)
* Rédaction du rapport

## Phase 9 (TODO)
> Travail : ??h

* Afficher la vitesse actuelle
* Ajouter le frein d'urgence
* Validation du fonctionnement du site web
* Vidéo montrant le fonctionnement
* Écriture du rapport
* Écriture du poster
* Écriture de la présentation

### NiceToHave
* panel de gestion des trains en direct
    * Affichage de tous les trains (icone verte/rouge si actuellement commandé)
* Découverte des trains en temps réel
    * Affichage des trains connus, non connectés et non commandés
    * Affichage des trains connus, connectés et non commandés
    * Altération des trains en marche
* Contrôle des aiguillages
