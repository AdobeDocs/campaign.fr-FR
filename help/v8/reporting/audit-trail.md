---
product: campaign
title: Journal d’audit
description: Découvrez comment surveiller votre instance à lʼaide du journal dʼaudit Campaign
feature: Audit Trail, Monitoring, Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 6a937575-42d4-4dc5-8168-43c25bb2cde6
TQID: 'https://experienceleague.adobe.com/0a5LrtW8EomSlw-mLwLTplBpEPovWLC-sXFdoSQYhV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '748'
ht-degree: 81%
---
# Journal d’audit{#audit-trail}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment accéder au journal d’audit, vérifier les dernières modifications apportées à vos entités et l’activer ou le désactiver pour une activité spécifique afin d’économiser de l’espace sur la base de données.

>[!ENDSHADEBOX]

La fonctionnalité **[!UICONTROL Journal d’audit]** d’Adobe Campaign offre un enregistrement granulaire de toutes les modifications apportées à des entités importantes de votre instance, généralement celles qui ont un impact significatif sur le bon fonctionnement de l’instance. Fonctionnant en tant que log en temps réel, elle capture une liste détaillée des actions et événements au fur et à mesure qu’ils se produisent.

>[!NOTE]
>
>Adobe Campaign n’effectue pas le suivi des modifications apportées aux droits des utilisateurs, aux modèles, aux personnalisations ni aux campagnes.\
>Le journal d’audit peut uniquement être géré par les administrateurs de l’instance.

+++ En savoir plus sur les entités disponibles du journal d’audit

* **Journal d’audit du schéma** : permet d’explorer les modifications apportées à vos schémas, ainsi que d’identifier qui a effectué ces modifications et quand elles ont eu lieu.

  Pour plus d’informations sur les schémas, consultez [cette page](../dev/schemas.md).

* **Journal d’audit des workflows** : effectue le suivi de toutes les actions liées à vos workflows, notamment :

  * Démarrer
  * Pause
  * Arrêter
  * Redémarrer
  * Nettoyage correspondant à l’historique de purge de l’action
  * Simuler qui est égal à l’action Démarrer en mode simulation
  * Réveil égal à action Exécuter les tâches en attente maintenant
  * Arrêt inconditionnel

  Pour plus d’informations sur les workflows, consultez [cette page](../../automation/workflow/about-workflows.md).

  Pour plus d’informations sur la surveillance des workflows, consultez la [section dédiée](../../automation/workflow/monitor-workflow-execution.md).

* **Journal d’audit des options** : permet de vérifier les activités et les dernières modifications apportées à vos options.

  Pour plus d’informations sur les options, consultez [cette page](https://experienceleague.adobe.com/fr/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options).

* **Journal d’audit des diffusions** : permet de vérifier les activités et les dernières modifications apportées à vos diffusions.

  Pour plus d’informations sur les diffusions, consultez cette [page](../start/create-message.md).

* **Compte externe** : permet de vérifier les modifications apportées aux comptes externes, utilisé par des processus techniques tels que des workflows techniques ou des workflows de campagne.

  Pour plus d’informations sur les comptes externes, consultez cette [page](../config/external-accounts.md).

* **Mapping de diffusion** : permet de surveiller les activités et les modifications récentes apportées à vos mappings de diffusion.

  Pour plus d’informations sur les mappings de diffusion, consultez cette [page](../audiences/target-mappings.md).

* **Application web** : permet de vérifier les modifications apportées aux formulaires web dans Campaign v8 servant à créer des pages avec des champs de saisie et de sélection et pouvant inclure des données de la base de données.

  Pour plus d’informations sur les applications web, consultez cette [page](../dev/webapps.md).

* **Offre** : permet de vérifier les activités et les dernières modifications apportées à vos offres.

  Pour plus d’informations sur les offres, consultez cette [page](../interaction/interaction.md).

* **Opérateur ou opératrice** : permet de surveiller les activités et les modifications récentes apportées à vos opérateurs et opératrices.

  Pour plus d’informations sur les opérateurs et opératrices, consultez cette [page](../interaction/interaction-operators.md).

+++

## Accéder au journal d’audit {#accessing-audit-trail}

Pour accéder au **[!UICONTROL journal d’audit]** de votre instance, procédez comme suit :

1. Accédez au menu **[!UICONTROL Explorateur]** de votre instance.

1. Sous le menu **[!UICONTROL Administration]**, sélectionnez **[!UICONTROL Audit]**, puis **[!UICONTROL Journal d’audit]**.

   ![Arborescence de l&#39;Explorateur avec Administration, Audit, puis Journal d&#39;audit sélectionnés, et la liste des entités auditées](assets/audit-trail-1.png)

1. La fenêtre **[!UICONTROL Journal d&#39;audit]** s’ouvre avec la liste de vos entités. Adobe Campaign effectuera l’audit des actions de création, de modification et de suppression pour vos différentes entités.

   Sélectionnez l’une des entités pour en savoir plus sur les dernières modifications.

1. La fenêtre **[!UICONTROL Entité d’audit]** vous donne des informations plus détaillées sur l’entité choisie, telles que :

   * **[!UICONTROL Type]** : workflow, options, diffusions ou schémas.
   * **[!UICONTROL Entité]** : nom interne de vos activités.
   * **[!UICONTROL Modifié par]** : nom d’utilisateur de la personne qui a effectué la dernière modification de cette entité.
   * **[!UICONTROL Action]** : dernière action réalisée sur cette entité (création, édition ou suppression).
   * **[!UICONTROL Date de modification]** : date de la dernière action effectuée sur cette entité.

   ![Détails de l&#39;entité d&#39;audit affichant le type, l&#39;entité, modifié par, l&#39;action et la date de modification](assets/audit-trail-2.png)

>[!NOTE]
>
>Par défaut, la période de conservation est définie sur 180 jours pour **[!UICONTROL les journaux d’audit]**. Cette valeur peut-être modifiée dans l’assistant de déploiement.

## Activer/désactiver le journal d’audit {#enable-disable-audit-trail}

Le journal d’audit peut être facilement activé ou désactivé pour une activité spécifique, par exemple si vous voulez économiser de l’espace sur la base de données.

Pour ce faire :

1. Accédez au menu **[!UICONTROL Explorateur]** de votre instance.

1. Sous le menu **[!UICONTROL Administration]**, sélectionnez **[!UICONTROL Plateforme]**, puis **[!UICONTROL Options]**.

1. Sélectionnez l’une des options suivantes selon l’entité que vous voulez activer/désactiver :

   * Pour un workflow : **[!UICONTROL XtkAudit_Workflows]**
   * Pour un schéma : **[!UICONTROL XtkAudit_DataSchema]**
   * Pour une option : **[!UICONTROL XtkAudit_Option]**
   * Pour les diffusions : **[!UICONTROL XtkAudit_Delivery]**
   * Pour le compte externe : **[!UICONTROL XtkAudit_ExtAccount]**
   * Pour le mapping de diffusion : **[!UICONTROL XtkAudit_DeliveryMapping]**
   * Pour les applications web : **[!UICONTROL XtkAudit_WebApp]**
   * Pour l’offre : **[!UICONTROL XtkAudit_Offer]**
   * Pour l’opérateur : **[!UICONTROL XtkAudit_Operator]**
   * Pour chaque entité : **[!UICONTROL XtkAudit_Enable_All]**

   ![Liste des options sous Administration, Platform filtrée sur XtkAudit_ avec l’option XtkAudit_Delivery sélectionnée](assets/audit-trail-3.png)

1. Définissez la **[!UICONTROL Valeur]** sur 1 si vous voulez activer l’entité, ou sur 0 si vous voulez la désactiver.

   Option ![XtkAudit_Delivery avec le champ Valeur (entier) défini sur 1 pour activer le journal d’audit](assets/audit-trail-4.png)

1. Cliquez sur **[!UICONTROL Enregistrer]**.
