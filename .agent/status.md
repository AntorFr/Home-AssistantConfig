# Status — Home-AssistantConfig
> MàJ : 2026-12-31

**État :** configuration Home Assistant de la maison en service ; « ouvre / ferme » + pièce agit à la voix sur tous les ouvrants de la pièce, portes de garage comprises (2026-12-31) ; documentation comparée à toute la configuration et corrigée (2026-12-24) ; étiquettes « éteint la nuit / absent / en mode rouge » appliquées à tous les types d'appareils, sapin rallumé au retour (2026-12-24) ; guirlande de la salle à manger rallumée le matin avec le sapin en ambiance Noël ou Réveillon (2026-12-19) ; pilotage de la batterie photovoltaïque en service depuis le 2026-12-13 (4 panneaux branchés le 2026-12-16), production solaire déclarée au tableau de bord Énergie ; chantier musique-sonos prêt dans sa worktree : secours par le Sonos seul (Spotify uniquement) et reconnexion automatique des Sonos perdus par Music Assistant.

**Prochaines étapes :**
- [ ] Créer le jeton longue durée Music Assistant et l'ajouter à secrets.yaml (`music_assistant_api_token`)
- [ ] Passer à Music Assistant 2.11 stable, déclarer la prise de chaque Sonos comme son alimentation, puis juger si le filet de reconnexion reste utile
- [ ] Switch réseau du salon coupé chaque nuit avec les Sonos : identifier sa prise
- [ ] Batterie photovoltaïque : vérifier en vrai un jour rouge (décharge répartie jusqu'à 22 h) et la recharge de la nuit qui le précède
- [ ] Corriger les défauts de configuration trouvés en relisant la doc (la doc décrit déjà le comportement voulu) :
  - alerte batteries faibles qui ne part jamais (`battery_monitor.yaml`, variables perdues dans une boucle)
  - messages vocaux aux enfants jamais délivrés, mode silence toujours vu comme actif (`notification.yaml`, script `sayto`)
  - heure de réveil des enfants du week-end ignorée (`day.yaml`, `routine_children_morning`)
  - sonnette jouée dans le bureau même en réunion (`portail.yaml`)
  - 9 tentatives au lieu de 10 (`energy_monitor.yaml`, `retry.yaml` pour les serrures)
