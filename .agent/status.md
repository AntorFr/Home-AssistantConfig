# Status — Home-AssistantConfig
> MàJ : 2026-12-13

**État :** configuration Home Assistant de la maison en service ; nouveau pilotage de la batterie photovoltaïque (panneaux solaires branchés le 2026-12-13) écrit sur le serveur, en attente de rechargement ; chantier musique-sonos prêt dans sa worktree : secours par le Sonos seul (Spotify uniquement) et reconnexion automatique des Sonos perdus par Music Assistant.

**Prochaines étapes :**
- [ ] Créer le jeton longue durée Music Assistant et l'ajouter à secrets.yaml (`music_assistant_api_token`)
- [ ] Passer à Music Assistant 2.11 stable, déclarer la prise de chaque Sonos comme son alimentation, puis juger si le filet de reconnexion reste utile
- [ ] Switch réseau du salon coupé chaque nuit avec les Sonos : identifier sa prise
- [ ] Batterie photovoltaïque : observer un jour ensoleillé ce que fait la sortie quand la batterie est sous sa charge minimale (soleil vers la maison ou recharge d'abord)
