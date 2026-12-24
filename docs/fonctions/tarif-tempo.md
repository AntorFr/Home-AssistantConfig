<!-- source: package:packages/integrations/linky.yaml, package:packages/routines/scripts.yaml -->

# Tarif Tempo et période tarifaire

## But

Exposer les **informations tarifaires** issues du compteur Linky et permettre à la maison d'**adapter son comportement** aux périodes coûteuses, en particulier pour la réalimentation des prises au retour et le matin.

## Périmètre

- la **couleur du jour Tempo** (bleu, blanc, rouge), fournie par le compteur Linky,
- la **couleur du lendemain**, fournie par RTE,
- la **période tarifaire** courante (heures pleines / heures creuses), avec un planning de secours en cas d'indisponibilité de la donnée Linky,
- l'**utilisation** de ces informations dans les routines de retour et du matin, pour choisir les prises à rallumer.

## Règles de fonctionnement

### Période tarifaire (HP / HC)

<!-- source: template:sensor:teleinfo_periode_tarifaire, schedule:backup_hp_schedule -->

La maison expose un indicateur **« Période tarifaire »** qui prend la valeur **HP** (heure pleine) ou **HC** (heure creuse).

- Si le compteur Linky fournit une valeur valide (HP ou HC), c'est cette valeur qui est utilisée.
- **Sinon**, la maison utilise un **planning de secours** : tous les jours de la semaine, l'indicateur est **HP entre 6h et 22h** et **HC le reste du temps**.

La maison indique en permanence si la valeur vient du compteur ou du planning de secours.

### Couleur du jour Tempo

La couleur du jour Tempo (bleu, blanc, rouge) est fournie directement par le compteur Linky. Elle n'est pas calculée par la maison.

### Couleur du lendemain

<!-- source: automation:energie_change_tarif, automation:energie_solarflow_pilotage, script:heating_house_thermostat_home -->

La couleur Tempo du **lendemain** est fournie par **RTE**, et non par le compteur Linky. C'est elle qui décide de la préparation d'un jour rouge pendant la nuit : [préchauffage et résistance d'appoint](chauffage.md), [recharge des batteries](suivi-energie.md), [chauffage d'appoint du bureau](../pieces/bureau.md#chauffage-dappoint-automatique).

### Prises rallumées au retour et le matin

<!-- source: script:routine_all_power_device_on -->

Lors de la routine de retour et de la [routine du matin](../routines/journee.md#déroulé-du-matin), la maison réalimente les prises portant l'étiquette interne **« à allumer par défaut »**. Si la **journée Tempo en cours est rouge** **et** que la maison est en **heure pleine** à ce moment :

- la maison **n'allume pas** les prises portant en plus l'étiquette **« à couper en jour rouge »**,
- toutes les autres prises « à allumer par défaut » sont rallumées normalement.

Dans tous les autres cas (jour bleu, jour blanc, ou jour rouge en heure creuse), toutes les prises « à allumer par défaut » sont rallumées sans exception.

### Orchestration automatique aux transitions Tempo Rouge

L'arrivée et la fin d'un **jour rouge Tempo** déclenchent une orchestration automatique de la maison (chauffage, eau chaude, batterie de stockage du garage, prises non essentielles). Cette orchestration est décrite en détail dans la fonction [suivi de l'énergie](suivi-energie.md).

## Utilisée par

- la routine de [départ](../routines/depart.md) — choix des prises rallumées au retour,
- la routine de la [journée](../routines/journee.md) — même choix le matin,
- la fonction [suivi de l'énergie](suivi-energie.md) — orchestration des équipements lors des transitions Tempo Rouge.
