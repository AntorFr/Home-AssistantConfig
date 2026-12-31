<!-- source: package:custom_sentences/fr/functions.yaml, package:custom_sentences/fr/music.yaml, package:custom_sentences/fr/notification.yaml, package:custom_sentences/fr/responses.yaml, package:custom_sentences/fr/routine.yaml, package:custom_sentences/fr/vacuum.yaml -->

# Commandes vocales

## But

Récapituler les **phrases en français** que la maison reconnaît et l'**effet** de chaque commande vocale. Le détail du comportement déclenché est documenté dans la page de la fonction concernée.

## Récapitulatif

### Routines de la journée

<!-- source: intent:NightModeOn, intent:WakeUpModeOn -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « Bonne nuit », « je me couche » | active le **mode nuit** de la maison | [routine de la journée](../routines/journee.md#commandes-vocales-et-scènes) |
| « Bonjour », « je me lève », « je suis levé », « je me reveille », « je suis réveillé », « réveille-toi », « c'est l'heure de se réveiller », « c'est l'heure de se lever » | désactive le **mode nuit** | [routine de la journée](../routines/journee.md#commandes-vocales-et-scènes) |

### Musique

<!-- source: intent:MusicTurnOn, intent:MusicTurnOff -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « joue / mets / lance / change la musique \<dans la pièce> » | lance la **musique** dans la pièce indiquée | [musique](musique.md#commandes-vocales) |
| « joue / mets / lance / change la musique » sans pièce, ou « ici / dans la pièce / dans cette pièce » | lance la musique dans la **pièce courante** (ou au rez-de-chaussée si la commande vient du salon ou de la salle à manger) | [musique](musique.md#commandes-vocales) |
| « éteins / arrête / coupe / désactive / stoppe la musique \<dans la pièce> » | arrête la musique dans la pièce indiquée | [musique](musique.md#commandes-vocales) |
| « éteins la musique » sans pièce, ou « ici / dans la pièce » | arrête la musique dans la **pièce courante** (ou au rez-de-chaussée idem) | [musique](musique.md#commandes-vocales) |

À l'allumage, la maison répond en citant ce qu'elle a lancé : **« Ok, j'ai lancé \<titre> \<dans la pièce> »**, ou **« Ok, j'ai lancé la musique \<dans la pièce> »** si le titre n'est pas connu. À l'extinction, elle confirme aussi.

### Notifications

<!-- source: intent:LunchTime, intent:SayTo -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « À table », « c'est l'heure d'aller à table » | déclenche l'**annonce « À table »** sur les enceintes des chambres d'enfants et du bureau si occupé | [notifications](notifications.md#annonce--à-table-) |
| « dis à \<personne> \<message> » | adresse un **message à une personne** précise (annonce vocale dans sa pièce ou notification sur son téléphone selon le cas) | [notifications](notifications.md#message-à-une-personne) |

### Bureau motorisé

<!-- source: intent:StandingDeskUp, intent:StandingDeskDown -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « lève / monte le bureau », « bureau position debout », « bureau mode debout » | met le **bureau en position debout** (62) | [bureau motorisé](bureau-motorise.md) |
| « baisse le bureau », « bureau position assis », « bureau mode assis » | met le **bureau en position assis** (17) | [bureau motorisé](bureau-motorise.md) |

### Voiture

<!-- source: intent:readyTesla -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « prépare la voiture », « prépare la Tesla », « prépare l'electromobile », « fais chauffer la voiture » | déclenche la **préparation au départ** de la Tesla | [véhicule Tesla](vehicule-tesla.md) |

### Portail / livreurs

<!-- source: intent:ParcelDelivery -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « réponds au livreur », « ouvre le portail au livreur » | déclenche la séquence de **livraison de colis** (ouverture du portail si fermé, message vocal au livreur, attente de fermeture) | [portail](portail.md#livraison-de-colis) |

### Ouvrants d'une pièce

<!-- source: intent:HassTurnOn, intent:HassTurnOff -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « ouvre / ferme \<la pièce> » (« ferme le salon », « ouvre la cuisine ») | ouvre ou ferme **tous les ouvrants motorisés** de la pièce : volets, stores, porte de garage | — |
| « ouvre / ferme le jardin » | ouvre ou ferme le **portail** | [portail](portail.md) |

Les **serrures** ne sont pas concernées : « ferme l'entrée » ne verrouille pas la porte d'entrée.

### Portes de garage

<!-- source: intent:HassTurnOn, intent:HassTurnOff -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « ouvre le garage 2 », « ouvre la porte du garage 2 », « ouvre la porte de garage 2 » | **ouvre** la porte du garage indiqué (1, 2 ou 3) | [garage](../pieces/garage.md#commandes-vocales) |
| « ferme le garage 2 », « ferme la porte du garage 2 », « ferme la porte de garage 2 » | **ferme** la porte du garage indiqué (1, 2 ou 3) | [garage](../pieces/garage.md#commandes-vocales) |
| « ouvre / ferme le garage », « ouvre / ferme la porte du garage », « ouvre / ferme la porte », sans numéro | agit sur la porte du **garage où se trouve l'assistant vocal** ; ailleurs dans la maison, il faut préciser le numéro | [garage](../pieces/garage.md#commandes-vocales) |

### Aspirateur

<!-- source: intent:HassVacuumStart, intent:HassVacuumReturnToBase, intent:HassVacuumCleanArea -->

| Phrases reconnues | Effet | Voir |
|---|---|---|
| « démarre l'aspirateur du rez-de-chaussée / de l'étage », « lance le Saros 20 Set » | **démarre** le robot de l'étage ou du robot nommé | [aspirateur robot](aspirateur-robot.md) |
| « renvoie l'aspirateur à sa base », « range l'aspirateur » | **renvoie** le robot à sa base | [aspirateur robot](aspirateur-robot.md) |
| « aspire la cuisine », « nettoie le salon », « fais le ménage ici » | lance le nettoyage d'une **pièce** (nommée ou celle où l'on se trouve) | [aspirateur robot](aspirateur-robot.md) |
