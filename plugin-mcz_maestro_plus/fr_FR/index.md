---
title: MCZ Maestro+ pour Jeedom
---

# MCZ Maestro+ pour Jeedom

Ce guide accompagne l’installation et l’utilisation du plugin, étape par étape.
Il s’adresse aussi aux personnes qui découvrent Jeedom.

[Voir le changelog](changelog)

## À quoi sert ce plugin ?

Le plugin relie Jeedom au compte utilisé dans l’application **MCZ Maestro+**.
Il découvre les poêles rattachés au compte, récupère leurs informations et
propose les commandes compatibles avec le modèle de chaque poêle.

La connexion se fait directement entre Jeedom et le cloud MCZ. Home Assistant,
MQTT, jMQTT et Docker ne sont pas nécessaires. En revanche, le poêle doit être
accessible par le service cloud MCZ : ce plugin ne le pilote pas en réseau
local.

Les commandes disponibles dépendent du modèle déclaré par MCZ. Deux poêles
peuvent donc ne pas afficher exactement les mêmes commandes.

## Avant de commencer

Il vous faut :

- Jeedom 4.4 ou une version ultérieure ;
- un poêle MCZ compatible Maestro+ déjà associé à l’application MCZ ;
- l’adresse e-mail et le mot de passe du compte MCZ ;
- un accès Internet depuis Jeedom et l’extension PHP cURL.

Aucun démon ni paquet supplémentaire n’est à installer.

## Installer le plugin depuis GitHub

Dans Jeedom, ouvrez **Plugins → Gestion des plugins → Installer depuis
GitHub**, puis renseignez les informations suivantes :

| Champ | Valeur |
|---|---|
| Identifiant logique du plugin | `mczmaestro` |
| Utilisateur ou organisation | `MonsieurFlal` |
| Nom du dépôt | `plugin-mcz_maestro_plus` |
| Branche | `Stable` |
| Token | Laisser vide si le dépôt est public |

Lancez l’installation, puis activez le plugin si Jeedom ne le fait pas
automatiquement. `mczmaestro` est l’identifiant Jeedom du plugin ; ce n’est
pas le nom du dépôt GitHub.

La branche `Stable` fournit la version stable 1.0.0. La branche `beta` est
réservée aux essais et peut évoluer avant Stable.

## Première configuration

### 1. Enregistrer le compte MCZ

Ouvrez **Plugins → Gestion des plugins → MCZ Maestro+ → Configuration**.
Saisissez l’adresse e-mail et le mot de passe utilisés dans l’application MCZ,
puis cliquez sur le bouton d’enregistrement standard de Jeedom.

Ce ne sont pas vos identifiants Jeedom. Ils sont stockés avec le chiffrement
natif de Jeedom et le plugin ne les écrit pas dans ses logs.

### 2. Découvrir les poêles

Ouvrez **Plugins → Énergie → MCZ Maestro+**, puis cliquez sur
**Synchroniser**.

Le plugin se connecte au compte MCZ, recherche les poêles et crée un équipement
Jeedom pour chacun d’eux. Le résultat indique combien ont été créés et combien
étaient déjà présents. Si la synchronisation échoue, consultez le log
`mczmaestro` dans **Analyse → Logs** et vérifiez les identifiants.

Vous pouvez relancer **Synchroniser** après une mise à jour ou si des commandes
manquent. La synchronisation ajoute les commandes disponibles sans supprimer
vos équipements ni vos commandes personnalisées.

### 3. Ouvrir la page du poêle

Sur la page MCZ Maestro+, cliquez sur la tuile correspondant à votre poêle.
Vous trouverez les réglages généraux de l’équipement dans l’onglet
**Équipement** et la liste des mesures et actions dans **Commandes**.

Certaines commandes sont masquées du tableau de bord au départ. Elles restent
dans la liste **Commandes** ; activez **Afficher** pour les faire apparaître
sur le tableau de bord Jeedom.

## Comprendre et utiliser les commandes

### Mesures et état du poêle

Les commandes d’information affichent les valeurs que le cloud MCZ renvoie,
par exemple :

- température ambiante et consigne ;
- état détaillé et mode en cours ;
- état marche/arrêt et Start/Stop ;
- état du programmateur ;
- vitesse du ventilateur, puissance, alarme ;
- température des fumées ;
- délais Start/Stop et hystérésis.

Toutes ces informations ne sont pas forcément disponibles pour chaque modèle
ou dans chaque réponse du cloud. Une valeur manquante n’est pas remplacée par
zéro : Jeedom conserve la dernière valeur connue.

### Actualisation automatique et bouton « Rafraîchir »

Pour chaque équipement activé, Jeedom interroge le cloud MCZ automatiquement
**une fois par minute**. Le bouton **Rafraîchir** dans la liste des commandes
lance une lecture immédiate, sans attendre le prochain passage automatique.

La lecture ne garantit pas que tous les champs possibles du poêle soient
renvoyés. Elle met à jour les commandes correspondant aux informations
effectivement présentes dans la réponse MCZ.

### Commandes de pilotage

Lorsque le modèle déclare la fonction correspondante, la synchronisation peut
créer les actions suivantes :

| Action dans Jeedom | À quoi elle sert |
|---|---|
| **Allumer / Éteindre** | Demander la marche ou l’arrêt du poêle |
| **Modifier la consigne** | Régler la température ambiante cible |
| **Mode manuel, auto, confort, overnight ou turbo** | Choisir un mode proposé par le modèle |
| **Activer / Désactiver le StartStop** | Activer ou arrêter la régulation Start/Stop |
| **Activer / Désactiver le programmateur** | Activer ou désactiver le calendrier déjà réglé dans l’application MCZ |
| **Modifier la température T1 / T2** | Régler les températures d’abaissement et de confort du programmateur |
| **Modifier la puissance manuelle** | Choisir un niveau de puissance si le poêle le permet |
| **Acquitter l’alarme** | Envoyer la commande d’acquittement au poêle |
| **Synchroniser la date et l’heure** | Envoyer au poêle l’heure de Jeedom |

Les boutons d’allumage et d’arrêt sont des commandes distinctes. Choisissez
explicitement l’action souhaitée : ne les utilisez pas comme un bouton
marche/arrêt à bascule.

Les curseurs de consigne, T1 et T2 sont normalement limités à 5–40 °C par pas
de 0,5 °C. La puissance manuelle utilise les niveaux 1 à 5. Les valeurs
réellement proposées peuvent être restreintes par le modèle du poêle.

Le réglage du programmateur dans l’application MCZ (jours et heures) n’est pas
éditable depuis Jeedom : le plugin permet seulement d’activer ou de désactiver
le programme existant et, si disponibles, de régler T1 et T2.

La vitesse du ventilateur peut apparaître comme mesure d’information. La
commande de réglage est disponible dans la branche `beta`, mais pas dans la
version stable 1.0.0.

### Délais et hystérésis Start/Stop

Si le modèle annonce ces réglages, Jeedom crée une commande d’information et
un curseur de réglage pour chacun :

- **Délai avant allumage** et **délai avant arrêt** : 0 à 30 minutes, par pas
  de 5 minutes. Jeedom convertit la valeur en secondes lors de l’envoi à MCZ.
- **Hystérésis négative** et **hystérésis positive** : 0 à 10 °C, par pas de
  1 °C.

Les limites du modèle sont vérifiées avant l’envoi. Après une réponse positive
du cloud MCZ, la commande d’information Jeedom affiche immédiatement la valeur
envoyée. Si MCZ fournit ensuite la valeur dans la réponse d’état, le prochain
polling la met à jour avec la valeur relue.

### Envoyer une action depuis Jeedom

Si la commande est visible sur le tableau de bord, utilisez son bouton ou son
curseur directement. Sinon :

1. ouvrez la tuile de l’équipement du poêle ;
2. cliquez sur **Commandes** ;
3. repérez l’action et utilisez **Tester** pour l’exécuter ;
4. pour garder l’action à portée de main, activez **Afficher** dans les options
   de la commande.

Les actions sont transmises au cloud MCZ ; leur application peut prendre un
court délai. Elles ne modifient pas les autres paramètres de Jeedom
(historisation, nom et affichage de la commande).

## À quoi sert « Exporter le modèle » ?

Le bouton **Exporter le modèle**, situé en haut de la page du plugin à côté de
**Synchroniser**, est un outil de diagnostic. Il récupère la description
technique des modèles associés aux équipements : groupes de réglages,
capteurs, valeurs permises et correspondances. Ces informations aident à
comprendre pourquoi une commande est absente ou à ajouter la prise en charge
d’un modèle.

Pour l’utiliser :

1. vérifiez que les identifiants MCZ sont enregistrés et que vos équipements
   ont été synchronisés ;
2. revenez à la page principale **MCZ Maestro+** ;
3. cliquez sur **Exporter le modèle** et attendez la fin de la lecture ;
4. le JSON s’affiche dans une grande zone de texte et est sélectionné ;
5. copiez-le (`Ctrl+C` sous Windows/Linux ou `⌘C` sur Mac), puis collez-le dans
   le sujet où vous demandez de l’aide.

L’export concerne les modèles de vos équipements ; il ne s’agit pas d’une
sauvegarde de votre poêle, de vos historiques ni de vos identifiants MCZ. Le
plugin masque dans la réponse du modèle les valeurs correspondant exactement
au numéro de série et au DeviceId. Le JSON conserve toutefois des identifiants
techniques de modèle et de capteurs. **Relisez-le avant de le publier** et ne
joignez jamais de capture contenant votre adresse e-mail, votre mot de passe
ou un numéro de série visible.

L’export nécessite une connexion au cloud MCZ. Si l’opération échoue, consultez
le log `mczmaestro`. Le bouton est réservé à un administrateur Jeedom et n’est
pas disponible en mode démonstration.

## Messages de connexion et dépannage

### Messages du log MCZ

Le polling retente une fois certaines erreurs réseau ou réponses temporaires.
Pour éviter les fausses alertes :

- une panne de lecture ordinaire n’est signalée qu’après dix échecs cron
  consécutifs (environ dix minutes) ;
- un refus des identifiants est signalé dès le premier échec ;
- les erreurs de polling sont limitées à un message par équipement sur
  24 heures ;
- le retour à la normale ne génère pas de message.

Le bouton **Rafraîchir** est volontairement immédiat : une erreur provoquée par
ce bouton est affichée et inscrite directement dans le log.

### Problèmes courants

| Symptôme | Vérifications |
|---|---|
| Synchronisation refusée | Vérifiez l’e-mail et le mot de passe MCZ dans la configuration, puis confirmez qu’ils fonctionnent dans l’application MCZ. |
| Erreurs HTTP 500, réseau ou délai dépassé | Il peut s’agir d’une interruption temporaire du cloud ou de l’accès Internet. Consultez le log `mczmaestro` ; évitez de modifier les identifiants si l’application MCZ fonctionne. |
| Équipement ou commande manquante | Vérifiez que le poêle est associé au compte MCZ, puis lancez **Synchroniser**. Certaines commandes dépendent du modèle. |
| Mesures qui semblent anciennes | Utilisez **Rafraîchir**, vérifiez la dernière communication et consultez le log. Le cloud doit renvoyer le champ de mesure concerné. |
| « Exporter le modèle » échoue | Vérifiez l’accès au cloud et les identifiants, puis consultez le log. La fonction a besoin d’un équipement associé à un modèle MCZ. |

Pour communiquer avec le support, indiquez le texte de l’erreur et, si demandé,
joignez l’export JSON du modèle après l’avoir relu. Ne partagez jamais les
identifiants de votre compte.

## Confidentialité et limites

L’adresse e-mail et le mot de passe MCZ sont conservés avec le mécanisme de
chiffrement de Jeedom. Le plugin ne conserve pas le jeton de connexion en base
et n’écrit pas les identifiants ni les réponses complètes du poêle dans le log.

La connexion dépend du cloud et des interfaces MCZ, qui ne sont pas une API
officielle documentée pour ce plugin et peuvent évoluer. Les fonctions
disponibles varient selon le modèle. Le plugin ne fonctionne pas comme passerelle
locale si le cloud MCZ est indisponible.

Consultez le [changelog](changelog) pour connaître les évolutions.
