---
product: campaign
title: Publier le kit de campagne
description: Publier le kit de campagne
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 2cd1981d-f192-41dc-b2f2-4fcd60493079
TQID: https://experienceleague.adobe.com/cikc1fFIGeRzZ-mas4mqGqMsuMCSDOHhBT2g4tf8fZw
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '623'
ht-degree: 77%
---
# Publier le kit de campagne{#publishing-the-campaign-package}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment affecter un validant, ajouter d’autres validants, définir la chronologie de validation avec des rappels et approuver via la console cliente afin de pouvoir publier les campagnes que vous souhaitez proposer aux entités locales.

>[!ENDSHADEBOX]

Les opérateurs et opératrices de l’entité centrale publient dans la **[!UICONTROL liste des kits de campagne]**, les kits qu’ils souhaitent proposer aux entités locales.

Avant de pouvoir être publiés dans la liste des kits de campagne, les kits de campagnes doivent être validés par l’entité centrale. Pour cela, vous pouvez définir un réviseur ou une réviseuse, ou un groupe de réviseurs ou de réviseuses, au moyen de l’option **[!UICONTROL Paramètres de validation]** dans le kit de campagne.

## Attribuer un réviseur ou une réviseuse {#assigning-a-reviewer}

Pour indiquer le validant, cliquez sur le lien **[!UICONTROL Paramètres de validation...]** du kit de campagne et choisissez l’opérateur concerné dans la liste déroulante.

![Boîte de dialogue des paramètres de validation d&#39;un kit de campagne avec le champ Réviseur défini sur un groupe de gestion central.](assets/s_advuser_mkg_dist_define_valid.png)

Vous pouvez alors lancer le processus de validation en cliquant sur le bouton **[!UICONTROL Soumettre à validation]**.

![Tableau de bord du package de campagne affichant le message soumis à approbation et le bouton Approuver le package.](assets/s_advuser_mkg_dist_valid_process.png)

Un message de notification est alors envoyé au réviseur ou à la réviseuse afin de confirmer la mise à disposition de ce kit de campagne. Le message propose un lien pour accepter ou rejeter la validation via un accès web.

![E-mail d&#39;approbation avec le lien Accepter ou refuser ouvrant l&#39;action sur la page du package avec les options Accepter et Rejeter.](assets/s_advuser_mkg_dist_valid_process1.png)

>[!NOTE]
>
>Au niveau de l&#39;entité organisationnelle, vous pouvez également spécifier des opérateurs validants pour approuver les commandes. Pour plus d&#39;informations, consultez la section [Entités organisationnelles](about-distributed-marketing.md#organizational-entities).

## Ajouter d’autres réviseurs et réviseuses {#adding-other-reviewers}

Depuis l’onglet **[!UICONTROL Paramètres de validation...]** du kit de campagne, le lien **[!UICONTROL Éditer...]** permet d’ajouter d’autres réviseurs et réviseuses.

![Lien Modifier dans les paramètres d&#39;approbation ouvrant la fenêtre Modifier les validants avec des validants supplémentaires et la planification de la validation.](assets/s_advuser_mkg_dist_select_op_valid.png)

## Chronologie d’approbation {#approval-periods}

Par défaut, les opérateurs et opératrices validants disposent de trois jours pour procéder à la validation, à partir de la date de soumission.

Dans la fenêtre d’édition des réviseurs et des réviseuses, vous pouvez également paramétrer des rappels afin d’envoyer un ou plusieurs messages en cas de non validation d’un kit de campagne. Pour ce faire, cliquez sur le lien **[!UICONTROL Ajouter un rappel]**, puis sur le bouton **[!UICONTROL Ajouter]**.

Les rappels peuvent être envoyés à une date donnée et/ou **x** jours après la date d’envoi. Le type de rappel peut être configuré dans la première colonne du tableau des rappels. Dans l’exemple ci-dessous, les réviseurs et réviseuses reçoivent un message de rappel le 11/01/2023, soit deux jours avant la date sélectionnée dans la colonne **[!UICONTROL Date]**, ainsi qu’un deuxième rappel un jour avant la fin de la période d’approbation, soit deux jours après la date d’approbation de l’envoi.

![Modifiez la fenêtre des réviseurs avec un délai d&#39;approbation 3D et deux rappels : Délai à partir de la date limite d&#39;approbation et Date donnée.](assets/s_advuser_mkg_dist_reminder_planning.png)

Une fois défini et une fois que le kit a été envoyé pour validation, le planning d’exécution est affiché dans l’onglet **[!UICONTROL Audit]**. Il indique la date limite de traitement calculée à partir de la configuration précédente, ainsi que les dates de tous les rappels configurés.

## Approuver via la console cliente {#approving-via-the-adobe-campaign-console}

Si aucun validant n’a été défini ou si aucun des opérateurs notifiés n’a validé le kit, le bouton **[!UICONTROL Valider le kit]** permet de procéder directement à la validation depuis l’onglet **[!UICONTROL Tableau de bord]** du kit de campagne ou depuis la vue d’ensemble des kits.

![Validez le bouton Package ouvrant la boîte de dialogue Action sur le package avec les options Accepter ou Rejeter et un champ Commentaire.](assets/s_advuser_mkg_dist_valid_button.png)

Une fois validée, la campagne est publiée, ajoutée à la liste et, dès que sa date de disponibilité est atteinte, les entités locales peuvent l’utiliser. Si des entités locales ont été indiquées lors de la création de la campagne, un message est envoyé aux opérateurs et opératrices appartenant au groupe de notification pour les informer de la disponibilité de la campagne. Si aucune entité n’a été indiquée au préalable, la campagne est accessible par défaut à toutes les entités locales. Pour plus d&#39;informations, consultez la section [Entités organisationnelles](about-distributed-marketing.md#organizational-entities).
