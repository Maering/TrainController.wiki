# Journal de bord
> Ce document regroupe succinctement les étapes du développement de l'application.

## Phase 0
* Rédaction du cahier des charges
* État de l'art
    * JMRI
    * Divers
* Recherche et documentation
    * Intellibox Uhlenbrock
    * Protocole de communication (p50 et p50x)
    * Utilisation d'un port série en C#

## Phase 1
- Création du projet en C#
    * Mise en place de la structure
- Portage du projet en python depuis C#
    * Raison : projet doit être déployable sur Linux or .NET Core ne supporte pas le port série

## Phase 2
* Problèmes rencontrés pour obtenir un port série fonctionnel sous Windows
    * Pas de driver sous Windows
* Installation de Debian sur un Raspberry pi3
    * Perte de temps lors de l'installation de Debian sans interface graphique
    * Perte de temps avec la reconfiguration de python (passage de 2 à 3.7)

## Phase 3
- Transmission de données sur le port com et écriture dans un fichier
- Recherche de logiciel permettant d'ouvrir une session sur un port série
    * Essaie de **screen**
    * Utilisation de **minicom** (configuration)
- Développement de l'application python
- Problèmes d'encodage des données lors du passage au port série
- Passage de commande en _P50Xa_ via le port série et le **minicom** fonctionnel

## Phase 4
* Création d'un site web
    * Chaque utilisateur possède ses propres trains
    * L'utilisateur peut sauvegarder des trains et les modifier
    * L'utilisateur peut consulter toutes les commandes existantes et supportées

### Todo
* Création du panel de gestion des trains en direct
    * Affichage de tous les trains (icone verte/rouge si actuellement commandé)
    * Altération des trains en marche
* Inclusion du code python de gestion des trains au site web
* Modification des commandes en _P50Xa_ depuis _P50Xb_
    * la conversion semble mal s'effectuer lors du transit sur le RS232
* Validation du fonctionnement du site web
* Écriture du rapport
* Écriture du poster
* Écriture de la présentation

### NiceToHave 
* Découverte des trains en temps réel
    * Affichage des trains connus, non connectés et non commandés
    * Affichage des trains connus, connectés et non commandés
    * Altération des trains en marche
* Contrôle des aiguillages
