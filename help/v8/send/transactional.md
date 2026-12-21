---
title: Messagerie transactionnelle de Campaign
description: Prise en main de la messagerie transactionnelle
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 06fdb279-3776-433f-8d27-33d016473dee
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/BJSTLxMSilUemXKftd0YVYd5-6oBumTvihQWpeFWEJU'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '476'
ht-degree: 81%
---
# Prise en main de la messagerie transactionnelle{#send-transactional-messages}

La messagerie transactionnelle (Message Center) est un module de Campaign conçu pour gérer les messages de déclenchement. Ces notifications sont générées à partir d’événements déclenchés depuis des systèmes d’information et peuvent correspondre aux éléments suivants : facture, confirmation de commande, confirmation d&#39;expédition, changement de mot de passe, notification d&#39;indisponibilité du produit, relevé de compte, création de compte web, etc.

>[!NOTE]
>
>En tant qu’utilisateur ou utilisatrice Managed Cloud Services, [contactez Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"} pour configurer la messagerie transactionnelle de Campaign dans votre environnement.

Les messages transactionnels sont utilisés pour envoyer :

* des notifications, telles que les confirmations de commande ou les réinitialisations de mot de passe, par exemple ;
* une réponse individuelle en temps réel à une action client ;
* du contenu non promotionnel.

Les paramètres de messagerie transactionnelle sont détaillés dans [Paramètres de messagerie transactionnelle de Campaign](../config/transactional-msg-settings.md).

Découvrez l&#39;architecture de la messagerie transactionnelle sur [l&#39;architecture de Message Center](../architecture/architecture.md#transac-msg-archi).

## Principe de fonctionnement des messages transactionnels {#transactional-messaging-operating-principle}

Le module de messages transactionnels Adobe Campaign s&#39;intègre dans un système d&#39;informations qui renvoie les événements à transformer en messages transactionnels personnalisés. Ces messages peuvent être envoyés individuellement ou par lots via e-mail, SMS ou notifications push.

Par exemple, imaginez que vous êtes une société disposant d&#39;un site web sur lequel vos clients peuvent acheter des produits.

Adobe Campaign vous permet d’envoyer un email de notification aux clients qui ont ajouté des produits à leur panier. Lorsque l&#39;un d&#39;eux quitte votre site web sans passer par ses achats (événement externe qui déclenche un événement Campaign), un email d&#39;abandon de panier lui est automatiquement envoyé (diffusion de message transactionnel).

Les principales étapes de mise en place de ce système sont décrites ci-dessous :

1. [Créer un type d&#39;événement](#create-event-types).
1. [Créer et concevoir le modèle de message](transactional-template.md#create-message-template). Vous devez associer un événement à votre message au cours de cette étape.
1. [Tester le message](transactional-template.md#test-message-template).
1. [Publier le modèle de message](transactional-template.md#publish-message-template).

Une fois que vous avez conçu et publié le modèle de message transactionnel, si un événement correspondant est déclenché, les données pertinentes sont envoyées à Campaign via les méthodes PushEvent et PushEvents [SOAP](../send/event-description.md), et la diffusion est envoyée aux destinataires ciblés.

## Création de types d&#39;événements {#create-event-types}

Pour que chaque événement puisse être transformé en message personnalisé, vous devez d&#39;abord créer des **types d&#39;événements**.

Lors de la [création d&#39;un modèle de message](#create-message-template), vous sélectionnerez le type d&#39;événement correspondant au message que vous souhaitez envoyer.

>[!CAUTION]
>
>Vous devez créer des types d&#39;événements avant de pouvoir les utiliser dans des modèles de message.

Pour créer des types d&#39;événements qui seront traités par Adobe Campaign, procédez comme suit :

1. Accédez au dossier **[!UICONTROL Administration > Plateforme > Énumérations]** de l’explorateur Campaign.
1. Sélectionnez l’énumération **[!UICONTROL Type d’événement]** de la liste.
1. Cliquez sur **[!UICONTROL Ajouter]** pour créer une valeur d&#39;énumération. Il peut s&#39;agir d&#39;une confirmation de commande, d&#39;un changement de mot de passe, d&#39;un changement de livraison de commande, etc.

   ![Énumération du type d’événement sous Administration > Plateforme > Énumérations, avec Ajouter et la boîte de dialogue Valeur d’énumération](assets/messagecenter_eventtype_enum_001.png)

   >[!CAUTION]
   >
   >Chaque type d&#39;événement doit correspondre à une valeur de l&#39;énumération **[!UICONTROL Type d&#39;événement]**.

1. Une fois les valeurs de l&#39;énumération créées, vous devez vous déconnecter puis vous reconnecter à votre instance afin que la création soit effective.

>[!NOTE]
>
>En savoir plus sur les [énumérations](../config/enumerations.md).

Pour l’étape suivante, découvrez comment [créer et publier votre modèle pour les messages transactionnels](transactional-template.md).
