# L'API python

TrainController utilise une API écrite en python pour la partie back-end permettant de communiquer avec l'Intellibox et relier les ordres. Cette partie utilise notamment [_pySerial_](https://pythonhosted.org/pyserial/) pour le transfert des données via le port série.

La communication avec l'Intellibox Basic est basée sur le protocole P50X, notamment P50Xa documenté [ici](https://wiki.rocrail.net/doku.php?id=ib:p50x).

## Configuration

Dans le fichier **business.py** à l'intérieur du dossier **TrainControllerApp**, se trouve les classes de cette API python.

* Par défaut la configuration est la suivante
```python
    Port     : ttyUSB0
    Baudrate : 19200
    Parity   : PARITY_NONE
    Stopbits : STOPBITS_TWO
    timeout  : 0.25 # seconds
    rtscts   : False (Software control)
    dsrdtr   : True (Hardware control)
    xonxoff  : True
```

Le **Controller**, lors de son initialisation connecte le port série et envoie immédiatement la commande 'xZzA1' permettant d'activer uniquement le protocole p50 sur l'intellibox.

## Protocole
Chaque instruction doit être envoyée à la function **process(action, \*params)** du **Controller**.

Celle-ci traite les instructions suivantes
```python 
action  : [string] name of the action to perform
args    : [dictionary]<string, object> dictionary of keys and values
```

### Register
```python
what    : [train, signal, crossing]
name    : a name
address : (base10)
```

### Train
```python
lokid   : address of the train
action  : [accelerate, decelerate, stop, reverse, togglelights, togglef1, togglef2, togglef3, togglef4]
```

### List
```python
what    : [train, signal, crossing]
```

### Stop
```python
Turns off the system
```

### Go
```python
Turns on the system
```

### Help
```python
unkwown action, show help
```

### Exemple
Les lignes ci-dessous vont premièrement enregistrer un nouveau train de nom _train\_name_ avec l'adresse _train\_lokid_.\
Puis pour le même train on demande que celui-ci accélère.
```python
Controller.process('register', { what: 'train', name: train_name, address: train_lokid })
Controller.process('train', { action:'accelerate', lokid: train_lokid  })
```

