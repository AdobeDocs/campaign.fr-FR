---
title: Partager et synchroniser des audiences et des attributs de profil avec Adobe Experience Platform
description: Découvrez comment synchroniser les audiences Adobe Experience Platform et les attributs de profil avec Campaign.
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 21cf5611-ccaa-4e83-8891-a1a2353515aa
TQID: 'https://experienceleague.adobe.com/sQgS-ig3-OfCLseGyqsbismNI-qqy1E2io6P17HZsUU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '682'
ht-degree: 73%
---
# Partager et synchroniser des audiences avec Adobe Experience Platform {#gs-ac-aep}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment envoyer des audiences Adobe Experience Platform à Campaign, renvoyer les logs de diffusion et de tracking à Adobe Experience Platform pour analyse et synchroniser les attributs de profil afin qu’ils puissent être mis à jour régulièrement.

>[!ENDSHADEBOX]

La destination et les connecteurs source d’Adobe Campaign Managed Cloud Services permettent une intégration transparente entre Adobe Campaign et Adobe Experience Platform. Avec cette intégration, vous pouvez effectuer les actions suivantes :

* Envoyer des audiences Adobe Experience Platform à Adobe Campaign et renvoyer les logs de diffusion et de tracking dans Adobe Experience Platform à des fins d’analyse,
* Importer des attributs de profil Adobe Experience Platform dans Adobe Campaign et mettre en place un processus de synchronisation afin de les mettre à jour régulièrement.

## Envoyer des audiences Adobe Experience Platform vers Campaign. {#audiences}

Les principales étapes pour envoyer des audiences Adobe Experience Platform vers Adobe Campaign et renvoyer les logs de diffusion et de tracking sont les suivantes :

* Utilisez une **connexion de destination** Adobe Campaign Managed Cloud Services pour envoyer des segments Experience Platform vers Adobe Campaign :

  1. Accédez au catalogue des destinations Adobe Experience Platform et créez une nouvelle connexion **[!UICONTROL Adobe Campaign Managed Cloud Services]**.
  1. Fournissez des détails sur l’instance de Campaign à utiliser et sélectionnez **[!UICONTROL Synchronisation de l’audience]** comme type de synchronisation.

     ![Configurer une nouvelle page de destination dans Experience Platform avec le type de synchronisation Select défini sur Synchronisation d’audience](assets/aep-audience-sync.png){width="800" align="center"}

  1. Sélectionnez les segments à envoyer vers Adobe Campaign.
  1. Configurez les attributs que vous souhaitez exporter dans l’audience.
  1. Une fois le flux configuré, les audiences sélectionnées seront disponibles pour activation dans Adobe Campaign.

     ![liste du dossier Audiences d’AEP dans la console Adobe Campaign affichant les segments synchronisés et les détails de l’audience](assets/aep-destination.png){width="800" align="center"}

  Des informations détaillées sur la configuration de la destination sont disponibles dans la [documentation de connexion Adobe Campaign Managed Cloud Services](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}

* Utilisez une **connexion source** Adobe Campaign Managed Cloud Services pour envoyer les logs de diffusion et de tracking Adobe Campaign à Adobe Experience Platform :

  Pour ce faire, configurez une nouvelle connexion Adobe Campaign Managed Cloud Services **Source** pour ingérer des événements Campaign dans Adobe Experience Platform. Fournissez des détails sur l’instance Campaign et le schéma à utiliser, sélectionnez un jeu de données où les données doivent être ingérées, puis configurez les champs à récupérer. [Découvrez comment créer une connexion source Adobe Campaign Managed Cloud Services](https://www.adobe.com/go/sources-campaign-ui-en)

  ![Page d’activité du jeu de données Journaux de suivi Adobe Campaign avec les enregistrements ingérés, les lots et le statut de succès](assets/aep-logs.png){width="800" align="center"}

## Synchroniser des attributs de profil entre Adobe Experience Platform et Adobe Campaign {#profile}

En connectant Adobe Campaign à Adobe Experience Platform, vous pouvez importer des attributs de profil supplémentaires liés à un profil sur Adobe Experience Platform et mettre en place un processus de synchronisation afin de les mettre à jour dans la base de données Adobe Campaign.

Supposons, par exemple, que vous capturiez des valeurs d&#39;opt-in et d&#39;opt-out dans Adobe Experience Platform. Avec cette connexion, vous pouvez importer ces valeurs dans Adobe Campaign et mettre en place un processus de synchronisation afin de les mettre à jour régulièrement.

>[!NOTE]
>
>La synchronisation des attributs de profil est disponible pour les profils déjà présents dans la base de données Adobe Campaign.

Les principales étapes de synchronisation des attributs de profil Adobe Experience Platform avec Adobe Campaign sont les suivantes :

1. Accédez au catalogue des destinations Adobe Experience Platform et créez une nouvelle connexion **[!UICONTROL Adobe Campaign Managed Cloud Services]**.
1. Fournissez des détails sur l’instance de Campaign à utiliser et sélectionnez **[!UICONTROL Synchronisation des profils (mise à jour uniquement)]** comme type de synchronisation.

   ![Configurer une nouvelle page de destination dans Experience Platform avec le type de synchronisation Select défini sur Synchronisation du profil (mise à jour uniquement)](assets/aep-profile-sync.png){width="800" align="center"}

1. Sélectionnez les segments ciblant les profils à mettre à jour dans la base de données Adobe Campaign.
1. Configurez les attributs de profil que vous souhaitez mettre à jour dans Adobe Campaign.
1. Une fois le flux configuré, les attributs de profil sélectionnés seront synchronisés avec Adobe Campaign et mis à jour pour tous les profils ciblés par les segments configurés dans la destination.

Des informations détaillées sur la configuration de la destination sont disponibles dans la [documentation de connexion Adobe Campaign Managed Cloud Services](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}