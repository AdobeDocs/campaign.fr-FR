---
title: Envoyer et surveiller les messages transactionnels
description: Découvrez comment envoyer et surveiller les messages transactionnels.
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 084607f6-47d8-40c0-89ba-bfbb88fc2e53
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lF4AHDlqHrKUs5Vp5ycT8aCX-EzMzJG5mdULfZIl0ZY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '938'
ht-degree: 83%
---
# Envoyer et surveiller les messages transactionnels {#delivery-execution}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment envoyer et surveiller les messages transactionnels et utiliser les rapports Message Center et les seuils de surveillance afin de contrôler l&#39;activité et le bon fonctionnement des instances d&#39;exécution.

>[!ENDSHADEBOX]

## Envoyer des messages{#send-transactional-msg}

Une fois que l’enrichissement est terminé et qu’un modèle de diffusion a été associé à l’événement, la diffusion est envoyée depuis l’instance d’exécution.

>[!NOTE]
>
>Les messages transactionnels sont prioritaires sur toutes les autres diffusions.

Toutes les diffusions sont regroupées dans le dossier **[!UICONTROL Administration > Exploitation > Message Center > Défaut > Diffusions]**.

Par défaut, elles sont classées dans un sous-dossier correspondant au mois d&#39;envoi. Vous pouvez modifier cela dans les propriétés du modèle de message.

## Surveiller les messages {#monitor-transactional-msg}

Pour surveiller vos messages transactionnels, vérifiez les [logs de diffusion](send.md).

Les diffusions transactionnelles envoyées à partir de l&#39;instance d&#39;exécution sont synchronisées à nouveau vers l&#39;instance de pilotage par le biais d&#39;un workflow technique (**[!UICONTROL instance d&#39;exécution Message Center]**) qui s&#39;exécute toutes les heures.

>[!NOTE]
>
>Les diffusions hebdomadaires accumulent les événements en fonction de la dernière mise à jour de l&#39;événement, et non de la date de création de l&#39;événement. Par conséquent, lors de l’extraction de logs de diffusion de messagerie transactionnelle à partir de l’instance de pilotage, l’identifiant de diffusion associé à chaque identifiant de log de diffusion peut changer au fil du temps lorsque le log est mis à jour (par exemple, lorsqu’un rebond entrant est reçu pour l’événement).

<!--
To monitor the activity and running of the execution instance(s), see [Transactional messaging reports](transactional-messaging-reports.md).
-->

## Reporting{#reporting-transactional-msg}

Adobe Campaign propose plusieurs rapports qui permettent de contrôler l&#39;activité et le bon fonctionnement des instances d&#39;exécution.

Ces rapports Message Center sont accessibles à partir de l&#39;onglet **[!UICONTROL Rapports]** de l&#39;**instance de pilotage**.

![Page des rapports globaux dans l&#39;onglet Rapports avec les trois rapports Message Center en surbrillance](assets/mc-reports.png)

### Historique des événements de Message Center {#history-events}

Le rapport **[!UICONTROL Historique des événements de Message Center]** présente une vue d’ensemble de l’activité du module Message Center, c’est-à-dire le nombre d’événements traités et envoyés sous forme de messages transactionnels.

Lors de l’ouverture du rapport, les informations affichées par défaut correspondent au taux de messages transactionnels dont l’envoi a réussi. Pour visualiser davantage de niveaux, vous pouvez ouvrir les différents nœuds et positionner le pointeur de la souris pour mettre en surbrillance le niveau voulu.

Pour chaque période de temps, vous pouvez visualiser les données propres à chacun des types d&#39;événements. La colonne **[!UICONTROL Evénements]** correspond au nombre d&#39;événements reçus par l&#39;instance de pilotage. Le calcul du nombre d&#39;événements transformés en message transactionnel personnalisé se trouve dans la colonne **[!UICONTROL Envoyés]**.


### Temps de traitement Message Center {#processing-time}

Le rapport **[!UICONTROL Temps de traitement Message Center]** affiche les principaux indicateurs relatifs à la file d’attente en temps réel. Ce rapport est également accessible à partir de l’onglet **[!UICONTROL Surveillance]** de l’instance de pilotage.

![Rapport Temps de traitement Message Center avec filtres de canal, d&#39;instance et de période, indicateurs et graphique](assets/mc-processing-time-report.png)

Vous pouvez choisir d’afficher les statistiques globales ou relatives à une instance d’exécution particulière. Vous pouvez également filtrer les données par canal et sur une période spécifique.

Les indicateurs affichés dans la section **[!UICONTROL Indicateurs sur la période]** sont calculés sur la période sélectionnée :

* **[!UICONTROL Temps moyen dans la file]** : temps moyen passé dans Message Center pour les événements traités avec succès. Seul le temps de traitement est pris en compte.
* **[!UICONTROL Temps moyen d’envoi des messages (s)]** : temps moyen passé dans Message Center pour les événements traités avec succès. Seul le temps de diffusion par le MTA est pris en compte.
* **[!UICONTROL Temps moyen de traitement (s)]** : temps moyen passé dans Message Center pour les événements traités avec succès. Le calcul prend en compte le temps de traitement et le temps d’envoi par le MTA.
* **[!UICONTROL Nombre maximum d’événements en file d’attente]** : nombre maximum d’événements présents dans la file d’attente Message Center à un moment donné.
* **[!UICONTROL Nombre minimum d’événements en file d’attente]** : nombre minimum d’événements présents dans la file d’attente Message Center à un même moment.
* **[!UICONTROL Nombre moyen d’événements en file d’attente]** : nombre moyen d’événements présents dans la file d’attente Message Center à un moment donné.

>[!NOTE]
>
>Les seuils d’avertissement (orange) et d’alerte (rouge) des indicateurs sont paramétrables dans l’assistant de déploiement d’Adobe Campaign. Voir [S](#thresholds).



### Qualité de service Message Center {#service-level}

Le rapport **[!UICONTROL Niveau de service Message Center]** affiche les statistiques de diffusion relatives aux messages transactionnels, ainsi que la répartition des erreurs. Vous pouvez cliquer sur un type d’erreur pour en afficher les détails.

Ce rapport est également accessible à partir de l’onglet **[!UICONTROL Surveillance]** de l’instance de pilotage.

Vous pouvez choisir d’afficher les statistiques globales ou relatives à une instance d’exécution particulière. Vous pouvez également filtrer les données par canal et sur une période spécifique.

Les indicateurs affichés dans la section **[!UICONTROL Indicateurs sur la période]** sont calculés sur la période sélectionnée :

* **[!UICONTROL Entrant (débit evt/h)]** : moyenne horaire du nombre d’événements entrés dans la file d’attente Message Center.
* **[!UICONTROL Entrant (volume evt)]** : nombre d’événements entrés dans la file d’attente Message Center.
* **[!UICONTROL Sortant (débit msg/h)]** : moyenne horaire du nombre d’événements sortant avec succès de Message Center (envoyés par une diffusion).
* **[!UICONTROL Sortant (volume msg)]** : nombre d’événements sortant avec succès de Message Center (envoyés par une diffusion).
* **[!UICONTROL Temps d’envoi moyen (secondes)]** : temps moyen passé dans Message Center pour les événements traités avec succès. Le calcul prend en compte le temps de traitement et le temps d’envoi par le MTA.
* **[!UICONTROL Taux d&#39;erreur]** : nombre d&#39;événements en erreur par rapport au nombre d&#39;événements entrés dans la file d&#39;attente Message Center. Les erreurs suivantes sont prises en compte : erreur de routage, événement expiré (événement resté trop longtemps dans la file d’attente), erreur de diffusion, ignoré par la diffusion (quarantaine, etc.).

>[!NOTE]
>
>Les seuils d’avertissement (orange) et d’alerte (rouge) des indicateurs sont paramétrables dans l’assistant de déploiement d’Adobe Campaign. Voir [S](#thresholds).

### Surveillance des seuils {#thresholds}

Vous pouvez configurer les seuils d’avertissement (orange) et d’alerte (rouge) des indicateurs qui s’affichent dans les rapports **Niveau de service Message Center** et **Temps de traitement Message Center**.

Pour ce faire, procédez comme suit :

1. Ouvrez l’assistant de déploiement dans l’**instance d’exécution** et accédez à la page **[!UICONTROL Message Center]**.
1. Utilisez les flèches pour modifier les seuils.

   ![Assistant de configuration de Message Center avec paramètres de l&#39;instance d&#39;exécution et seuils d&#39;avertissement et d&#39;alerte](assets/mc-thresholds.png)
