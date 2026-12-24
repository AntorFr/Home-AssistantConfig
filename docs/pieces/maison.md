<!-- source: package:packages/areas/maison.yaml -->

# Maison — réglages globaux

## Présentation

Cette page regroupe les **réglages globaux à toute la maison** qui ne sont pas rattachés à une pièce particulière.

## Comportements automatiques

### Ambiance de la maison

<!-- source: input_select:maison_ambiance, automation:change_ambiance_maison, script:change_tx_ultimate_night_effect -->

Un sélecteur **« Ambiance maison »** permet de choisir l'ambiance globale, parmi :

| Ambiance | Effet |
|---|---|
| **Normal** | Thème des interrupteurs tactiles : **Default** |
| **Noël** | Thème des interrupteurs tactiles : **Christmas** ; décor de Noël sur l'écran de veille des tablettes et sur les horloges à LED ; guirlandes du jardin, sapin et guirlande de la salle à manger pilotés automatiquement |
| **Réveillon** | Thème des interrupteurs tactiles : **Explore the Stars** ; guirlandes du jardin, sapin et guirlande de la salle à manger pilotés automatiquement |
| **Halloween** | Thème des interrupteurs tactiles : **Halloween** ; décor Halloween sur l'écran de veille des tablettes et sur les horloges à LED |

Ce réglage agit sur le **thème de tous les interrupteurs tactiles** de la maison (couleurs, effets, sons) et sur le sélecteur **« Ambiance »** de chaque tablette murale et de chaque horloge à LED (chambre d'Émilie, bibliothèque de Timothée) :

- **tablettes** :
    - en Halloween, leur horloge de veille se décore (citrouille, chauves-souris, fantôme) et leurs écrans passent en violet nuit, heure et onglet actif en orange. Si le clic tactile est activé, un appui sur l'écran fait le bruit d'os des interrupteurs ;
    - en Noël, leurs écrans passent en bleu nuit d'hiver, heure dorée et onglet actif en rouge. L'horloge de veille se décore d'un sapin aux boules qui changent de couleur, d'un cadeau et de flocons qui tombent. Sous la date, elle compte les jours jusqu'à Noël, puis affiche « C'est ce soir ! » le 24 décembre et « Joyeux Noël ! » le 25. Si le clic tactile est activé, un appui sur l'écran fait sonner la clochette des interrupteurs ;
- **horloges à LED**, en mode « Heure » :
    - en Halloween, une citrouille éclairée à la bougie remplace l'icône d'horloge. Toutes les une à deux minutes, un personnage passe sur l'heure : un fantôme, une chauve-souris, une araignée au bout de son fil, une sorcière sur son balai, ou deux yeux verts à la place des deux-points ;
    - en Noël, un sapin dont les guirlandes changent de couleur remplace l'icône d'horloge. Toutes les une à deux minutes, quelque chose passe sur l'heure : le traîneau du Père Noël, une chute de neige, une guirlande qui s'allume au-dessus de l'heure, une étoile filante, ou un bonhomme de neige.

  L'heure garde la couleur donnée par la [routine des enfants](../routines/enfants.md). Quand l'horloge est baissée (heure du coucher), elle reste sobre.

<!-- source: automation:jardin_xmas-light_auto, script:routine_morning_all_light_turn_on, script:routine_night_all_light_turn_off, script:routine_all_light_turn_off -->

Les ambiances **Noël** et **Réveillon** commandent aussi les décorations lumineuses :

- les **guirlandes du jardin** s'allument dès que l'ambiance passe à Noël ou à Réveillon s'il fait nuit et que la maison n'est pas en absence, puis chaque soir ; elles s'éteignent dès que l'ambiance passe à une autre (détail dans la page du [jardin](jardin.md#guirlandes-de-noël)) ;
- le **sapin** s'allume avec la [routine du matin](../routines/journee.md#déroulé-du-matin) et au [retour](../routines/depart.md#lumières-de-noël) ; il s'éteint au [coucher](../routines/journee.md#déroulé-du-coucher) et au [départ](../routines/depart.md#mise-hors-tension-des-appareils-électriques) ;
- la **guirlande de la salle à manger** s'allume avec la [routine du matin](../routines/journee.md#déroulé-du-matin) et au [retour](../routines/depart.md#lumières-de-noël) ; elle s'éteint avec les autres éclairages de la salle à manger, au [coucher](../routines/journee.md#déroulé-du-coucher) et au [départ](../routines/depart.md#extinction-des-éclairages), quelle que soit l'ambiance.
