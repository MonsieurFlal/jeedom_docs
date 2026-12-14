---
title: Homeoffice pour Jeedom
---

# Télétravail / Home Office pour Jeedom

Ce plugin centralise les statuts professionnels des membres du foyer pour
aujourd'hui et demain. Ses commandes peuvent servir dans des scénarios Jeedom,
par exemple pour adapter le chauffage ou préparer les volets.

> **Important :** la synthèse indique le télétravail, pas la présence réelle.
> Elle ne permet pas de savoir si le logement est vide ni d'activer une alarme
> sans risque. Le plugin ne pilote pas directement les équipements et ne crée
> pas de scénario.

La version stable n'est pas encore publiée. L'intégration sur une installation
Jeedom réelle reste à valider avant usage en production.

## Prérequis

- Jeedom 4.4 ou supérieur, avec les tâches planifiées actives.
- Aucun démon ni dépendance externe à installer.
- L'extension PHP cURL pour la synchronisation iCal.
- Une connexion réseau depuis Jeedom uniquement pour un agenda iCal distant.

## Mise en route

1. Activez le plugin et ouvrez sa page depuis **Plugins → Organisation**.
2. Créez un équipement par membre du foyer, choisissez le type **Personne**,
   activez-le et renseignez son planning pour chaque jour de la semaine. Le
   statut par défaut est **Bureau**.
3. La **Synthèse Foyer** est créée et activée automatiquement à la première
   sauvegarde d'une personne. Une seule synthèse est autorisée.
4. Utilisez les commandes de ces équipements dans vos scénarios. Pour une
   personne seule, la commande **En Télétravail** suffit directement.

Les statuts disponibles sont **Bureau**, **Télétravail**, **Congés**,
**Déplacement** et **Repos**. Seules les personnes activées sont comptabilisées
dans la synthèse.

La page des équipements propose une recherche pour retrouver une personne ou
la synthèse. Des badges distinguent les équipements **Personne** et
**Synthèse Foyer**.

## Commandes

### Personne

| Commande | Type | Rôle |
|---|---|---|
| Statut Aujourd'hui | Info / texte | Statut du jour. |
| Statut Demain | Info / texte | Statut prévu pour demain. |
| En Télétravail | Info / binaire | `1` si le statut du jour est Télétravail, sinon `0`. |
| Définir Aujourd'hui | Action / liste | Force le statut pour aujourd'hui. |
| Définir Demain | Action / liste | Force le statut pour demain. |

Un forçage manuel reste prioritaire sur le planning et l'agenda pour la date
concernée. Un forçage de demain reste valable lorsque cette date devient
aujourd'hui. Pour le modifier, utilisez à nouveau la commande correspondant au
jour concerné.

### Synthèse Foyer

| Commande | Type | Rôle |
|---|---|---|
| Télétravail en cours | Info / binaire | `1` si au moins une personne activée est en télétravail aujourd'hui. |
| Nombre en télétravail | Info / numérique | Nombre de personnes activées en télétravail aujourd'hui. |
| Télétravail demain | Info / binaire | `1` si au moins une personne activée est prévue en télétravail demain. |

La synthèse est recalculée après les changements de statut, de configuration
ou d'activation, ainsi qu'après suppression d'un équipement. Une synthèse
existante désactivée n'est pas réactivée automatiquement.

## Planning et agenda iCal

Le planning hebdomadaire est la base de calcul. Lors de la tâche quotidienne
Jeedom, le statut de demain est reporté sur aujourd'hui et le lendemain est
préparé à partir du planning. Si un agenda est activé et son URL renseignée,
il est également consulté. La tâche horaire synchronise ces agendas ; en l'absence
d'événement correspondant, elle utilise le planning hebdomadaire.

### À quoi servent les lignes de mots-clés ?

Les lignes **Congés**, **Déplacement**, **Télétravail**, **Bureau** et **Repos**
de la configuration iCal forment un **dictionnaire configurable de détection** :
elles indiquent quels termes rechercher dans l'agenda pour reconnaître chaque
statut. Ce ne sont ni des commandes à exécuter ni des créneaux horaires.
L'**URL iCal est facultative** : sans URL, ou lorsque **Activer l'agenda iCal**
est décoché, ces champs n'ont aucun effet et le plugin utilise le planning
hebdomadaire, sauf forçage manuel.

Pour associer un agenda à une personne :

1. Cochez **Activer l'agenda iCal**.
2. Renseignez une URL iCal HTTP ou HTTPS dans **URL iCal**.
3. Pour chaque statut, indiquez les mots-clés séparés par des virgules, par
   exemple `#TT,Télétravail` pour le télétravail.
4. Sauvegardez l'équipement actif : son planning et son agenda sont alors
   synchronisés immédiatement, puis lors des tâches planifiées.

Pour arrêter la synchronisation, décochez **Activer l'agenda iCal** et
sauvegardez. L'URL et les mots-clés sont conservés pour une réactivation
ultérieure ; il n'est pas nécessaire de les effacer. Les agendas existants
disposant déjà d'une URL restent automatiquement activés lors de la mise à jour.

Chaque terme séparé par une virgule constitue une possibilité de correspondance :
un seul terme trouvé dans le titre, la description ou le lieu suffit à reconnaître
le statut. La recherche est insensible à la casse, mais **les accents ne sont pas
normalisés** : `Télétravail` et `Teletravail` ne sont pas équivalents. Pour
reconnaître les deux écritures, saisissez-les toutes les deux.

Laisser le champ de mots-clés d'un statut vide **désactive la détection iCal
de ce statut**. Cela ne supprime pas ce statut du planning hebdomadaire ni des
forçages manuels.

Voici des exemples de valeurs à saisir, à adapter aux termes de votre agenda
(ce ne sont pas des valeurs imposées) :

| Ligne iCal | Mots-clés saisis | Exemple de titre d'événement | Statut reconnu |
|---|---|---|---|
| Congés | `#CP,Vacances` | `Vacances en famille` | Congés |
| Déplacement | `#DEP,Mission` | `Mission à Lyon` | Déplacement |
| Télétravail | `#TT,Télétravail` | `Journée #TT` | Télétravail |
| Bureau | `#BUR,Sur site` | `Travail sur site` | Bureau |
| Repos | `#REPOS` | `Journée #REPOS` | Repos |

Par exemple, avec `#TT,Télétravail` sur la ligne **Télétravail**, l'événement
ponctuel `Journée #TT` donne le statut **Télétravail** pour chaque jour qu'il
chevauche. Un événement sur plusieurs jours peut donc modifier plusieurs
journées ; il ne crée pas de créneau de télétravail à l'intérieur d'une journée.

Un **forçage manuel reste prioritaire**. Sinon, si plusieurs statuts correspondent
à une même date, y compris dans des événements différents, la priorité est
**Congés**, **Déplacement**, **Télétravail**, **Bureau**, puis **Repos**.
Par exemple, des événements `Vacances en famille` et `Journée #TT` le même jour,
avec les mots-clés ci-dessus, donnent **Congés**. Sans correspondance iCal, le
planning hebdomadaire s'applique.

Les événements récurrents et leurs exceptions sont ignorés : seuls les
événements ponctuels sont pris en charge. Le fichier doit être en UTF-8 et ne
pas dépasser 2 Mo. Jusqu'à trois redirections HTTP ou HTTPS sont suivies.

En cas d'échec de téléchargement ou de flux invalide, une erreur est consignée
dans le journal `homeoffice` : lors d'une tâche planifiée, les statuts
existants sont conservés ; lors d'une sauvegarde, le planning et les forçages
restent appliqués. Un fuseau horaire inconnu est remplacé par le fuseau local
de Jeedom, avec un avertissement dans le journal.

Une URL iCal privée peut contenir un jeton donnant accès à votre agenda : ne la
partagez pas. Le champ est masqué dans l'interface, mais cela ne garantit pas
son chiffrement dans la configuration Jeedom.

## Exemples et limites

- Si **Télétravail en cours** passe à `1`, appliquez la consigne de chauffage
  souhaitée pour une journée de travail à domicile.
- Si **Télétravail demain** vaut `1`, anticipez la préparation du chauffage
  le lendemain matin.
- Affichez **Nombre en télétravail** dans un tableau de bord ou utilisez-le
  dans une condition de scénario.

Pour l'alarme ou toute automatisation de sécurité, combinez ces informations
avec des capteurs et règles adaptés : l'absence de télétravail ne signifie pas
l'absence des occupants. Le plugin ne synchronise pas d'événements vers
l'agenda, ne gère pas les récurrences et ne déduit pas la présence physique.

Consultez le [changelog beta](changelog_beta) et le
[changelog stable](changelog).
