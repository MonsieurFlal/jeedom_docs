---
title: jeeMyVaillant pour Jeedom
---

# jeeMyVaillant pour Jeedom

<img src="https://raw.githubusercontent.com/MonsieurFlal/plugin-jeemyvaillant/beta/plugin_info/jeemyvaillant_icon.png" alt="Icône jeeMyVaillant" width="80">

**Votre ECS et votre chauffage Vaillant dans Jeedom**, via le compte myVAILLANT.
Les équipements et commandes disponibles dépendent de votre installation.

> **Version beta :** vérifiez les changements dans l'application myVAILLANT,
> notamment avant d'utiliser le pilotage dans vos scénarios.

## 1. Installer et connecter

**Prérequis :** Jeedom 4.5+, Debian 12 ou 13, Python 3.10+, un compte
myVAILLANT avec une installation compatible et une connexion Internet.

1. Installez et activez **jeeMyVaillant**.
2. Dans sa configuration, installez les **dépendances** et attendez le statut OK.
3. Saisissez l'e-mail, le mot de passe et le pays du compte en anglais
   (`france`, `belgium`…). Enregistrez.
4. Ouvrez la page du plugin et cliquez sur **Synchroniser** :
   les équipements sont créés automatiquement.

Conservez de préférence l'actualisation à **30 minutes** pour limiter les appels.
Le cron Jeedom vérifie toutes les 5 minutes si une lecture est due : il ne lit
pas systématiquement le cloud. Le réglage **Désactivée** arrête uniquement
l'actualisation automatique.

## 2. Lire et piloter

Ouvrez un équipement, puis son onglet **Commandes**. Les informations sont
utilisables dans vos scénarios Jeedom.

| Équipement | Fonctions disponibles selon le matériel |
|---|---|
| **ECS** | Température, consigne, mode ; arrêt, manuel, programmé, réglage de consigne et boost. |
| **Zone de chauffage** | Température ambiante, mode ; consigne temporaire et annulation, changement de mode. |
| **Installation, appareil, circuit, ventilation** | Informations et états fournis par le cloud. |

**Actualiser** relit tous les équipements du compte. Une donnée absente conserve
sa dernière valeur connue : vérifiez sa date de collecte.

**À retenir :** le mode arrêt n'est pas une coupure électrique. Annulez un
*quick veto* actif avant de changer le mode chauffage. La consigne temporaire
dure par défaut 3 heures, avec une plage de 5–30 °C par pas de 0,5 °C.
Une fonction spéciale peut empêcher une action ; un état « standby » ne suffit
pas à déterminer si le brûleur fonctionne.

## 3. Modifier les horaires

L'onglet **Programmation** est disponible sur les ECS et zones compatibles.

1. Ajoutez ou retirez les plages de chaque jour, dans l'ordre et sans chevauchement.
   Utilisez **24:00** pour une fin de journée.
2. Cliquez sur **Envoyer le programme** ou **Sauvegarder** en haut de la page.
3. Attendez la confirmation : le programme relu s'affiche dans Jeedom.

> L'envoi remplace **toute la semaine**, sans changer le mode.
> Les consignes des plages de chauffage peuvent rester vides si le matériel
> le permet, ou être réglées de 5 à 30 °C par pas de 0,5 °C.

Si la réception tarde, vos saisies sont conservées. **Vérifier la réception**
relit seulement la programmation, sans nouvel envoi. En cas de conflit avec
une modification dans l'application, vérifiez le programme courant avant de
confirmer son remplacement.

Après une mise à jour du plugin, cliquez une fois sur **Synchroniser** pour
initialiser cette vérification. Contrôlez aussi le résultat dans myVAILLANT ;
la correspondance des horaires aux changements d'heure reste à vérifier.

## 4. Comprendre une erreur

| Situation | Que faire ? |
|---|---|
| Connexion impossible | Vérifiez les dépendances, les identifiants, le pays et Internet. |
| HTTP 403 | Attendez la pause préventive de **30 minutes**. Ce n'est pas une preuve de quota dépassé. |
| HTTP 429 | Attendez **au moins 3 heures**, ou le délai plus long demandé par le cloud. |
| Action acceptée mais non confirmée | Vérifiez myVAILLANT ; pour les horaires, utilisez **Vérifier la réception**. |

Les pauses bloquent aussi les actions et lectures manuelles.
**Actualiser le statut** consulte uniquement Jeedom, sans appel cloud.
Le quota restant est inconnu : évitez les essais rapprochés.

Pour le détail, consultez le journal **`jeemyvaillant`**, en niveau debug si
nécessaire. Retirez toute donnée sensible avant de le partager.

---

Le plugin utilise [myPyllant](https://github.com/signalkraft/myPyllant), une
bibliothèque communautaire non affiliée à Vaillant. Il dépend d'une API cloud
non officielle ; aucun accès local n'est proposé. L'ancien plugin
`ecs_vaillant` n'est pas migré automatiquement.

[Changelog beta](changelog_beta) · [Changelog stable](changelog)
