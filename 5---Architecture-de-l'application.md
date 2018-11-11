# Architecture projet

## Structure des dossiers

![](https://github.com/traderbook/docs/blob/master/images/Architecture%20dossier%20projet.png)

La racine du projet doit compter 4 dossiers majeurs (qui seront des modules Gradle) : 

### Api (nommé de la façon suivante : api)

L'Api permet d'avoir une connexion entre l'application (App) et les différents éléments qui la compose. 

### App(nommé de la façon suivante : app)

Correspond à l'application en elle même avec toutes les fonctionnalités.

### Connectors (nommé de la façon suivante : connectors)

Les connecteurs permettent à l'application de se connecter avec un broker. Un connecteur correspond à un broker.

### Plugins (nommé de la façon suivante : plugins) (en brouillon)

Les plugins sont des fonctionnalités qui peuvent être ajoutées à l'application.

## Sous-modules git

Le repository [traderbook/trading-plateformes](https://github.com/traderbook/trading-platform) est le repository de base.

Afin que l'application soit le plus flexible possible, il sera nécessaire de créer des sous-modules git qui seront pour les officiels déposés sur le repository [Traderbook](https://github.com/traderbook).

La base applicative embarquera par défaut quelques sous modules git pour sont bon fonctionnement pour le développement. Notamment pour les modules suivant : 

* Les connecteurs
* Les plugins

## Gradle

La gestion des build seront gérés avec Gralde et le projet sera constitué de différents modules.

# Architecture applicative

![](https://github.com/traderbook/docs/blob/master/images/diagrammes/Architecture%20application.png)

Nous retrouverons plusieurs couches dans la structure de l'application et de la transmission des données.

## View

Cette couche est la partie utilisateur. Il doit y avoir qu'un contrôle sommaire des données issues des formulaires (Affichage des champs requis...).

Le Framework sera basé sur [Tornadofx](https://github.com/traderbook/trading-platform/wiki/Choix-technologiques#tornadofx).

## Controller

Cette couche applicative devra contrôler que les données issues du formulaire sont bien complètes. Cette couche permet aussi de catcher les exceptions techniques et de les transformer en erreur interprétable par un utilisateur.

## Service

Cette couche permet de contrôler les données techniques issues du contrôleur. Cette couche permet aussi de traiter la logique métier de l'application.

## Model

Cette couche permet de structurer les données de l'application pour les stocker en base de données.

Les modèles seront créés avec [Exposed](https://github.com/traderbook/trading-platform/wiki/Choix-technologiques#jetbrains-exposed)

## DB

La base de données qui sera utiliser une base de données type : SQLite.

## Connector

Au même niveau que le module, il est possible de trouver un élément connector qui permettra la gestion et l'utilisation des connexion avec les brokers.

## Plugin

Au même niveau que le module, il est possible de trouver un élément plugin qui permettra la gestion et l'utilisation des plugins.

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

## Structuration des connecteurs

Afin d'être compatible avec l'application les connecteurs doivent avoir une interface commune.

![](https://github.com/traderbook/docs/blob/master/images/diagrammes/Connector%20diagram%20class.png)

Une interface `IConnector` devra être créé avec un certain nombre de méthodes : 

* `connection(...)`
* `start()`
* `stop()`

### La méthode `connection(...)`

Cette méthode permet d'initialiser les paramètres de connexion (login, mot de passe...). Cette méthode fait office de constructeur où différents éléments spécifiques au paramétrage d'un connecteur peuvent se faire.

### La méthode `start()`

Cette méthode permet d'initialiser les paramètres afin d'ouvrir une session de connexion vers l'API.

### La méthode `stop()`

## Interface `IConnectorObserver`

Cette méthode à pour objectif de stopper la session ouverte avec l'API.

Un interface `IConnectorObserver` devra être aussi implémenter du coté application et connecteur. Cette interface devra posséder la méthode suivante : 

* `update(...)`

Cette méthode permet de transmettre 2 informations à la classe qui est observatrice : 

* Un message de type Messages enum
* Un objet non défini dans son type

## Les type de messages envoyés par un connecteur à l'application

Une énumération de message sera créé dans l'API afin que les informations soient transmises du le connecteur vers l'application. Voici les types de messages : 

* `SUCCESS_LOGIN` : Lorsque la connexion est un succès.
* `LOGOUT_FAILURE` : Lorsque le connecteur n'a pas pu être effectué (cela ne devrait en théorie pas arrivé).
* `BAD_CREDENTIALS` : Lorsque les identifiants envoyé au connecteurs sont erronés.
* `INSTRUMENTS_UPDATED` : Lorsque les cotations d'un instrument ou plusieurs instruments ont été mis à jour.
* `BROKER_MAINTENANCE_MODE` : Il est possible que le broker soit en maintenant.

## Chargement des connecteurs

Les connecteurs doivent pouvoir être chargés de façon dynamique. Un système de plugin doit être mis en place pour charger les connecteurs qui seront développés indépendamment de la plate-forme de trading.

## Caractéristiques d'un connecteur

Chaque connecteur spécifique devra avoir une propriété (ex : `instrumentMap`) permettant d'accéder une devise ou produit financier peuvent être différent d'un broker à l'autre. Et il faut pouvoir les sélectionner de façon générique.

C'est au connecteur de s'adapter à l'application de trading

Par exemple : Lmax Exchange, le nom `EURUSD` est associé au code `4001`. La plate-forme de trading doit pouvoir sélectionner un instrument par le nom générique. 

## 