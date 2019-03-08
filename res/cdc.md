# Cahier des charges

>Auteur : Segan Salomon

### Objectif
L'objectif de ce projet est de pouvoir contrôler un train miniature (_Märklin_) avec l'Intellibox (_Uhlenbrock_) en utilisant une Rasberry PI comme interface de communication intermédiaire.

Le logiciel sur la Rasberry doit pouvoir répondre à des ordres simples et les transmettre à L'Intellibox qui se chargera d'envoyer l'ordre au train.

### Environnement
* Rasberry PI 3
* Intellibox d'Uhlenbrock
* Cable RS232 et adaptateur USB (prêt de la part de M.Cortinovis)
* Circuit Märklin simple

### Spécifications
* Utilisation du protocole P50X
* Contrôle de l'Intellibox
  * Go
  * Stop
* Adressage d'une locomotive
  * De 1 à 9999
* Commande d'une locomotive
  * Mise en mouvement
  * Changement de direction

### NiceToHave
* Commande supplémentaires d'une locomotive
  * Contrôle des feux
