<!-- source: package:packages/functions/vacances_scolaires.yaml -->

# Vacances scolaires

## But

Mettre à disposition de la maison l'information « **est-on en vacances scolaires ou en jour férié aujourd'hui ?** » et « demain ? », pour adapter les routines des enfants (lever, coucher, fermeture des volets en semaine).

## Périmètre

Les vacances scolaires utilisées sont celles de la **zone correspondant à Nantes**, fournies par le portail open data de l'Éducation nationale. La maison consulte cette source toutes les **30 minutes**.

## Règles de fonctionnement

### Source des dates

<!-- source: sensor:vacances_scolaires -->

La maison récupère, depuis le calendrier officiel publié en ligne par l'Éducation nationale, l'épisode de vacances **suivant ou en cours** pour la zone de Nantes. Elle expose en lecture :

- la **date de début** et la **date de fin** de cet épisode,
- une **description courte** de l'épisode (par exemple « Vacances de la Toussaint »).

L'indicateur principal est une chaîne au format :

- pendant une période de vacances : « _\<description>_ jusqu'au _\<date de fin>_ »,
- en dehors d'une période : « prochaines : _\<description>_ _\<date de début>_ ».

### Indicateur du jour

<!-- source: template:binary_sensor:vacances_scolaires_aujourdhui, template:binary_sensor:school_holliday_active -->

Deux indicateurs distincts pour la journée courante :

| Indicateur | Sens |
|---|---|
| **Vacances scolaires aujourd'hui** | la journée courante est dans la période de vacances **ou** est un jour non travaillé (week-end, jour férié) |
| **Vacances actives** | la journée courante est strictement dans la période de vacances scolaires |

Le premier indicateur est celui utilisé par les routines pour décider si les contraintes scolaires s'appliquent ; le second sert à l'affichage du nom des vacances sur le tableau de bord.

### Indicateur de demain

<!-- source: template:binary_sensor:vacances_scolaires_demain -->

Un indicateur **« vacances scolaires demain »** est vrai si **demain** est dans la période de vacances **ou** est un jour non travaillé. Il est utilisé pour décider la fermeture automatique des volets des chambres des enfants la veille au soir, pour choisir la version semaine ou week-end des horaires du soir (retour au calme, coucher, couvre-feux, heure de nuit), et pour caler l'heure de coucher utilisée par la climatisation des chambres.

## Utilisée par

- les routines des [enfants](../routines/enfants.md) — l'horloge d'Émilie ne s'allume pas le matin et les rappels vocaux du départ pour l'école sont coupés pendant les vacances et les jours non travaillés,
- la routine de la [journée](../routines/journee.md) — choix des horaires du matin et du soir, fermeture des volets des chambres des enfants les veilles d'école,
- la fonction [climatisation](climatisation.md) — heure de coucher des chambres des enfants et de la chambre d'amis.
