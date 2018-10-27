# Architecture des données

![](https://github.com/traderbook/docs/blob/master/images/diagrammes/Architecture%20application.png)

# Les connecteurs

![](https://github.com/traderbook/docs/blob/master/images/diagrammes/Connectors%20stacks.png)

L'application doit être composé en 3 couches pour être souple en terme de développement et évolution : 

* Une couche applicative (les fonctionnalités de la plate-forme de trading).
* Une couche connecteur générique qui permettra de faire le lien entre la couche applicative et les connecteurs broker.
* Une couche connecteur spécifique en fonction des API brokers.

## Les connecteurs spécifiques

Ce sont des classe utilisant des API des brokers. Ils permettront la récupération des informations (Instruments, cotations...) et de placer des ordres sur les marchés.

## Le connecteur générique

Cette classe est une interface sur laquelle, un contrôleur de l'application pourra se connecter. Il devra posséder la même interface que les connecteurs spécifiques pour être utilisé.

## Diagramme de classe du système de connecteur

![](https://github.com/traderbook/docs/blob/master/images/diagrammes/Connector%20diagram%20class.png)

Que ce soit les connecteurs spécifiques ou le connecteur générique, ils devront implémenter une interface `IConnector`.

## Description des méthodes de l'interface

### La méthode `connection(...)`

Cette méthode permet d'initialiser les paramètres de connexion (login, mot de passe...). Cette méthode fait office de constructeur où différents éléments spécifiques au paramétrage d'un connecteur peuvent se faire.

### La méthode `start()`

Cette méthode permet d'initialiser les paramètres afin d'ouvrir une session de connexion vers l'API.

### La méthode `stop()`

Cette méthode à pour objectif de stopper la session ouverte avec l'API.

## La classe `Connector`

Cette classe est une interface utilisable par l'application. Nous y trouverons la propriété `connector` qui permettra de stocker l'instance du connecteur sélectionné par l'utilisateur.

## La classe `BrokerConnector`

Cette classe qui dont le nom `Broker...` n'est qu'un nom générique qui sera remplacé par le nom du broker. Par exemple `LmaxConnector`.

Chaque connecteur spécifique devront avoir une propriété `instrumentMap` car les codes permettant d'accéder une une devise ou produit financier peuvent être différent d'un broker à l'autre. Et il faut pouvoir les séletionner de façon générique.

Par exemple pour Lmax Exchange, le nom `EURUSD` devrait pouvoir être associé au code `4001`. 