<!-- source: package:packages/functions/presence.yaml, package:packages/integrations/netatmo.yaml, package:packages/integrations/ifttt.yaml -->

# Présence

## But

Savoir, à tout moment, **qui est dans la maison, où, et dans quel état d'activité**. Cette information est utilisée par d'autres comportements automatiques de la maison (notamment la routine de [départ](../routines/depart.md)).

## Périmètre

La fonction expose plusieurs indicateurs distincts :

- une indication globale **« Quelqu'un à la maison »**,
- un groupe **« Parent à la maison »** rassemblant Sébastien et Laurine,
- la **position d'Émilie et de Timothée**, qui n'ont pas de téléphone suivi,
- une **activité globale de la maison** (rez-de-chaussée ou étage),
- une **activité dédiée aux pièces de vie du rez-de-chaussée**,
- une **activité dédiée aux pièces de vie de l'étage**,
- une **présence à l'extérieur**,
- une **détection du sommeil**.

## Règles de fonctionnement

### Quelqu'un à la maison

<!-- source: template:binary_sensor:A la maison, input_boolean:guest_mode -->

La maison considère qu'**au moins une personne est présente** dès que l'une des deux conditions suivantes est vraie :

- au moins une personne suivie par la maison est localisée **« à la maison »**,
- le **mode invité** est activé.

### Parent à la maison

<!-- source: group:parent_home -->

Un groupe dédié rassemble les positions de Sébastien et Laurine. Il permet de distinguer une maison où un parent est présent d'une maison où seuls d'autres occupants le sont.

### Position des enfants

<!-- source: template:device_tracker:presence_emilie, template:device_tracker:presence_timothee, script:presence_enfant_basculer, automation:integration_unifi_protect_face_detection -->

Émilie et Timothée n'ont pas de téléphone suivi par la maison. Leur position change dans trois cas :

| Situation | Position de l'enfant |
|---|---|
| Son visage est reconnu par une caméra Unifi Protect ou Netatmo | « à la maison » |
| Les deux parents sont hors de la maison et le mode invité est inactif | « hors maison » |
| Appui sur sa pastille dans le tableau de bord « Maison » | bascule entre « à la maison » et « hors maison » |

- Le passage à « hors maison » a lieu au moment où la situation devient vraie : au départ du dernier parent, ou à la désactivation du mode invité alors que les deux parents sont déjà dehors. Un enfant reconnu ensuite, parents toujours dehors, repasse « à la maison » et y reste.
- Il n'y a pas de durée limite : un enfant reconnu reste « à la maison » jusqu'à l'un des cas ci-dessus.
- La position est conservée lors d'un redémarrage du système domotique.

Un enfant « à la maison » compte pour l'indication [Quelqu'un à la maison](#quelquun-à-la-maison).

### Présence dans une pièce

<!-- source: jinja:room_functions.jinja:room_presence_sensors -->

Dans le bureau, la chambre des parents, la cuisine, la salle à manger, la salle de douche, le salon, la piscine et les toilettes du rez-de-chaussée, la pièce est considérée comme **occupée** dès qu'un de ses capteurs portant l'étiquette **« Présence de la pièce »** détecte quelqu'un. Pour faire compter un nouveau capteur, il suffit de le ranger dans la pièce et de lui poser cette étiquette. Un capteur retiré de la maison sort du calcul de lui-même. L'indicateur de la pièce n'est indisponible que si tous ses capteurs le sont.

Ailleurs (entrée, escalier, garages, jardin, lit des parents), la présence reste définie par une liste fixe de capteurs.

### Activité globale

<!-- source: template:binary_sensor:maison_activite_globale, binary_sensor:maison_rdc_presence, binary_sensor:maison_floor1_presence -->

L'activité globale de la maison est vraie dès qu'une activité est détectée au **rez-de-chaussée** ou à l'**étage**.

### Activité au rez-de-chaussée

<!-- source: template:binary_sensor:activite_pieces_de_vie_rdc -->

L'activité dans les pièces de vie du rez-de-chaussée est calculée à partir des **mouvements détectés sur les 5 dernières minutes** dans :

- le **salon**,
- l'**entrée**,
- la **salle à manger**,
- la **cuisine**,

ainsi que de l'**état du téléviseur du salon** (allumé ou non).

### Activité à l'étage

<!-- source: template:binary_sensor:activite_pieces_de_vie_etage -->

L'activité dans les pièces de vie de l'étage est calculée à partir des **mouvements détectés sur les 5 dernières minutes** dans le **bureau** uniquement. Les passages au couloir, à l'escalier ou aux toilettes ne comptent pas.

### Présence détectée par évaluation probabiliste

Trois capteurs probabilistes (méthode bayésienne) combinent plusieurs signaux pour conclure à une présence dans une zone.

#### Présence au rez-de-chaussée

<!-- source: binary_sensor:maison_rdc_presence -->

Pondère les signaux suivants, avec un seuil de décision élevé :

- mouvement détecté dans le **salon** sur 5 min,
- mouvement détecté dans la **salle à manger** sur 5 min,
- mouvement détecté dans l'**entrée** sur 5 min,
- mouvement détecté dans la **cuisine** sur 5 min,
- **téléviseur du salon** allumé,
- mouvement détecté dans les **toilettes du rez-de-chaussée** sur 5 min.

Un seul signal suffit à conclure à une présence s'il vient, du plus fort au plus faible, du téléviseur, du salon, de la salle à manger ou des toilettes. Un mouvement dans l'entrée seule ou dans la cuisine seule ne suffit pas.

#### Présence à l'étage

<!-- source: binary_sensor:maison_floor1_presence -->

Pondère les signaux suivants :

- mouvement détecté dans le **couloir** sur 5 min,
- mouvement détecté dans l'**escalier** sur 5 min,
- mouvement détecté dans les **toilettes de l'étage** sur 5 min,
- mouvement détecté dans le **bureau** sur 5 min.

Chacun de ces signaux suffit seul à conclure à une présence. Le mouvement dans le bureau est celui qui pèse le moins ; les trois autres pèsent autant.

#### Présence à l'extérieur

<!-- source: binary_sensor:outside_presence -->

Pondère les signaux suivants, sur des fenêtres de 10 minutes :

- mouvement sur l'**aire de jeux**,
- mouvement à proximité du **garage** (deux capteurs),
- mouvement sur le **patio**,
- mouvement à la **piscine**,
- mouvement dans la zone **« Jardin devant »** (caméra de l'entrée, portail et allée compris),
- mouvement détecté par la **caméra du parking**,
- mouvement sur la **terrasse**.

L'état de la **tondeuse robotisée** (à la station de charge ou non) fait partie des signaux, mais son poids est neutre : il ne change pas le résultat.

Le seuil de décision est très élevé. Un mouvement à la **piscine** suffit seul à l'atteindre. Un mouvement dans un **garage** l'atteint dès qu'un autre mouvement s'y ajoute. Deux des autres zones réunies (aire de jeux, patio, jardin devant, parking, terrasse) ne suffisent pas.

### Détection du sommeil

<!-- source: binary_sensor:sleep_detected -->

La maison conclut au sommeil des occupants par évaluation probabiliste, à partir des signaux suivants :

- **plus d'activité dans les pièces de vie du rez-de-chaussée** (signal fort),
- **plus d'activité dans les pièces de vie de l'étage** (signal fort),
- **téléviseur du salon éteint** (signal fort),
- **nuit tombée** (contexte),
- **heure entre 22h et 6h** (contexte fort).

Aucun signal ne décide seul.

## Cas particuliers

### Mode invité

<!-- source: input_boolean:guest_mode, automation:function_presence_car_in_front -->

Le mode invité peut être activé manuellement. Il est aussi déclenché automatiquement lorsqu'une **voiture stationne devant l'entrée pendant 10 minutes consécutives**. Il s'arrête automatiquement **5 minutes après le départ** de cette voiture. La détection automatique ne s'enclenche pas si le mode invité est déjà actif manuellement.

Tant qu'il est actif, la maison est considérée comme occupée même si aucune personne n'est localisée à la maison.

<!-- source: automation:integration_unifi_protect_face_detection, template:device_tracker:presence_emilie, template:device_tracker:presence_timothee -->
### Reconnaissance de visage

Deux systèmes de caméras reconnaissent les visages connus (Sébastien, Laurine, Émilie, Timothée) :

- les **caméras Unifi Protect** — voir [reconnaissance de visage](reconnaissance-visage.md),
- les **caméras Netatmo**, qui signalent chaque « personne reconnue ».

Seule la position des **enfants** en dépend : un enfant reconnu passe « à la maison » (voir [position des enfants](#position-des-enfants)). La position de Sébastien et de Laurine vient de leurs appareils personnels ; une reconnaissance de leur visage ne la modifie pas.

<!-- source: automation:Netatmo_set_home-away, automation:Netatmo_event_count -->
### Synchronisation Netatmo

Quand une personne (Sébastien ou Laurine) passe à **« à la maison »** ou **« absente »**, la maison synchronise cette information vers la **caméra Netatmo du bureau** : la personne y est marquée comme présente ou absente.

Tous les événements émis par les caméras Netatmo sont par ailleurs **comptabilisés** par un compteur dédié (suivi de l'activité des caméras).

<!-- source: automation:IFTT_Invoxia_notification, package:packages/integrations/netatmo.yaml -->
### Sources de localisation supplémentaires

La position du **traceur Invoxia** est transmise à la maison par le **service IFTTT**, avec ses coordonnées GPS.

<!-- source: automation:IFTT_Binary_switch -->
### Commandes à distance par IFTTT

Le service IFTTT peut aussi **allumer** ou **éteindre** à distance n'importe quel appareil de la maison qu'il désigne.

<!-- source: package:packages/integrations/netatmo.yaml -->
### Mouvements vus par les caméras Netatmo

Les caméras Netatmo ne donnent pas la position des occupants, sauf celle des enfants par reconnaissance de visage. Leurs détections alimentent des indicateurs de mouvement :

- les caméras de l'**entrée** et du **parking** signalent un mouvement pendant **5 minutes** après chaque détection de personne, de véhicule ou de mouvement, et une personne pendant **3 minutes**,
- les caméras du **salon** et du **couloir** signalent un mouvement pendant **5 minutes** après chaque détection de personne ou de mouvement.

## Utilisée par

- la routine de [départ](../routines/depart.md),
- la fonction [éclairage](eclairage.md),
- la fonction [chauffage](chauffage.md),
- les pages des [pièces](../pieces/) qui réagissent à la présence locale.
