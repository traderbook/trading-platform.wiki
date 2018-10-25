## Documentation

## Gestion de projet

Il est possible de suivre l'évolution du projet via l'onglet projet. Chaque projet peut contenir : 

* des notes (tâches administratives ou stratégie non liées au code de l'application)
* des issues (bugs, demandes d'évolutions...)

## Rédaction d'une issues

Une issue doit avoir un titre évocateur du sujet qu'il va traiter. Son contenu doit être rédigé de la façon suivante : 

* Un contexte (si c'est un bug)
* La demande

Aucune issue n'est traitée si elle ne fait pas partie d'un projet.

## Gestion des branches

Aucun commit ne peut être effectué sur la branche master. 

Il est possible d’effectuer des commits mineur (faute de frappe, mise en forme...) sur la branche develop.

Tous les autres commits sont effectués dans des branches distinctes et associées à une issue. Pour merger une branche dans une autre, un pull request doit être demandée.

## Rédaction d'un commit

Les commits doivent avoir un titre explicatif puis suivi d'une séparation et d'une description approfondie. Voir un exemple ci-dessous : 

![](https://github.com/traderbook/docs/blob/master/images/procedures/example-commit-log.png)

Ce qui est présenter de la façon suivante dans Github : 

![](https://github.com/traderbook/docs/blob/master/images/procedures/example-commit.png)



Un commit est systématiquement associer à une issue.

## Code et nomenclature