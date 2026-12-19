# Status — Home-AssistantConfig
> MàJ : 2026-12-19

**État :** configuration Home Assistant de la maison en service ; guirlande de la salle à manger rallumée le matin avec le sapin en ambiance Noël ou Réveillon (2026-12-19) ; pilotage de la batterie photovoltaïque en service depuis le 2026-12-13 (4 panneaux branchés le 2026-12-16), production solaire déclarée au tableau de bord Énergie ; chantier musique-sonos prêt dans sa worktree : secours par le Sonos seul (Spotify uniquement) et reconnexion automatique des Sonos perdus par Music Assistant.

**Prochaines étapes :**
- [ ] Créer le jeton longue durée Music Assistant et l'ajouter à secrets.yaml (`music_assistant_api_token`)
- [ ] Passer à Music Assistant 2.11 stable, déclarer la prise de chaque Sonos comme son alimentation, puis juger si le filet de reconnexion reste utile
- [ ] Switch réseau du salon coupé chaque nuit avec les Sonos : identifier sa prise
- [ ] Batterie photovoltaïque : vérifier en vrai un jour rouge (décharge répartie jusqu'à 22 h) et la recharge de la nuit qui le précède
