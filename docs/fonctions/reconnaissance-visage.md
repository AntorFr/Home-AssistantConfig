<!-- source: package:packages/integrations/unifi_protect.yaml -->

# Reconnaissance de visage

## But

Savoir qu'**Émilie ou Timothée est à la maison** à partir d'une **détection de visage** sur les caméras : les enfants n'ont pas de téléphone suivi par la maison.

## Périmètre

La reconnaissance de visage s'appuie sur les **caméras Unifi Protect** de la maison. Quatre visages sont reconnus : **Sébastien**, **Laurine**, **Émilie** et **Timothée**.

## Règles de fonctionnement

### Indicateurs de visage détecté

<!-- source: template:binary_sensor:Visage Sébastien, template:binary_sensor:Visage Laurine, template:binary_sensor:Visage Émilie, template:binary_sensor:Visage Timothée -->

Quatre indicateurs **« Visage \<prénom> »** s'allument quand le système Unifi détecte le visage correspondant. Chaque indicateur est **automatiquement éteint au bout de 10 secondes** sans nouvelle détection.

### Mise à jour de la position des personnes

<!-- source: automation:integration_unifi_protect_face_detection, template:device_tracker:presence_emilie, template:device_tracker:presence_timothee -->

À chaque événement de reconnaissance, pour **chaque visage** présent dans l'événement :

- **Émilie** ou **Timothée** : l'enfant passe **« à la maison »** (voir [position des enfants](presence.md#position-des-enfants)),
- **Sébastien** ou **Laurine** : un traceur dédié est mis à jour, sans effet sur leur position, qui vient de leurs appareils personnels.

## Utilisée par

- la fonction [présence](presence.md) — un enfant « à la maison » compte pour l'indication « Quelqu'un à la maison », qui pilote notamment la routine de [départ](../routines/depart.md).
