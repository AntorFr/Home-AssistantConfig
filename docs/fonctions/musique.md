<!-- source: package:packages/functions/music_manager.yaml, jinja:music_functions.jinja, jinja:room_functions.jinja -->

# Musique

## But

Diffuser de la musique sur les enceintes des pièces, soit sur instruction explicite (titre demandé, étiquettes choisies), soit selon une **ambiance par défaut** propre à chaque pièce et au moment de la journée.

## Périmètre

La fonction couvre :

- la **lecture, l'arrêt, la pause, la reprise** dans une ou plusieurs pièces, avec variantes basculées,
- le **groupement automatique** des enceintes quand plusieurs pièces sont visées,
- la **musique douce** dans les chambres d'enfants au coucher,
- la **lecture par scan d'étiquette physique** dans les chambres d'enfants,
- le **rafraîchissement** automatique des sélecteurs de morceaux par pièce,
- l'**adaptation automatique du volume** de l'enceinte du salon selon la source en cours.
- la **reconnexion des enceintes Sonos** que Music Assistant ne voit plus.

## Règles de fonctionnement

### Choix du morceau

<!-- source: script:play_mood_music -->

Trois modes, dans l'ordre de priorité :

1. **Par titre** — si un titre est fourni explicitement (paramètre ou sélection dans le sélecteur de morceaux d'une pièce), la maison cherche ce titre dans la bibliothèque.
2. **Par étiquettes** — si au moins une étiquette est fournie (propriétaire, ambiance, contexte, genre, moment, tranche d'âge), la maison choisit aléatoirement un titre correspondant.
3. **Par ambiance de pièce** — si rien n'est fourni, la maison applique l'**ambiance par défaut de la pièce** (voir plus bas) et choisit aléatoirement un titre.

#### Mode de repli

Quand aucun titre ne correspond exactement, un mode de repli détermine si la recherche est élargie :

| Repli | Effet |
|---|---|
| Aucun | Aucun élargissement. Si rien n'est trouvé, rien n'est joué. |
| Progressif (par défaut) | Élargissement progressif des critères. |
| Fort | Élargissement fort des critères. |
| Forcé | Joue un titre du catalogue même sans aucune correspondance. |

#### Étiquettes manipulées

<!-- source: script:play_mood_music -->

Les valeurs des étiquettes acceptées par le moteur de sélection :

| Étiquette | Valeurs |
|---|---|
| Propriétaire | Sébastien, Laurine, Timothée, Émilie, enfants, famille |
| Ambiance | Calme, Concentration, Énergie, Sommeil (« Someil »), chill, focus |
| Contexte | Bain, Cuisine, Travail, Sport |
| Genre | Livre, Récit, ambient, classical, electronic, hip-hop, jazz, pop, rock |
| Moment de la journée | Matin, Après-midi, Soirée, Nuit |
| Tranche d'âge | Adulte, Enfants, Toutes |

### Ambiance par défaut d'une pièce

<!-- source: jinja:music_functions.jinja:music_mood_room -->

Quand aucune étiquette explicite n'est fournie, la pièce détermine elle-même les étiquettes à appliquer.

#### Propriétaire détecté

L'étiquette **propriétaire** est calculée selon les présences :

| Personnes à la maison | Propriétaire utilisé |
|---|---|
| Sébastien et Laurine | famille |
| Sébastien seul | Sébastien |
| Laurine seule | Laurine |
| Aucun des deux | aucun |

#### Bureau

Pour le **bureau** :

- le propriétaire est forcé à **Sébastien** s'il est à la maison ; sinon, le propriétaire général s'applique,
- les étiquettes appliquées dépendent de l'heure :

| Condition | Étiquettes appliquées |
|---|---|
| Jour ouvré, **avant 20 h** | ambiance = Concentration, contexte = Travail |
| Avant 10 h | ambiance = Calme |
| De 10 h à 11 h | ambiance = chill |
| De 11 h au début de soirée | ambiance = Énergie |
| Après le début de soirée | ambiance = Calme |

L'étiquette « not_genre = Récit » est toujours ajoutée pour le bureau (les contenus de type récit sont exclus).

Le « début de soirée » est l'heure de soirée de la [routine de la journée](../routines/journee.md#paramètres-horaires), distincte selon que **demain est un jour travaillé ou non**.

#### Chambres des enfants

| Pièce | Avant l'heure de couvre-feu | Après l'heure de couvre-feu |
|---|---|---|
| Chambre de Timothée | propriétaire = Timothée, tranche d'âge = Enfants | propriétaire = Timothée, tranche d'âge = Enfants, ambiance = Sommeil |
| Chambre d'Émilie | propriétaire = Émilie, tranche d'âge = Enfants | propriétaire = Émilie, tranche d'âge = Enfants, ambiance = Sommeil |

L'**heure de couvre-feu** est définie par un horaire dédié à chaque enfant (voir [couvre-feu individuel](../routines/journee.md#couvre-feu-individuel)), distinct selon que **demain est un jour travaillé ou non**.

#### Toutes les autres pièces

| Condition | Étiquettes appliquées |
|---|---|
| **Mode nuit maison** actif | ambiance = Sommeil |
| Avant 10 h | ambiance = Calme |
| De 10 h à 11 h | ambiance = chill |
| De 11 h au début de soirée | ambiance = Énergie |
| Après le début de soirée | ambiance = Calme |

L'étiquette « not_genre = Récit » est toujours ajoutée pour ces pièces.

### Choix des enceintes pour une zone

<!-- source: script:play_mood_music, jinja:music_functions.jinja:sonos_in_areas, jinja:music_functions.jinja:mass_in_areas, jinja:music_functions.jinja:sonos_not_playing_tv -->

Quand une zone est demandée :

1. la maison liste d'abord les enceintes **Music Assistant** présentes dans cette zone,
2. s'il n'y en a pas, elle prend les enceintes **Sonos** de la zone, en **excluant celles qui jouent la source TV**,
3. s'il y a **plus d'une enceinte**, elle les **groupe** automatiquement avant la lecture,
4. la lecture est ensuite envoyée :
    - via le service **Music Assistant** si l'enceinte principale est gérée par Music Assistant,
    - sinon directement à l'enceinte **Sonos**, qui joue elle-même le titre depuis Spotify. Seuls les titres **rattachés à un compte Spotify** dans la bibliothèque musicale (playlists, podcasts) se jouent ainsi. Pour tout autre titre (livre audio, podcast hors Spotify), la lecture est refusée avec le message « Enceinte indisponible dans Music Assistant ».

Si aucune enceinte de la zone n'est disponible, la lecture est refusée avec le message « Aucune enceinte disponible dans la zone ».

### Alias de zone « RdC »

<!-- source: script:play_mood_music -->

L'alias **« RdC »** (insensible à la casse) est étendu à la liste : **salon, salle à manger, cuisine**. Il peut être combiné avec d'autres pièces dans la même demande.

### Sélecteurs de morceaux par pièce

<!-- source: input_select:music_browser_salon, automation:music_browser_refresh_lists -->

Chaque pièce qui possède un **sélecteur de morceaux** (un sélecteur dont le nom commence par « Music Browser ») est rafraîchie automatiquement :

- la maison construit, pour la pièce, une **liste de 10 titres** correspondant à son ambiance par défaut courante, avec le mode de repli **forcé** (le sélecteur n'est jamais vide tant que la bibliothèque contient des titres),
- le rafraîchissement est déclenché à chaque mise à jour des ambiances de pièces,
- la sélection courante est ramenée à la valeur vide après rafraîchissement,
- choisir un titre dans le sélecteur ne lance pas la lecture : le titre est retenu, puis joué au prochain lancement de musique dans la pièce, par exemple avec le bouton de lecture placé à côté du sélecteur. La sélection est ensuite ramenée à la valeur vide.

### Adaptation automatique du volume du salon

<!-- source: automation:adapte_volume_salon -->

Le volume de l'enceinte du salon s'adapte à la **source** en cours :

- **source télévision** : volume fixé à **0,16**,
- **autre source (musique)** : volume fixé à **0,08**.

Le basculement est automatique à chaque changement de source.

### Réglage du volume

<!-- source: script:play_mood_music -->

Un **volume** optionnel (de 0 à 100 %) permet de fixer le volume de toutes les enceintes de la zone immédiatement **après le lancement de la lecture**. Si le paramètre est absent, le volume n'est pas modifié.

### Modes d'action

<!-- source: script:play_mood_music -->

Outre la lecture, le système accepte les actions suivantes :

| Action | Effet |
|---|---|
| Jouer (par défaut) | Joue un titre selon les règles de choix décrites plus haut. |
| Reprendre | Reprend la lecture sur les enceintes principales de la zone. |
| Pause | Met en pause les enceintes principales de la zone. |
| Arrêter | Arrête les enceintes principales de la zone. |
| Jouer ou arrêter | Joue si rien ne joue, arrête sinon. |
| Jouer ou mettre en pause | Reprend la lecture si rien ne joue (sans choisir de titre), met en pause sinon. |

## Cas particuliers

### Musique douce dans une chambre d'enfant

<!-- source: script:chambre_music_douce -->

Une commande dédiée déclenche, dans la chambre d'Émilie ou de Timothée :

1. la **désactivation** du commutateur de couvre-feu de la chambre **s'il était actif**,
2. le lancement d'un titre étiqueté **propriétaire = enfant correspondant** + **ambiance = Sommeil**, avec **repli « aucun »** (rien ne joue si aucun titre adapté n'existe),
3. le **volume** fixé à la valeur fournie (paramètre optionnel, par défaut **0,3**),
4. l'**arrêt** de la lecture après une **durée paramétrable** (par défaut **20 minutes**),
5. la **réactivation** du commutateur de couvre-feu **s'il avait été désactivé** par cette commande, même si la musique n'a pas pu démarrer (au terme de la même durée).

### Lecture par scan d'étiquette

Deux mécanismes coexistent.

#### Mécanisme par appareil

<!-- source: automation:handle_tag_scan -->

Sur les boîtiers de scan associés aux enceintes des chambres d'Émilie et de Timothée, le scan d'une **étiquette pré-enregistrée dans la liste des playlists** déclenche :

- la lecture sur l'enceinte de la chambre du contenu lié à l'étiquette (playlist Spotify, album, podcast, audiobook…),
- la **lecture aléatoire** activée,
- un **délai de 2 secondes** pendant lequel un nouveau scan est ignoré.

#### Mécanisme par étiquette nommée

<!-- source: automation:handle_tag_scan_new -->

Pour certaines étiquettes nommées explicitement (par exemple « Harry Potter à l'École des Sorciers »), le scan déclenche la lecture du contenu associé sur la **première enceinte Music Assistant** de la zone du boîtier scanné, avec un délai de 2 secondes avant le prochain scan.

### Commandes vocales

<!-- source: intent:MusicTurnOn, intent:MusicTurnOff -->

Les commandes vocales **« lance la musique »** et **« arrête la musique »** acceptent un nom de pièce :

- si **aucune pièce** n'est précisée, la commande s'applique à la **pièce où se trouve l'appareil qui écoute**,
- si la pièce ainsi retenue est le **salon ou la salle à manger**, la commande est étendue au **rez-de-chaussée**,
- sinon, la commande s'applique à cette pièce.

La maison répond en confirmant le titre lancé et la zone concernée. Les phrases reconnues sont récapitulées dans [commandes vocales](commandes-vocales.md#musique).

### Reconnexion des enceintes Sonos

<!-- source: automation:music_assistant_reconnect_sonos, binary_sensor:music_assistant_sonos_perdu, jinja:music_functions.jinja:ma_sonos_status, rest_command:music_assistant_reload_sonos -->

La maison vérifie que Music Assistant voit bien chaque enceinte Sonos :

- une enceinte est considérée **perdue** quand elle répond normalement à la maison mais reste indisponible pour Music Assistant,
- après **10 minutes** dans cet état, la maison demande à Music Assistant de **reconnecter toutes les enceintes Sonos**,
- la demande attend tant que Music Assistant **joue de la musique sur une enceinte Sonos**, car la reconnexion couperait la lecture,
- la vérification est refaite toutes les **15 minutes** tant qu'une enceinte reste perdue, avec au plus **une reconnexion par heure**.

## Utilisée par

- toutes les [pièces](../pieces/) équipées d'enceintes,
- les [routines des enfants](../routines/enfants.md),
- la fonction [notifications](notifications.md).
