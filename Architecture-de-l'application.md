# Les connecteurs

![](https://github.com/traderbook/docs/blob/master/images/diagrammes/Connectors%20stacks.png)

L'application doit être composé en 3 couches pour être souple en terme de développement et évolution : 

* Une couche applicative (les fonctionnalités de la plate-forme de trading).
* Une couche connecteur générique qui permettra de faire le lien entre la couche applicative et les connecteurs broker.
* Une couche connecteur spécifique en fonction des API brokers.