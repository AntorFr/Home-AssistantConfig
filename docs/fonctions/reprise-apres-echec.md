<!-- source: package:packages/functions/retry.yaml -->

# Reprise après échec — serrures et vannes Netatmo

## But

Garantir qu'une commande aboutisse, même si une première tentative échoue (problème de communication, état temporairement inaccessible) : **verrouillage** d'une serrure connectée, **changement de mode** et **changement de planning** des vannes Netatmo des radiateurs.

## Périmètre

La fonction couvre les **serrures connectées** de la maison, verrouillées ensemble par la routine de [départ](../routines/depart.md) et au coucher, ainsi que les **vannes Netatmo**, dont le mode est changé au départ, au retour et en absence longue (voir [chauffage](chauffage.md)), et dont le planning est changé aux transitions des jours rouges Tempo (voir [suivi de l'énergie](suivi-energie.md)).

## Règles de fonctionnement

### Réessai du verrouillage d'une serrure

<!-- source: script:lock_retry, script:lock_many_retry -->

Pour une serrure donnée, la maison répète l'opération de verrouillage tant que :

- la serrure n'est pas dans l'état **« verrouillée »**,
- **et** le nombre maximum de tentatives n'a pas été atteint.

Entre deux tentatives, elle attend que la serrure passe à l'état verrouillée, jusqu'à concurrence d'un **délai d'attente** configurable.

Valeurs par défaut :

- **délai entre deux tentatives** : 1 minute,
- **nombre maximum de tentatives** : 10.

Quand plusieurs serrures sont à verrouiller, chacune suit cette procédure, en parallèle.

### Réessai du changement de mode des vannes Netatmo

<!-- source: script:climate_preset_retry, script:climate_preset_set -->

Quand la maison demande au système Netatmo de changer de mode (planification, absence, hors gel), elle répète la demande tant que :

- le système n'est pas dans le mode demandé,
- **et** le nombre maximum de tentatives n'a pas été atteint.

Une tentative qui échoue (service en ligne Netatmo indisponible ou saturé) n'interrompt pas les réessais. Entre deux tentatives, la maison attend que le système affiche le mode demandé, jusqu'à concurrence du délai d'attente.

Valeurs par défaut :

- **délai entre deux tentatives** : 5 minutes,
- **nombre maximum de tentatives** : 12.

Une nouvelle demande de changement de mode annule les réessais encore en cours de la demande précédente : c'est toujours la dernière demande qui l'emporte.

### Réessai du changement de planning des vannes Netatmo

<!-- source: script:climate_schedule_retry, script:climate_schedule_set -->

Quand la maison demande au système Netatmo de passer sur un autre planning (« Tempo rouge » ou « Normal »), elle répète la demande tant que :

- le système n'est pas sur le planning demandé,
- **et** le nombre maximum de tentatives n'a pas été atteint.

Comme pour le changement de mode, une tentative qui échoue n'interrompt pas les réessais, et la maison attend entre deux tentatives que le système affiche le planning demandé, jusqu'à concurrence du délai d'attente.

Valeurs par défaut :

- **délai entre deux tentatives** : 5 minutes,
- **nombre maximum de tentatives** : 12.

Une nouvelle demande de changement de planning annule les réessais encore en cours de la demande précédente.

## Utilisée par

- la routine de [départ](../routines/depart.md) — verrouillage en partant,
- la routine de la [journée](../routines/journee.md#déroulé-du-coucher) — verrouillage au coucher,
- la fonction [chauffage](chauffage.md) — changement de mode des vannes Netatmo au départ, au retour, en absence longue et à la préparation du retour.
- la fonction [suivi de l'énergie](suivi-energie.md) — changement de planning des vannes Netatmo la veille, au début et à la fin d'un jour rouge Tempo.
