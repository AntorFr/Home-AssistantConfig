<!-- source: package:packages/functions/energy_monitor.yaml, package:packages/functions/solarflow_back_to_80.yaml -->

# Suivi de l'énergie

## But

Mesurer la **consommation cumulée d'énergie** d'un certain nombre de **prises pilotées** de la maison, et **adapter le fonctionnement** de la maison aux **jours rouges Tempo** (basculement de mode du chauffage, de l'eau chaude, des batteries de stockage, et coupure des appareils non essentiels en heure pleine). En dehors des jours rouges, la **batterie photovoltaïque** est ramenée à **80 %** quand elle dépasse ce niveau.

## Périmètre

- mesure d'énergie pour un ensemble de prises individuelles (ordinateurs du bureau, télévision du salon, mezzanine, prises diverses du bureau, prise du bureau dans la chambre d'Émilie, etc.),
- orchestration automatique des équipements lors des transitions liées au tarif **Tempo Rouge**,
- retour à 80 % de la batterie photovoltaïque en dehors des jours rouges.

## Règles de fonctionnement

### Mesure d'énergie par prise

<!-- source: sensor:energy_bureau_prise_pc_1_power, sensor:energy_bureau_prise_pc_2_power, sensor:energy_bureau_prise_pc_3_power, sensor:energy_salon_prise_tv_power, sensor:energy_bureau_prise_1_power, sensor:energy_bureau_prise_routeur_power, sensor:energy_chambre_emilie_prise_bureau_power, sensor:energy_mezzanine_prise_1_power -->

Pour chaque prise pilotée surveillée, la maison **intègre dans le temps** la puissance instantanée mesurée pour produire une **consommation cumulée**, exprimée en kilowattheures.

Les prises actuellement suivies couvrent : trois prises d'ordinateurs et une prise « routeur » dans le bureau, la prise du téléviseur du salon, la prise du bureau dans la chambre d'Émilie, et une prise dans la mezzanine.

### Orchestration automatique aux transitions Tempo Rouge

<!-- source: automation:energie_change_tarif -->

L'orchestration automatique se déclenche sur les **changements de période tarifaire** (HP / HC), confirmés pendant 10 secondes pour ignorer les bascules brèves. Trois cas distincts sont traités :

#### Préparation de la veille (passage en heures creuses la veille d'un jour rouge)

<!-- source: script:energy_tempo_red_before, script:climate_schedule_retry, script:heating_house_thermostat_home, script:heating_backup_heater_set -->

Quand la maison passe en **heures creuses** **et** que la couleur Tempo du **lendemain** est **rouge**, la maison se prépare :

- notification **« Tempo rouge Preparation »** sur le téléphone de Sébastien,
- **réalimentation** de toutes les prises portant l'étiquette « à allumer par défaut »,
- réglage des **batteries de stockage** :
    - capacité **maximale** ramenée à **100 %**, **minimale** à **10 %**,
    - **limite d'entrée** réglée à **900 W**,
- réglage de la **batterie photovoltaïque** :
    - capacité maximale à **100 %**,
    - **limite d'entrée** à **600 W**,
    - **mode de fonctionnement AC** : entrée (charge depuis le réseau),
- bascule des **vannes Netatmo** sur leur planning « Tempo rouge »,
- **allumage** du chauffage de la pompe à chaleur par le thermostat de la maison, puis, si la maison n'est pas en absence, **préchauffage à 22 °C** pendant les heures creuses (voir [chauffage](chauffage.md#réglages-du-thermostat-de-la-maison)) et **autorisation** de la résistance d'appoint de la pompe à chaleur (voir [chauffage](chauffage.md#résistance-dappoint-les-nuits-avant-un-jour-rouge)),
- réglage de la **consigne d'eau chaude** à **65 °C** en mode performance.

Les bascules de la pompe à chaleur sont **réessayées jusqu'à 10 fois**, à 1 minute d'intervalle, pour absorber les éventuelles indisponibilités temporaires.

La bascule de planning des vannes Netatmo est **réessayée** tant qu'elle n'est pas prise en compte : toutes les **5 minutes**, **12 tentatives** au maximum (voir [reprise après échec](reprise-apres-echec.md)).

#### Pendant le jour rouge (passage en heures pleines)

<!-- source: script:energy_tempo_red_hp, script:climate_schedule_retry, script:heating_backup_heater_set -->

Quand la maison passe en **heures pleines** **et** que la couleur Tempo du **jour en cours** est **rouge**, la maison réduit fortement sa consommation :

- notification **« Tempo rouge HP »** sur le téléphone de Sébastien,
- **mise hors tension** des prises non essentielles (mêmes étiquettes que la routine de départ),
- **mise hors tension** des prises portant l'étiquette « à couper en jour rouge »,
- réglage des **batteries de stockage** :
    - **limite d'entrée** ramenée à **0 W** (plus de charge depuis le réseau),
- réglage de la **batterie photovoltaïque** :
    - **limite de sortie** à **200 W**,
    - **mode de fonctionnement AC** : sortie (décharge sur le réseau),
- **extinction** du chauffage d'appoint mobile,
- bascule des **vannes Netatmo** sur leur planning « Tempo rouge »,
- **blocage** de la résistance d'appoint de la pompe à chaleur, puis **extinction** du chauffage de la pompe à chaleur par le thermostat de la maison,
- **abaissement** de la consigne d'eau chaude à **40 °C** en mode performance.

Les bascules de la pompe à chaleur sont **réessayées jusqu'à 10 fois**, à 1 minute d'intervalle. La bascule de planning des vannes Netatmo est réessayée comme la veille.

#### Fin du jour rouge (passage en heures creuses, lendemain non rouge)

<!-- source: script:energy_tempo_red_end, script:climate_schedule_retry, script:heating_house_thermostat_home, script:heating_backup_heater_set -->

Quand la maison passe en **heures creuses**, que le **jour en cours est rouge** **et** que le **lendemain n'est pas rouge**, la maison revient à un fonctionnement normal :

- notification **« Fin Tempo rouge »** sur le téléphone de Sébastien,
- **réalimentation** des prises « à allumer par défaut »,
- réglage des **batteries de stockage** :
    - capacité maximale ramenée à **80 %**, minimale à **10 %**,
    - **limite d'entrée** revenue à **900 W**,
- réglage de la **batterie photovoltaïque** :
    - capacité maximale à **80 %**,
    - **limite de sortie** à **200 W**,
    - **mode de fonctionnement AC** : entrée,
- bascule des **vannes Netatmo** sur leur planning « Normal »,
- **allumage** du chauffage de la pompe à chaleur par le thermostat de la maison, qui reprend, si la maison n'est pas en absence, son réglage habituel : éco en mode nuit, confort sinon (voir [chauffage](chauffage.md#réglages-du-thermostat-de-la-maison)),
- **blocage** de la résistance d'appoint de la pompe à chaleur,
- réglage de la **consigne d'eau chaude** à **55 °C** en mode performance (la maison vérifie que la consigne lue est revenue à 53 °C, à 2 °C près).

La bascule de planning des vannes Netatmo est réessayée comme la veille.

### Retour à 80 % de la batterie photovoltaïque

<!-- source: automation:energie_solarflow_retour_80 -->

En dehors des jours rouges, la batterie photovoltaïque ne reste pas chargée au-dessus de **80 %**. Quand elle dépasse ce niveau, la maison la fait **débiter 200 W vers la maison** jusqu'à ce qu'elle revienne à **80 %**. Cela arrive surtout après son **auto-calibration** mensuelle, qui la recharge à 100 %.

La batterie débite 200 W (mode de fonctionnement AC : sortie) quand **toutes** ces conditions sont réunies :

- la maison est en **heures pleines**,
- le **jour en cours** est **bleu ou blanc**,
- le **lendemain** est annoncé **bleu ou blanc**,
- la batterie n'est **pas en cours d'auto-calibration**,
- son niveau est **au-dessus de 80 %**.

Sa sortie revient à **0 W** dans l'un de ces cas :

- la batterie est revenue à **80 %** ou moins, sauf un jour rouge, où c'est l'orchestration ci-dessus qui pilote la sortie,
- la batterie **commence une auto-calibration**, pour la laisser se faire.

Une décharge commencée continue en heures creuses jusqu'à 80 %. La règle ne mémorise rien : à chaque évaluation, elle regarde l'état de la batterie et de la maison, et renvoie la consigne attendue si elle n'est pas appliquée. Un réglage fait à la main est donc remplacé dès que l'une des deux situations ci-dessus se présente.

La situation est réévaluée **à chaque changement** qui peut faire démarrer ou arrêter la décharge, une fois ce changement confirmé :

- changement de période tarifaire, confirmé pendant **10 secondes**,
- changement de couleur Tempo du jour ou du lendemain, confirmé pendant **1 minute**,
- batterie **au-dessus de 80 %** depuis **1 heure**, ou auto-calibration **terminée depuis 1 heure**,
- **début** d'une auto-calibration, immédiatement,
- retour de la batterie à **80 % ou moins**, confirmé pendant **2 minutes**.

Elle l'est aussi au redémarrage du système domotique et au rechargement de ses automatisations.

## Utilisée par

- la fonction [tarif Tempo](tarif-tempo.md) — c'est cette page qui décrit le contexte tarifaire ; l'orchestration ci-dessus en est l'application.
- la routine de [départ](../routines/depart.md) — partage la fonction de mise hors tension utilisée pendant un jour rouge en heure pleine.
