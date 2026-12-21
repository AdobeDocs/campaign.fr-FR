---
title: Partager les audiences avec les solutions Adobe Experience Cloud
description: Découvrez comment partager des audiences avec des solutions Adobe Experience Cloud
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '349'
ht-degree: 71%
---
# Partager les audiences avec [!DNL Adobe CX Enterprise] solutions{#shared-audiences}


>[!CAUTION]
>
>Pour partager des audiences avec des solutions Adobe CX Enterprise, vous devez mettre en œuvre le système Adobe Identity Management (IMS). [En savoir plus sur la connexion avec un Adobe ID](connect.md).

Avec Adobe Campaign, vous pouvez partager des audiences et des segments avec les services Adobe CX Enterprise. Deux options sont disponibles :

* **Option 1 : Sources et destinations Adobe Experience Platform.** Envoyer des données de segment Adobe Experience Platform à Adobe Campaign. Pour implémenter cette intégration, vous devez connecter votre Real-Time Customer Data Platform (RTCDP) à Campaign. [En savoir plus dans cette section](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=fr){target="_blank"}
* **Option 2 : Adobe People core service ou Adobe Audience Manager.** Intégrer **Adobe Campaign** à **People core service** ou Adobe Audience Manager. Vous pourrez alors :

  * Importez dans Adobe Campaign des audiences/segments partagés provenant de différentes solutions [!DNL CX Enterprise]. L’import d’audiences peut être réalisé depuis les listes dans Adobe Campaign.
  * Exportez des listes sous la forme d’audiences partagées [!DNL CX Enterprise]. Ces audiences peuvent être exploitées dans les différentes solutions [!DNL CX Enterprise] que vous utilisez. L’export d’audiences peut être réalisé à la suite d’un ciblage dans un workflow, à l’aide d’une activité dédiée **[!UICONTROL Mise à jour d’audience partagée]**.

L’intégration prend en charge deux types d’identifiants Adobe Experience Cloud :

* **Identifiant visiteur** : ce type d’identifiant permet de réconcilier des visiteurs Adobe Experience Cloud avec des destinataires Adobe Campaign.
* **Identifiant déclaré** : ce type d’identifiant permet de réconcilier tous les types de données avec les éléments de la base de données Adobe Campaign. Dans Adobe Campaign, il est représenté sous la forme d’une clé de réconciliation prédéfinie.

  >[!NOTE]
  >
  > Désormais, la source de données des ID déclarés peut également être utilisée avec l’intégration People Core Service.
  >
  >Si vous utilisez l’intégration People Core Service et que vous souhaitez ajouter l’intégration Audience Manager, vous aurez besoin de l’aide d’un consultant ou d’une consultante Adobe Audience Manager, qui vous aidera à éviter de perdre toutes les synchronisations d’ID collectées lors de la transition vers l’utilisation de cette source de données d’ID déclarés dans un contexte Adobe Audience Manager.

Pour plus d’informations, consultez la section :

[Documentation de Adobe Audience Manager](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html?lang=fr){target="_blank"}

[Guide des composants de l’interface centrale d’Adobe Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html?lang=fr){target="_blank"}

