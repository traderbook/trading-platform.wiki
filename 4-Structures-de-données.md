# Gestion des données

Les données devront être stockées sur le poste utilisateur. Les données seront stockées dans le dossier utilisateur sous le nom de dossier suivant : `./traderbook`

Il est préconisé d'utiliser un outil permettant le chiffrage des informations stockées sur le poste.

# Gestions des comptes de trading

Les informations utiles pour qu'un compte de trading soit connecté sont : 

* Un broker (un connecteur)
* Un nom d'utilisateur (le login du compte de trading)
* Un mot de passe (celui associé au login du compte de trading)
* Un type de compte (celui peut être un compte de démonstration ou un compte réel)

![Modèle de données d'un compte de trading](https://github.com/traderbook/docs/blob/master/images/models/Trading%20accounts%20model.png)

Ce modèle de donnée à besoin de 2 emuns : 

* AccountTypeEnum
   * DEMO
   * REAL 

* BrokerEnum
    * BROKER_NAME_1
    * BROKER_NAME_X

Dans le cadre de la conception de l'application, BrokerEnum permettra de choisir le connecteur lié à un broker. 

# Gestion des graphiques et instruments