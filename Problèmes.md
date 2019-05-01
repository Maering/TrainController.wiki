## Ecriture sur le port série _ttyUSB0_
Avec minicom, l'envoie de commande vers l'Intellibox s'effectue sans trop de complication.\
Cependant, avec l'API et la bibliothèque [pySerial](https://buildmedia.readthedocs.org/media/pdf/pyserial/latest/pyserial.pdf) les bytes semblent bien écris sur le port mais l'Intellibox ne réagit pas et ne répond pas sur le port série.

_This is a difficult one. No, PySerial itself does not include a logging facility, although it would be possible to create a wrapper class, which does the logging. One would have to create a new buffer for the program to read and let the logger start a new thread for asynchronous data handling. Maintaining pyserial's timeout handling and other flow control would be quite difficult._

Ici, une personne indique qu'il n'est pas possible de remplacer le port série par un simple fichier pour effectuer du debug.

[Ici](https://bugs.launchpad.net/ubuntu/+source/pyserial/+bug/543331), une issue a été ouverte concernant la communication avec le port ttyUSB0 pour la bibliothèque pySerial.