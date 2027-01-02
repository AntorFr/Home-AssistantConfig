# Status — Home-AssistantConfig
> MàJ : 2027-01-02

**État :** configuration Home Assistant de la maison en service ; « ouvre / ferme » + pièce agit à la voix sur tous les ouvrants de la pièce, portes de garage comprises (2026-12-31) ; documentation comparée à toute la configuration et corrigée (2026-12-24) ; étiquettes « éteint la nuit / absent / en mode rouge » appliquées à tous les types d'appareils, sapin rallumé au retour (2026-12-24) ; guirlande de la salle à manger rallumée le matin avec le sapin en ambiance Noël ou Réveillon (2026-12-19) ; pilotage de la batterie photovoltaïque en service depuis le 2026-12-13 (4 panneaux branchés le 2026-12-16), production solaire déclarée au tableau de bord Énergie ; chantier musique-sonos prêt dans sa worktree : secours par le Sonos seul (Spotify uniquement) et reconnexion automatique des Sonos perdus par Music Assistant.

**Prochaines étapes :**
- [ ] Créer le jeton longue durée Music Assistant et l'ajouter à secrets.yaml (`music_assistant_api_token`)
- [ ] Passer à Music Assistant 2.11 stable, déclarer la prise de chaque Sonos comme son alimentation, puis juger si le filet de reconnexion reste utile
- [ ] Switch réseau du salon coupé chaque nuit avec les Sonos : identifier sa prise
- [ ] Batterie photovoltaïque : vérifier en vrai un jour rouge (décharge répartie jusqu'à 22 h) et la recharge de la nuit qui le précède
- [ ] Mettre en service la correction des 5 défauts trouvés en relisant la doc (branche `defauts-relecture`, templates testés sur les données réelles) : alerte batteries, messages vocaux aux enfants, réveil des enfants le week-end, sonnette du bureau en réunion, 10 tentatives ; en plus : aucune annonce vocale au bureau en réunion (messages et « À table » sur le téléphone), notification de sonnette sans les 30 s d'attente. À essayer en vrai ensuite : sonnette et « À table » en mode réunion, « dis à Émilie… »
