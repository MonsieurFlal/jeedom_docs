---
title: Changelog — MCZ Maestro+
permalink: /plugin-mcz_maestro_plus/fr_FR/changelog
---

# Changelog — MCZ Maestro+

## 1.0.0

Première version stable du plugin.

- Connexion au cloud MCZ Maestro+, découverte des poêles et synchronisation des
  équipements et commandes annoncés par leur modèle.
- Actualisation automatique des informations chaque minute et commande
  **Rafraîchir** pour une lecture immédiate.
- Commandes conditionnelles pour le marche/arrêt, la consigne, les modes,
  Start/Stop, le programmateur, la puissance, les températures T1/T2,
  l’acquittement d’alarme et la synchronisation de l’horloge.
- Réglages Start/Stop : délais de 0 à 30 minutes par pas de 5, hystérésis de 0
  à 10 °C par pas de 1, dans les limites déclarées par le modèle.
- Export du modèle MCZ pour diagnostiquer les capacités et commandes d’un poêle.
- Identifiants MCZ protégés par le chiffrement natif Jeedom et alertes de
  polling limitées pour éviter les messages répétés lors d’incidents temporaires.
