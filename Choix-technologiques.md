Cette page explique les différents choix technologiques utilisé dans le cadre du développement de la plate-forme de trading.

# Framework

## Kotlin

Le programme est développé en kotlin qui est un langage orienté objet et fonctionnel. 

L'intérêt est d'utiliser les bases du langage Java dans le cadre du développement de connecteurs aux différentes API fournies par les brokers. En effet la majorité des brokers proposant une API proposent un Framework en Java.

[https://kotlinlang.org](https://kotlinlang.org)

## TornadoFx

Ce Framework est utilisé pour la partie graphique. Il permet de développer des interfaces utilisateurs simplement (par le biais de kotlin) et rapidement.

[https://tornadofx.io](https://tornadofx.io)

# Stockage des données

## Jetbrains Xodus

Ce framework permet le stockage des données dans des fichiers. Il sera utilisé pour stocker les données utilisateur dans le dossiers principal de l'utilisateur.

Un répertoire sera créer au nom de la plate-forme.

[https://jetbrains.github.io/xodus/](https://jetbrains.github.io/xodus/)