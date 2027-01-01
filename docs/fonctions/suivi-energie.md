<!-- source: package:packages/functions/energy_monitor.yaml, package:packages/functions/solarflow.yaml -->

# Suivi de l'énergie

## But

Mesurer la **consommation cumulée d'énergie** d'un certain nombre de **prises pilotées** de la maison, et **adapter le fonctionnement** de la maison aux **jours rouges Tempo** (basculement de mode du chauffage, de l'eau chaude, de la [batterie de stockage](batterie-stockage.md) du garage, et coupure des appareils non essentiels en heure pleine). La **batterie photovoltaïque**, reliée aux panneaux solaires, est pilotée selon le soleil, la période tarifaire et la couleur Tempo.

## Périmètre

- mesure d'énergie pour un ensemble de prises individuelles (ordinateurs du bureau, télévision du salon, mezzanine, prises diverses du bureau, prise du bureau dans la chambre d'Émilie, etc.),
- orchestration automatique des équipements lors des transitions liées au tarif **Tempo Rouge**,
- pilotage de la batterie photovoltaïque.

## Règles de fonctionnement

### Mesure d'énergie par prise

<!-- source: sensor:energy_bureau_prise_pc_1_power, sensor:energy_bureau_prise_pc_2_power, sensor:energy_bureau_prise_pc_3_power, sensor:energy_salon_prise_tv_power, sensor:energy_bureau_prise_1_power, sensor:energy_bureau_prise_routeur_power, sensor:energy_chambre_emilie_prise_bureau_power, sensor:energy_mezzanine_prise_1_power -->

Pour chaque prise pilotée surveillée, la maison **intègre dans le temps** la puissance instantanée mesurée pour produire une **consommation cumulée**, exprimée en kilowattheures.

Les prises actuellement suivies couvrent : trois prises d'ordinateurs et une prise « routeur » dans le bureau, la prise du téléviseur du salon, la prise du bureau dans la chambre d'Émilie, et une prise dans la mezzanine.

### Orchestration automatique aux transitions Tempo Rouge

<!-- source: automation:energie_change_tarif -->

L'orchestration automatique se déclenche sur les **changements de période tarifaire** (HP / HC), confirmés pendant 10 secondes pour ignorer les bascules brèves. La batterie photovoltaïque n'en fait pas partie : elle suit ses propres règles, décrites [plus bas](#pilotage-de-la-batterie-photovoltaïque). Trois cas distincts sont traités :

#### Préparation de la veille (passage en heures creuses la veille d'un jour rouge)

<!-- source: script:energy_tempo_red_before, script:climate_schedule_retry, script:heating_house_thermostat_home, script:heating_backup_heater_set, script:heating_hot_water_before_red -->

Quand la maison passe en **heures creuses** **et** que la couleur Tempo du **lendemain** est **rouge**, la maison se prépare :

- notification **« Tempo rouge Preparation »** sur le téléphone de Sébastien,
- **allumage** de tous les appareils portant l'étiquette « à allumer par défaut »,
- réglage de la **batterie de stockage** du garage :
    - capacité **maximale** ramenée à **100 %**, **minimale** à **10 %**,
    - **limite d'entrée** réglée à **900 W**,
- bascule des **vannes Netatmo** sur leur planning « Tempo rouge »,
- **allumage** du chauffage de la pompe à chaleur par le thermostat de la maison, puis, si la maison n'est pas en absence, **préchauffage à 22 °C** pendant les heures creuses (voir [chauffage](chauffage.md#réglages-du-thermostat-de-la-maison)) et **autorisation** de la résistance d'appoint de la pompe à chaleur (voir [chauffage](chauffage.md#résistance-dappoint-les-nuits-avant-un-jour-rouge)),
- **eau chaude d'abord** : si la maison n'est pas en absence, production forcée au début des heures creuses, pendant **1 heure** au plus (voir [chauffage](chauffage.md#eau-chaude-avant-un-jour-rouge)) ; en absence, la consigne d'eau chaude est seulement réglée à **65 °C** en mode performance.

Les bascules de la pompe à chaleur sont **réessayées jusqu'à 10 fois**, à 1 minute d'intervalle, pour absorber les éventuelles indisponibilités temporaires.

La bascule de planning des vannes Netatmo est **réessayée** tant qu'elle n'est pas prise en compte : toutes les **5 minutes**, **12 tentatives** au maximum (voir [reprise après échec](reprise-apres-echec.md)).

#### Pendant le jour rouge (passage en heures pleines)

<!-- source: script:energy_tempo_red_hp, script:climate_schedule_retry, script:heating_backup_heater_set -->

Quand la maison passe en **heures pleines** **et** que la couleur Tempo du **jour en cours** est **rouge**, la maison réduit fortement sa consommation :

- notification **« Tempo rouge HP »** sur le téléphone de Sébastien,
- **mise hors tension** des appareils non essentiels, comme au [départ](../routines/depart.md#mise-hors-tension-des-appareils-électriques) : mêmes étiquettes, et coupure différée de l'imprimante 3D, de la machine à laver et du sèche-linge,
- **extinction** des appareils (prises, lumières…) portant l'étiquette « à couper en jour rouge »,
- réglage de la **batterie de stockage** du garage :
    - **limite d'entrée** ramenée à **0 W** (plus de charge depuis le réseau),
- **extinction** du chauffage d'appoint mobile,
- bascule des **vannes Netatmo** sur leur planning « Tempo rouge »,
- **blocage** de la résistance d'appoint de la pompe à chaleur, puis **extinction** du chauffage de la pompe à chaleur par le thermostat de la maison,
- **arrêt** du forçage de l'eau chaude s'il est encore actif,
- **abaissement** de la consigne d'eau chaude à **40 °C** en mode performance.

Les bascules de la pompe à chaleur sont **réessayées jusqu'à 10 fois**, à 1 minute d'intervalle. La bascule de planning des vannes Netatmo est réessayée comme la veille.

#### Fin du jour rouge (passage en heures creuses, lendemain non rouge)

<!-- source: script:energy_tempo_red_end, script:climate_schedule_retry, script:heating_house_thermostat_home, script:heating_backup_heater_set -->

Quand la maison passe en **heures creuses**, que le **jour en cours est rouge** **et** que le **lendemain n'est pas rouge**, la maison revient à un fonctionnement normal :

- notification **« Fin Tempo rouge »** sur le téléphone de Sébastien,
- **allumage** des appareils « à allumer par défaut »,
- réglage de la **batterie de stockage** du garage :
    - capacité maximale ramenée à **80 %**, minimale à **10 %**,
    - **limite d'entrée** revenue à **900 W**,
- bascule des **vannes Netatmo** sur leur planning « Normal »,
- **allumage** du chauffage de la pompe à chaleur par le thermostat de la maison, qui reprend, si la maison n'est pas en absence, son réglage habituel : éco en mode nuit, confort sinon (voir [chauffage](chauffage.md#réglages-du-thermostat-de-la-maison)),
- **blocage** de la résistance d'appoint de la pompe à chaleur,
- réglage de la **consigne d'eau chaude** à **55 °C** en mode performance.

Les bascules de la pompe à chaleur sont réessayées, à 1 minute d'intervalle, comme la veille. La bascule de planning des vannes Netatmo est réessayée comme la veille.

### Pilotage de la batterie photovoltaïque

<!-- source: automation:energie_solarflow_pilotage -->

La batterie photovoltaïque (Zendure SolarFlow 800 Pro, **5,76 kWh**) reçoit l'électricité des panneaux solaires et alimente la maison. Ses réglages dépendent de la période tarifaire, de la couleur Tempo du jour et du lendemain, de son niveau de charge et de la production solaire du moment.

| Situation | Comportement |
|---|---|
| Heures pleines, jour bleu ou blanc | Le soleil alimente la maison, jusqu'à **800 W**. Au-delà, il recharge la batterie, jusqu'à **100 %**. Quand le soleil fournit moins de 800 W, la batterie complète jusqu'à 800 W, sans descendre sous **70 %**. |
| Heures pleines, jour rouge | La batterie se vide régulièrement pour atteindre **10 %** à **22 h**, et la production solaire du moment s'y ajoute. Le total est plafonné à **700 W** ; le soleil au-delà recharge la batterie, jusqu'à **100 %**. |
| Heures creuses, lendemain rouge | La batterie se recharge sur le réseau jusqu'à **100 %**. |
| Heures creuses, lendemain bleu ou blanc | La batterie se recharge sur le réseau jusqu'à **60 %** si elle est en dessous. Sinon, elle ne prend rien sur le réseau : au-dessus de 70 %, le surplus attend les heures pleines. |

En heures creuses, la batterie ne se décharge jamais. Le soleil du soir ou du petit matin peut toujours la recharger jusqu'à **100 %**, sauf pendant une recharge sur le réseau vers 60 %, où elle s'arrête à 60 %.

**Recharge de nuit.** Une recharge démarre quand la batterie est au moins **2 points** sous le niveau visé. Sa puissance est répartie pour atteindre ce niveau vers **5 h 30**, entre **100 W** et **1 000 W**. Elle est recalculée toutes les **10 minutes**, ce qui corrige les écarts. La recharge reste ainsi étalée sur la nuit, ce qui laisse de la marge à la [résistance d'appoint de la pompe à chaleur](chauffage.md#résistance-dappoint-les-nuits-avant-un-jour-rouge).

**Jour rouge.** La part fournie par la batterie est recalculée toutes les **10 minutes** : ce qui reste au-dessus de 10 % est réparti sur le temps restant jusqu'à 22 h.

#### Cas particuliers

- Pendant son **auto-calibration** mensuelle, où elle se recharge d'elle-même à 100 %, la maison ne change aucun réglage.
- Si le niveau de la batterie est inconnu, aucun réglage n'est changé. Il en va de même en heures pleines si la couleur Tempo du jour est inconnue.
- Si la couleur du lendemain est inconnue, la nuit suit le cas « lendemain bleu ou blanc ».

#### Réévaluation

La règle ne mémorise rien : à chaque évaluation, elle regarde l'état de la batterie et de la maison, et renvoie les réglages attendus s'ils ne sont pas appliqués. Un réglage fait à la main est donc remplacé à l'évaluation suivante.

La situation est réévaluée :

- toutes les **10 minutes**,
- à chaque changement de période tarifaire, confirmé pendant **10 secondes**,
- à chaque changement de couleur Tempo du jour ou du lendemain, confirmé pendant **1 minute**,
- à la **fin** d'une auto-calibration, immédiatement,
- au redémarrage du système domotique et au rechargement de ses automatisations.

## Utilisée par

- la fonction [tarif Tempo](tarif-tempo.md) — c'est cette page qui décrit le contexte tarifaire ; l'orchestration ci-dessus en est l'application.
- la routine de [départ](../routines/depart.md) — partage la fonction de mise hors tension utilisée pendant un jour rouge en heure pleine.
