## Gestion des comptes de trading (cf: [Instruments & Accounts](https://github.com/traderbook/trading-platform/wiki/2---Maquettage-:-Zoning#instruments--accounts))

### Lister et ajouter des compte de trading
![](https://github.com/traderbook/docs/blob/master/images/Account%20list.png)

Un utilisateur peut accéder à  la liste des compte de trading qu'il a créé. S'il n'y a pas de compte de trading, la liste est vide et affiche un message d'information.

Le nom du compte correspond à l'ID qui est fourni par le broker.

Un bouton permet à l'utilisateur d'ouvrir une modal (une nouvelle fenêtre) avec un formulaire de création de connexion à un compte de trading.

Le compte de trading connecté est notifié d'une icone.

### Accéder au menu contextuel 

![](https://github.com/traderbook/docs/blob/master/images/Account%20contextual%20menu.png)

Quand un utilisateur fait un clique droit sur un compte de trading déjà créé, il ouvre un menu contextuel. Celui-ci donne 3 possibilités : 

* Se connecter au compte de trading
* Se déconnecter
* Supprimer le compte de trading (nécessite une confirmation) 

## Formulaire d'authentification 

![](https://github.com/traderbook/docs/blob/master/images/Form%20auth%20account.png)

Le formulaire permet à un utilisateur de créer ou modifier une connexion à un compte de trading. Les informations suivantes doivent être présentes : 

* Le header du formulaire informant de l'objectif (Formulaire de connexion)
* Le broker (pour le choix du connecteur)
* Le nom d'utilisateur
* Le mot de passe
* Le type de compte (DEMO ou REAL)
* Un bouton d'envoie

Toutes les données du formulaire sont obligatoires.

### Cas d'erreurs possibles

Un message d'erreur d'affiche en entête dans le cas suivant : 

* L'utilisateur n'a pas saisie les bons identifiants de connexion

Tous les autres cas d'erreurs seront directement affichés sur le formulaire : 

* Un champs vide

## Gestion des instruments (cf : [Instruments & Accounts](https://github.com/traderbook/trading-platform/wiki/2---Maquettage-:-Zoning#instruments--accounts))

### Lister les instruments

![](https://github.com/traderbook/docs/blob/master/images/Instruments%20List.png)

Une fois que l'utilisateur est connecté à un broker, la liste des instruments que le broker propose sont chargés automatiquement.

### Rechercher un instrument

Un utilisateur peut effectuer une recherche sur un instrument. La liste se rafraîchi en fonction des informations qui ont été saisies.

Il doit être possible de supprimer la recherche d'un coup avec un bouton pour réinitialiser la liste des instruments.

Si aucune valeur n'est trouvée, un message s'affiche (Aucun instrument) à la place de la liste. 

### ouvrir et/fermer une position

![](https://github.com/traderbook/docs/blob/master/images/Instruments%20List%20(open%20-%20close).png)

Un utilisateur doit pouvoir ouvrir ou fermer une position en cliquant droit sur un instrument financier. Cela à pour effet d'afficher un menu contextuel avec l'option de placement d'ordre et de clôture.

Il doit y avoir les solutions suivantes : 

#### Ouvrir une position

![](https://github.com/traderbook/docs/blob/master/images/Open%20orders.png)

Lorsque qu'un utilisateur clique sur "ouvrir une position" une nouvelle fenêtre s'ouvre et propose à l'utilisateur de prendre soit une position sur l'Ask, soit sur le Bid.

Il doit pouvoir sélectionner le nombre de lots qu'il souhaite place sur le marché.

Le formulaire doit prendre la place de la liste d'instrument le temps du paramétrage.

#### Position de Stoploss (SL) et TakeProfit (TP)

Au dessus du bouton d'achat (Ask), l'utilisateur peut saisir un TakeProfit ainsi qu'en dessous du bouton de vente (Bid), l'utilisateur peut saisir un Stoploss.

#### Fermer un position

En cliquant droit sur un instrument, l'utilisateur ouvre un menu contextuel lui permettant de fermer toutes les positions prises sur le marché.

#### TODO : Faire évoluer l'interface avec un mode avancé

* Permettre que les SL et TP évoluent en fonction du prix

## Gestion des graphiques  (cf : [Graphics](https://github.com/traderbook/trading-platform/wiki/2---Maquettage-:-Zoning#graphics))

La plateforme doit être en mesure de gérer des graphiques. Le plus généralement, les graphiques sont intégrés dans la plateforme, il doit aussi être possible de détacher le graphique ce qui aura pour action de créer une nouvelle fenêtre.

![](https://github.com/traderbook/docs/blob/master/images/Graphics%20in%20interface.jpg)

### Les onglets

L'utilisateur doit pouvoir naviguer entre les onglets. Chaque onglet permet la fermeture du graphique courant.

Un utilisateur doit pouvoir ordonner les graphiques dans l'ordre qui le souhaite.

Un utilisateur doit pouvoir détacher un graphique de l'interface principale

### Outils de trading (1)

Les outils de trading est une zone qui est associé à un graphique et permet, entre autres, de placer des ordres sur le produit financier du graphique, mais aussi de pouvoir zoom ainsi que de changer le type de graphique.

### Outils de trading (2)

Les outils de trading de cette zone sont des outils génériques à tous les graphique.

L'utilisateur doit pouvoir ajouter des indicateurs ou des objets en fonction de l'onglet qu'il a choisi.

### Texte infos marché

La zone "Texte infos marché" permet d'avoir les informations essentiels sur le graphique en cours : 

* Nom
* Ask
* Bid
* Spread

Ces informations évoluent en fonction de l'évolution du dernier prix émit sur le graphique.

### Zone de graphique

La zone principale est celle du graphique. C'est à cet endroit que l'on retrouvera la représentation graphique des marchés (tendances).

Deux représentations majeures devront être présentes : 

* Chandeliers
* Bâtons

La zone de graphique doit donner d'autres informations à l'utilisateur : 

* En abscisse : la ligne de temps
* En ordonnée : le prix 

## Les trading tools

### Trading tools (1)

Cette zone est directement associée au graphique et doit permettre un accès rapide à de fonctionnalités simples.  

![](https://github.com/traderbook/docs/blob/master/images/Trading%20tools%20(1).jpg)

Au centre l'utilisateur doit pouvoir placer des ordres d'achat ou de vente. Ensuite l'utilisateur doit pouvoir zoomer ou dézoomer sur un graphique.

L'utilisateur doit pouvoir changer le type de graphique. Un bouton de type toggle permettant d'intervertir entre un diagramme bâton et chandelier doit pouvoir être mis en place.

L'utilisateur doit être en mesure de changer l'unité de temps du graphique. Grâce à cette option, il doit pouvoir analyser les marchés sur différentes unités de temps.

La liste par défaut devrait être des unités standard tels que : M1, M5, M10, M15, H1, H4, D1, W1, M1.

TODO : Proposer une option d'unité de temps custom à l'utilisateur (à définir...)

### Trading tools (1)

Cette zone permet à l'utilisateur de placer des indicateurs techniques ou des objets sur les graphiques.

![](https://github.com/traderbook/docs/blob/master/images/Trading%20tools%20(2).jpg)

Les indicateurs techniques sont regroupé dans un listes déroulantes. Lorsque celui-ci clique sur un indicateur en particulier, un modal devra s'ouvrir afin de configurer les options de cet indicateur.

TODO : La liste des indicateurs par defaut et les options

Les objets les plus courant tels que trend lines, supports et résistances ou encore retracements de Fibonacci seront directement affichés sur la barre. 

D'autres objets pourront être placer dans un onglets (bouton) avec une liste déroulante.

TODO : Définir le comportement de paramétrage d'un objet.