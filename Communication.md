# Communication front-end <-> back-end
Cette partie s'est montrée chronophage à réaliser afin d'obtenir une cohérence des données.\
_NB : Il n'existe à l'heure actuelle pas de vérification sur la véracité de l'état d'un train d'une façade à l'autre._

Lorsque sur le **panneau de contrôle** l'utilisateur altère un train, il agit en réalité sur une façade JavaScript répliquant l'API Python afin d'effectuer des appels _Fetch_ avec des _Promesses_. 

## Transit des données
Le controller s'occupe ensuite d'envoyer une requête Fetch à _views.py_ qui effectue une validation sur les données. Si celles-ci sont conformes alors les données encapsulées dans le JSON sont relayées à l'API python.\
Une fois la commande traitée, validée et transmise à L'intellibox. La réponse est retournée et stockée dans une variable afin d'être affichée dans l'écran de sortie.

> à l'heure actuelle, l'Intellibox ne retourne rien et de ce fait, l'écran de sortie sera toujours vide.