<!-- source: package:packages/functions/heating.yaml, package:packages/routines/away.yaml, package:packages/routines/scripts.yaml -->

# Chauffage et eau chaude

## But

Maintenir la maison à la bonne température selon le **moment de la journée** et le **mode d'occupation**, en pilotant directement la pompe à chaleur, et permettre une **chauffe forcée** ponctuelle de l'eau chaude.

## Périmètre

Le système couvre :

- le **thermostat de la maison**, intégré au boîtier qui pilote la pompe à chaleur Aquarea : il règle le chauffage de toute la zone d'après une **température de référence** de la maison,
- la **résistance électrique d'appoint** de la pompe à chaleur, autorisée seulement pendant les nuits qui précèdent un jour rouge Tempo,
- les **vannes Netatmo** des radiateurs, qui limitent la température pièce par pièce selon leurs propres modes,
- un **chauffage d'appoint mobile** branché sur une prise pilotée et exposé comme un thermostat,
- l'**eau chaude sanitaire** produite par la pompe à chaleur, et la **commande de chauffe forcée** associée.

Cette page ne décrit pas les plannings internes des vannes Netatmo, gérés par leur propre système.

## Règles de fonctionnement

### Température de référence de la maison

<!-- source: template:heating_reference_temperature, jinja:heating_functions.jinja:heating_reference -->

La maison calcule une **température de référence** : la moyenne des sondes désignées comme sondes de référence du chauffage par une étiquette interne dédiée (« référence chauffage »). Ces sondes sont placées dans les pièces de vie, au salon et dans l'entrée.

Une sonde est **écartée** du calcul :

- quand son appareil n'a plus rien transmis depuis **30 minutes**, ou depuis **4 heures** pour une sonde Bluetooth (ces sondes ne transmettent que lorsqu'une de leurs mesures change, et peuvent rester silencieuses plusieurs heures tout en fonctionnant),
- à partir de **trois sondes** en fonctionnement, quand elle s'écarte de plus de **1,5 °C** de la valeur médiane.

Quand il ne reste plus aucune sonde exploitable, la maison n'a plus de température de référence.

### Régulation par la pompe à chaleur

<!-- source: esphome:esp-heishamon.yaml:climate -->

La pompe à chaleur chauffe l'eau des radiateurs selon une **courbe de chauffe** : plus il fait froid dehors, plus l'eau est chaude. Le thermostat de la maison compare la température de référence à sa consigne et **décale cette courbe** :

- par degrés entiers, de **5 °C au plus** vers le haut ou vers le bas,
- au plus **une fois par quart d'heure**.

Si la maison dépasse la consigne d'**1 °C** alors que la courbe est déjà décalée au plus bas, le chauffage de la zone **s'arrête** ; l'eau chaude continue d'être produite. Il **repart** dès que la maison repasse sous la consigne, ou au bout de **6 heures** d'arrêt. Deux arrêts ou relances sont espacés d'au moins **30 minutes**.

Quand la température de référence manque (plus aucune sonde exploitable, ou boîtier de la pompe à chaleur qui ne joint plus la maison), ou qu'elle n'a pas été reçue depuis **30 minutes**, la courbe n'est plus décalée et le chauffage repart : la pompe à chaleur chauffe sur sa seule courbe.

### Réglages du thermostat de la maison

<!-- source: script:routine_climate_home, script:routine_climate_away, script:routine_climate_long_absence, script:heating_house_thermostat_home, script:heating_house_thermostat_preset, automation:heating_house_thermostat_day_night, esphome:esp-heishamon.yaml:climate -->

| Situation | Réglage | Consigne |
|---|---|---|
| quelqu'un est là, de jour | Confort | **19 °C** |
| quelqu'un est là, [mode nuit](../routines/journee.md#mode-nuit) actif | Éco | **18 °C** |
| quelqu'un est là, heures creuses de la nuit qui précède un jour rouge Tempo | Préchauffage | **22 °C** |
| mode absence | Absence | **12 °C** |
| absence longue | Hors-gel | **8 °C** |

- Le passage du jour à la nuit, et inversement, suit le **mode nuit** de la maison, tant que la maison n'est pas en absence.
- Au retour à la maison, et à la préparation du retour, le thermostat reprend le réglage qui correspond au moment : préchauffage, éco ou confort.
- Pendant les **heures pleines d'un jour rouge**, le chauffage est coupé (voir [suivi de l'énergie](suivi-energie.md)).

Chaque changement de réglage est **réessayé** tant que le thermostat ne l'a pas pris en compte : la maison attend jusqu'à **1 minute** entre deux tentatives, **10 tentatives** au maximum. Une nouvelle demande annule les réessais de la précédente. Seule exception : le **préchauffage à 22 °C** est envoyé une seule fois, sans réessai.

### Résistance d'appoint les nuits avant un jour rouge

<!-- source: script:heating_backup_heater_set, script:energy_tempo_red_before, script:energy_tempo_red_hp, script:energy_tempo_red_end, esphome:esp-heishamon.yaml:select, esphome:esp-heishamon.yaml:number -->

La pompe à chaleur dispose d'une **résistance électrique d'appoint**, intégrée à son unité intérieure. Elle chauffe l'eau des radiateurs en plus de la pompe, mais consomme autant d'électricité qu'elle donne de chaleur.

| Moment | Résistance d'appoint |
|---|---|
| en temps normal | **bloquée** |
| heures creuses qui précèdent un jour rouge, maison hors absence | **autorisée**, en même temps que le préchauffage à 22 °C |
| passage en heures pleines du jour rouge | **bloquée** |
| fin du jour rouge | **bloquée** |

La maison stocke ainsi plus de chaleur avant les heures pleines d'un jour rouge, pendant lesquelles le chauffage est coupé.

Autorisée, la résistance ne s'allume que lorsque la pompe à chaleur la juge nécessaire, selon ses propres réglages : quand elle chauffe depuis **30 minutes** et que l'eau reste à plus de **4 °C** sous sa cible. Elle l'éteint quand l'eau arrive à **2 °C** de sa cible.

En l'autorisant, la maison règle aussi à **+20 °C** la température extérieure en dessous de laquelle la pompe peut s'en servir ; en la bloquant, elle remet ce seuil à **−9 °C**. Chaque changement est **réessayé** tant que la pompe à chaleur ne l'a pas pris en compte : la maison attend jusqu'à **1 minute** entre deux tentatives, **10 tentatives** au maximum.

### Modes des vannes Netatmo

<!-- source: script:routine_climate_home, script:routine_climate_away, script:routine_climate_long_absence, script:climate_preset_retry -->

Les vannes Netatmo basculent entre trois modes prédéfinis, à la demande de la routine de [départ](../routines/depart.md).

| Mode appliqué | Quand | Effet |
|---|---|---|
| Planification | retour à la maison ; préparation du retour | Les vannes reprennent leur planification interne. |
| Absence | activation du mode absence | Les vannes passent en mode absence, plus économique. Le chauffage d'appoint mobile est **éteint**. |
| Hors gel | activation du mode absence longue | Les vannes passent en mode hors gel, qui ne maintient qu'une température minimale. |

Chaque changement de mode est **réessayé automatiquement** tant que le système Netatmo ne l'a pas pris en compte (par exemple si son service en ligne est momentanément indisponible ou saturé) : une nouvelle tentative toutes les **5 minutes**, **12 tentatives** au maximum. Une nouvelle demande de mode (un départ juste après un retour, par exemple) annule les réessais de la demande précédente. Voir [reprise après échec](reprise-apres-echec.md).

Le **chauffage d'appoint mobile** est éteint au passage en absence et **n'est pas rallumé** automatiquement au retour : c'est à l'occupant de le réenclencher si besoin.

### Eau chaude avant un jour rouge

<!-- source: script:heating_hot_water_before_red, script:heating_hot_water_release, script:energy_tempo_red_before, script:energy_tempo_red_hp -->

Au début des **heures creuses** qui précèdent un jour rouge, si la maison n'est pas en absence, l'eau chaude passe **avant** le chauffage :

1. la **consigne d'eau chaude** est portée à **65 °C**,
2. la production d'eau chaude est **forcée**, jusqu'à ce que l'eau atteigne **60 °C** ou pendant **1 heure** au plus,
3. le forçage est **arrêté** et la consigne revient à **55 °C** : la pompe à chaleur passe au [préchauffage de la maison](#réglages-du-thermostat-de-la-maison).

Le passage en **heures pleines** arrête aussi le forçage. Les commandes envoyées à la pompe à chaleur sont **réessayées** tant qu'elle ne les a pas prises en compte : la maison attend jusqu'à **1 minute** entre deux tentatives, **10 tentatives** au maximum.

### Eau chaude — chauffe forcée

<!-- source: script:heating_hot_water_forced -->

Une commande déclenchable à la demande exécute la séquence suivante sur la pompe à chaleur :

1. la **consigne d'eau chaude** est portée à **65 °C**,
2. le mode **« forcer la production d'eau chaude »** est activé,
3. le mode **puissance** est engagé pour **90 minutes**,
4. la maison **attend** que la température courante de l'eau chaude dépasse **50 °C** (avec un délai maximal de 90 heures par sécurité),
5. dès le seuil atteint, le mode forcé est **désactivé**,
6. la **consigne d'eau chaude** est ramenée à **55 °C**.

## Cas particuliers

### Quand l'eau chaude reste forcée trop longtemps

<!-- source: automation:heating_hot_water_force_orphan, automation:heating_hot_water_force_watchdog, script:heating_hot_water_release -->

Tant que l'eau chaude est forcée, la maison n'est pas chauffée. Quand aucune chauffe forcée lancée par la maison n'est en cours, le forçage est **arrêté** automatiquement :

- s'il dure depuis plus de **75 minutes** (vérifié toutes les **5 minutes**),
- dès que la pompe à chaleur redevient joignable avec le forçage encore actif.

En heures creuses, la consigne d'eau chaude est aussi ramenée à **55 °C**.

Si la pompe à chaleur n'obéit pas après **10 tentatives**, une notification **« Chauffage bloqué »** est envoyée sur le téléphone de Sébastien, et la maison continue d'essayer.

### Quand une sonde de référence se tait

<!-- source: binary_sensor:heating_reference_sensor_silent, alert:heating_reference_alert -->

Un indicateur **« Sonde de référence chauffage muette »** s'allume quand une sonde de référence est écartée faute de nouvelles, ou quand il ne reste plus aucune sonde. Il s'allume après **10 minutes** de problème et s'éteint après **1 minute** sans problème. Il tient la liste des sondes muettes.

Tant que l'indicateur est allumé, la maison envoie une **alerte** :

- elle liste les sondes muettes, et précise quand la pompe à chaleur chauffe sur sa seule courbe faute de température de référence,
- elle part dès que l'indicateur s'allume, puis est **répétée toutes les 12 heures**,
- elle peut être **acquittée**,
- canal de notification : la voie « notify » par défaut de la maison.

Quand tout rentre dans l'ordre, un message **« Les sondes de référence du chauffage émettent de nouveau »** est envoyé.

### Quand la maison approche de la limite de l'abonnement électrique

<!-- source: automation:heating_backup_heater_guard -->

La résistance d'appoint est **bloquée** :

- dès que la maison consomme plus de **11 000 VA** pendant **20 secondes**,
- quand le compteur électrique ne donne plus de mesure pendant **5 minutes**,
- à chaque passage en **heures pleines**.

Pendant les heures creuses qui précèdent un jour rouge, si la maison n'est pas en absence, elle est de nouveau **autorisée** dès que la consommation reste sous **4 500 VA** pendant **10 minutes**.

### Quand le mode absence longue s'active

<!-- source: automation:routine_long_absence -->

Le thermostat de la maison passe en **hors-gel** et les vannes Netatmo en mode **hors gel** lors de l'activation du mode absence longue. Cette activation est elle-même soit :

- **automatique**, lorsque le mode absence reste actif pendant **24 heures consécutives**,
- **manuelle**, en activant explicitement le mode absence longue, ce qui active aussi le mode absence.

### Quand le retour est anticipé par une date

<!-- source: automation:routine_prepare_home -->

Si une **date de retour** est renseignée pendant une absence longue, le thermostat de la maison reprend son réglage de présence et les vannes Netatmo leur **planification** à cette date, sans attendre que les occupants soient effectivement à la maison.

## Utilisée par

- la routine de [départ](../routines/depart.md) — c'est elle qui orchestre les changements de réglage au départ, au retour et en absence longue,
- la routine de la [journée](../routines/journee.md) — son mode nuit fait passer le thermostat de la maison en éco,
- la fonction [présence](presence.md) — qui pilote l'entrée et la sortie du mode absence,
- la fonction [suivi de l'énergie](suivi-energie.md) — qui coupe et relance le chauffage autour des jours rouges Tempo.
