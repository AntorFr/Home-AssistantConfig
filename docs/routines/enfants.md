<!-- source: package:packages/routines/children.yaml -->

# Routines des enfants

## But

Adapter les **veilleuses** des chambres d'Émilie et de Timothée au moment de la journée, et **rappeler à l'oral** l'heure du départ pour l'école.

## Périmètre

Ces routines réagissent aux **phases de la journée** et à l'**heure de nuit** (voir [routine de la journée](journee.md)) plutôt qu'à des horaires propres. Elles ne décident pas elles-mêmes du coucher des enfants — elles s'alignent sur les bascules de phase déclenchées par la journée.

Trois comportements indépendants :

- la **veilleuse de Timothée** (ourson lumineux),
- l'**horloge d'Émilie** (matrice LED),
- les **rappels vocaux** du départ matinal pour l'école.

## Veilleuse de Timothée

<!-- source: automation:routine_daylight_light, automation:routine_night_time, script:routine_night_all_light_turn_off -->

La veilleuse de la chambre de Timothée évolue selon la phase de la journée :

| Moment déclencheur | Effet sur la veilleuse |
|---|---|
| Soirée (début de soirée) | allumée à **100 %**, en mode dynamique automatique : un effet lumineux tiré au hasard, remplacé par un autre toutes les **45 secondes** |
| Soirée - retour au calme | passe à **50 %**, mode dynamique automatique. Si le **plafonnier de la chambre** est allumé, son intensité est ramenée à **30 %** |
| Soirée - enfants couché | passe à **10 %** |
| [Heure de nuit](journee.md#heure-de-nuit-couché-des-parents) (horaire réglé, indépendant du mode nuit) | passe à **8 %** en **rouge fixe** (pour ne pas perturber le sommeil mais permettre un repérage en cas de réveil) |
| Activation du mode nuit de la maison | **éteinte**, avec les autres lumières de la chambre |
| Matin - reveil enfants | aucune action |

Si le mode nuit s'active avant l'heure de nuit, la veilleuse s'éteint, puis se rallume en rouge à l'heure de nuit.

## Horloge d'Émilie

<!-- source: automation:routine_emilie_clock -->

L'horloge LED de la chambre d'Émilie évolue selon la phase de la journée :

| Phase déclencheuse | Effet sur l'horloge |
|---|---|
| Soirée (début de soirée) | allumée à **100 %** en **orange** |
| Soirée - retour au calme | passe à **50 %** en **rouge**. Si le **plafonnier de la chambre** est allumé, son intensité est ramenée à **10 %** |
| Soirée - enfants couché | passe à **10 %** en **rouge** |
| Nuit (parents couchés) | **éteinte** |
| Matin - reveil enfants | en **jour scolaire uniquement** : allumée à **100 %** en **blanc**. En vacances ou jour non travaillé, l'horloge n'est pas allumée |

L'horloge réagit aussi aux événements de **départ** et de **retour** de la maison, sans action particulière définie pour ces deux événements.

## Rappels vocaux du départ pour l'école

<!-- source: automation:routine_children_bus_time_warning -->

À l'approche d'un événement du **calendrier des notifications du matin**, la maison émet une annonce vocale dans les pièces des enfants et la salle à manger.

Les annonces sont émises à **5 instants** précis avant chaque événement du calendrier :

- **30 minutes** avant,
- **15 minutes** avant,
- **10 minutes** avant,
- **5 minutes** avant,
- **au moment** de l'événement.

Le contenu et le formatage des annonces (« événement dans X minutes » ou « c'est l'heure de l'événement ») sont gérés par la fonction [notifications](../fonctions/notifications.md#annonce-de-départ-pour-un-événement). Les enceintes utilisées sont celles de la **chambre d'Émilie**, de la **chambre de Timothée** et de la **salle à manger**.

Les événements dont le nom contient « école » ne sont **pas annoncés** pendant les [vacances scolaires](../fonctions/vacances-scolaires.md) ni les jours non travaillés. Les autres événements du calendrier (départ au centre de loisirs par exemple) restent annoncés toute l'année.

## Pièces et fonctions impliquées

- [Routine de la journée](journee.md) — c'est elle qui fait évoluer les phases auxquelles ces routines réagissent.
- [Notifications](../fonctions/notifications.md) — pour les annonces de bus.
- [Musique](../fonctions/musique.md#musique-douce-dans-une-chambre-denfant) — coordination avec le couvre-feu et la musique douce de coucher.
