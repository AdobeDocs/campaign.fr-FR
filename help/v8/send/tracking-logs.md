---
title: Accéder aux logs de tracking
description: Découvrez comment accéder aux logs de tracking et comment les interpréter.
feature: Monitoring
role: User
level: Beginner
exl-id: df494786-5950-4646-aa9c-4dde45845057
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/yiuHvMtsmTULvX9X0ZjlMexNMsXpyGhkosOyMc-VoTs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 9%
---
# Accéder aux logs de tracking {#accessing-the-tracking-logs}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment afficher le tracking dans les profils des destinataires et dans les diffusions, et vérifiez le workflow technique de tracking afin de pouvoir analyser le comportement des destinataires et identifier les modèles d’engagement.

>[!ENDSHADEBOX]

Lorsque la diffusion a été envoyée et que le tracking a été activé, le workflow technique **[!UICONTROL Tracking]** est chargé de récupérer les données de tracking. Il est exécuté toutes les heures par défaut.

## Affichage du suivi dans les profils de destinataires {#recipient-tracking}

Ces informations sont remontées dans l&#39;onglet **[!UICONTROL Tracking]** du profil des destinataires ciblés par la diffusion, comme dans l&#39;exemple suivant :

![Onglet Tracking d&#39;un profil de destinataire répertoriant les clics suivis et les ouvertures avec date, libellé, type et diffusion](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

Cet onglet affiche toutes les URL trackées et sur lesquelles le destinataire a cliqué, notamment :

* URL sur laquelle l’utilisateur a cliqué
* Date et heure du clic
* Diffusion dans laquelle l’URL a été trouvée
* Toute autre information de suivi pertinente

Vous pouvez filtrer et trier ces informations pour analyser le comportement des destinataires et identifier les modèles d’engagement.

## Affichage du tracking dans les diffusions {#delivery-tracking}

Les informations de tracking sont également accessibles à partir de l&#39;onglet **[!UICONTROL Tracking]** de la diffusion.

![Onglet Tracking d&#39;une diffusion répertoriant les logs de tracking avec la date, le libellé, le type et le destinataire](assets/s_ncs_user_select_tracking_tab_from_del.png)

Dans cet onglet, vous pouvez afficher :

* **[!UICONTROL Statistiques de tracking]** : fournit une vue d’ensemble des ouvertures, clics et autres événements de tracking
* **[!UICONTROL URL et flux de clics]** : indique les liens sur lesquels l’utilisateur a cliqué et le nombre de fois qu’il a cliqué
* **[!UICONTROL Position des clics]** : affiche une représentation visuelle de l’emplacement où les destinataires ont cliqué dans votre message
* **[!UICONTROL Logs de tracking]** : fournit des enregistrements de tracking individuels détaillés

## Dépannage du tracking {#troubleshooting}

>[!NOTE]
>
>Si l’onglet **[!UICONTROL Tracking]** d’une diffusion n’est pas visible, cela signifie que le tracking n’a pas été activé. Consultez [Configurer les liens suivis](tracked-links.md) pour savoir comment configurer le suivi.

### Vérifier le workflow technique Tracking {#check-tracking-workflow}

Le workflow technique de Tracking doit être en cours d’exécution pour collecter les données de tracking. Le workflow technique de tracking est disponible dans le dossier **[!UICONTROL Administration > Production > Workflows techniques]**.

Pour vérifier le workflow :

1. Ouvrir le workflow **[!UICONTROL Tracking]**
1. Vérifier la date de dernière exécution
1. Vérifiez qu’il n’y a aucune erreur dans les logs de workflow.

Si le workflow n’est pas en cours d’exécution ou présente des erreurs, contactez votre administrateur ou administratrice système.

## Vérifier la collecte des données de tracking

Après avoir envoyé une diffusion dont le tracking est activé :

1. Attendez que le workflow Tracking s’exécute (par défaut, toutes les heures)
1. Ouvrez la diffusion et accédez à l’onglet **[!UICONTROL Tracking]**
1. Vérifier l’affichage des données de tracking
1. Si aucune donnée n’apparaît, vérifiez que :
   * Le tracking a été activé dans les paramètres de la diffusion
   * Le workflow technique de tracking est en cours d’exécution
   * Les destinataires ont ouvert l’e-mail et cliqué sur les liens

## Rubriques connexes {#related-topics}

* [Découvrez comment configurer des liens suivis](tracked-links.md)
* [Découvrez comment tester le tracking.](testing-tracking.md)
* [Présentation des rapports de suivi](../reporting/delivery-reports.md#tracking-indicators)

