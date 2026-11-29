<!-- source: package:packages/system/mqtt_monitor.yaml, package:packages/system/system_monitor.yaml -->

# Supervision technique

## But

Alerter quand le **portail** se déconnecte, quand un **nouvel appareil** se présente et quand Home Assistant **redémarre**, pour qu'une indisponibilité matérielle ne passe pas inaperçue.

## Périmètre

- alerte spécifique sur la **déconnexion du portail**,
- notification de **nouveaux appareils** détectés sur le réseau,
- notification de **redémarrage** de Home Assistant.

## Règles de fonctionnement

### Alerte de déconnexion du portail

<!-- source: automation:system_gate_notification -->

Quand le portail passe à l'état **« indisponible »** pendant **1 minute consécutive**, une **double notification** est envoyée (canal général + téléphone de Sébastien) :

> Alerte Portail — Portail déconnecté

### Découverte d'un nouvel appareil

<!-- source: automation:system_notification_new_device -->

Quand Home Assistant **découvre un nouvel appareil** (typiquement quand un téléphone, une montre, une machine se présente pour la première fois), une notification est envoyée sur le téléphone de Sébastien :

> Nouvel appareil — Home Assistant a découvert un nouvel appareil : _\<identifiant de l'appareil>_

### Redémarrage de Home Assistant

<!-- source: automation:system_notification_restart -->

À chaque démarrage de Home Assistant, une notification est envoyée sur le téléphone de Sébastien :

> Home Assistant a redémarré.

## Utilisée par

- la fonction [portail](portail.md) — l'alerte de déconnexion du portail s'ajoute à ses propres alertes fonctionnelles.
