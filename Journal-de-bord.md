# Journal de bord

* Rédaction du cahier des charges
* État de l'art
    * JMRI
    * Divers
* Recherche et documentation
    * Intellibox Uhlenbrock
    * Protocole de communication (p50 et p50x)
    * Utilisation d'un port série en C#
* Création du projet en C#
* Portage du projet en python depuis C#
    * Raison : projet doit être déployable sur Linux or .NET Core ne supporte pas le port série
* Problèmes rencontrés pour obtenir un port série fonctionnel
    * Pas de driver sous Windows
    * Installation de Debian sur un Raspberry pi3
    * Perte de temps lors de l'installation de Debian sans interface graphique
    * Perte de temps avec la reconfiguration de python (passage de 2 à 3.7)
* Développement de l'application python
* Problèmes d'encodage des données lors du passage au port série
* Recherche de logiciel permettant d'ouvrir une session sur un port série
    * Essaie de **screen**
    * Utilisation de **minicom** (configuration)
* Passage de commande en _P50Xa_ via le port série et le **minicom** fonctionnel
* Création d'un site web
    * Chaque utilisateur possède ses propres trains
    * L'utilisateur peut sauvegarder des trains et les modifier
    * L'utilisateur peut consulter toutes les commandes existantes et supportées

### Todo
* Création du panel de gestion des trains en direct
    * Affichage de tous les trains (icone verte/rouge si actuellement commandé)
    * Altération des trains en marche
* Validation du fonctionnement du site web
* Modification des commandes en _P50Xa_ depuis _P50Xb_
    * la conversion semble mal s'effectuer lors du transit sur le RS232
* Écriture du rapport
* Écriture du poster
* Écriture de la présentation

### NiceToHave 
* Découverte des trains en temps réel
    * Affichage des trains connus, non connectés et non commandés
    * Affichage des trains connus, connectés et non commandés
    * Altération des trains en marche
* Contrôle des aiguillages
