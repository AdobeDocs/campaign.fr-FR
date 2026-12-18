---
title: Publier des messages sur X (Twitter) avec Adobe Campaign
description: Découvrez comment utiliser le module Social Marketing d’Adobe Campaign pour publier des messages sur X (anciennement Twitter) et envoyer des messages directs à vos abonnées et abonnés.
role: User
level: Beginner, Intermediate
exl-id: 0783e289-ae8e-4bb7-80f1-f90937a528c1
TQID: 'https://experienceleague.adobe.com/VWrEUKs-J0gBHkhpyqKOQie5DFcweMywIzxq-dhW4AE'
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
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1014'
ht-degree: 77%
---
# Publier des messages sur X (Twitter) avec Adobe Campaign {#post-tw-messages}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer et publier une publication X, la vérifier avec un BAT, envoyer des messages directs aux abonnés et accéder aux données de suivi afin d&#39;obtenir un rendu exact sur une page de test X privée avant de la publier.

>[!ENDSHADEBOX]

Adobe Campaign est fourni avec un module **Social Marketing** qui permet d’interagir avec la clientèle et des prospects via X (anciennement Twitter).

Une fois l’intégration configurée, vous pouvez :

* Envoyer des messages directs à vos abonnées et abonnés
* Publier sur votre compte X
* Collectez de nouveaux contacts en récupérant les données de profil. Vous pourrez alors exécuter des campagnes de ciblage et, lorsque cela est possible, mettre en œuvre des stratégies cross-canal. Cette action nécessite le consentement de l’utilisateur ou de l’utilisatrice.


Les étapes de configuration pour intégrer votre compte X à Adobe Campaign sont décrites dans [Utilisation de Campaign et X (Twitter)](../connect/ac-tw.md).

## Créer et publier une publication X {#publish-on-tw}

Pour publier un message sur votre compte X, procédez comme suit :

1. Créer une diffusion X

   Créez une diffusion basée sur le modèle de diffusion **[!UICONTROL Tweeter (Twitter)]**.

   ![Nouvelle boîte de dialogue de diffusion avec le modèle de diffusion Tweeter (twitter) sélectionné dans la liste des modèles](assets/tw-new-delivery.png)

1. Sélection de la cible principale

   Vous devez sélectionner le ou les comptes auxquels vous souhaitez envoyer des publications.

   ![Boîte de dialogue de la cible Select sur l’onglet Cible principale avec la cible du compte Twitter et le bouton Ajouter en surbrillance](assets/tw-define-target.png)

   1. Cliquez sur le lien **[!UICONTROL Pour]**.
   1. Cliquez sur le bouton **[!UICONTROL Ajouter]**.
   1. Sélectionnez **[!UICONTROL Un compte Twitter]**.
   1. Dans le champ **[!UICONTROL Dossier]**, sélectionnez le dossier de services contenant votre compte X. Sélectionnez ensuite le compte X auquel vous souhaitez envoyer votre publication.

1. Sélection de la cible du BAT

   L’onglet **[!UICONTROL Cible des BAT]** vous permet de définir le compte X à utiliser pour les diffusions test avant la diffusion finale.

   Comme indiqué dans les [étapes de configuration](../connect/ac-tw.md#tw-test-account), vous devez créer un compte X de test privé dédié à l’envoi de BAT.

   >[!NOTE]
   >
   >Si vous utilisez le même compte de test X pour toutes vos diffusions, vous pouvez enregistrer la cible des BAT dans le modèle de diffusion **[!UICONTROL Poster]**, accessible à partir du nœud **[!UICONTROL Ressources > Modèles > Modèles de diffusion]**. La cible des BAT sera alors renseignée par défaut pour chaque nouvelle diffusion.

1. Définition du contenu de votre publication

   Saisissez le contenu de votre publication dans l&#39;onglet **[!UICONTROL Contenu]**.

   ![Onglet Contenu d&#39;une diffusion Tweeter avec saisie du texte de la publication et d&#39;un champ de personnalisation](assets/tw-delivery-content.png)

   >[!CAUTION]
   >
   >Lors de la publication sur X, les restrictions suivantes s’appliquent :
   >
   >* Le message ne peut pas dépasser 140 caractères.
   >* Le format HTML n&#39;est pas supporté.
   >

1. Prévisualisation de votre publication

   Accédez à l&#39;onglet **[!UICONTROL Aperçu]** pour vérifier le rendu de votre publication.

   ![Onglet Aperçu d&#39;une diffusion Tweet affichant le texte de publication rendu avec le nom du service](assets/tw-delivery-preview.png)

   1. Cliquez sur l&#39;onglet **[!UICONTROL Aperçu]**.
   1. Cliquez sur le menu déroulant **[!UICONTROL Tester la personnalisation]** et sélectionnez **[!UICONTROL Service]**.
   1. Dans le champ **[!UICONTROL Dossier]**, sélectionnez le dossier de services contenant votre compte X.

1. Envoi d&#39;un BAT

   Avant de publier votre publication, veillez à la valider en envoyant un BAT de votre publication : vous pouvez ensuite obtenir un rendu exact de la publication sur une page de test X privée.

1. Publication du message

   1. Une fois le contenu validé, cliquez sur le bouton **[!UICONTROL Envoyer]**.
   1. Choisissez **[!UICONTROL Diffuser dès que possible]** et cliquez sur le bouton **[!UICONTROL Analyser]**.
   1. Une fois l&#39;analyse terminée, vérifiez le résultat de l&#39;analyse.
   1. Cliquez sur le bouton **[!UICONTROL Confirmer l&#39;envoi]**, puis cliquez sur **[!UICONTROL Oui]**.

## Envoi de messages directs à des abonnés {#direct-tw-messages}

Le workflow technique **[!UICONTROL Synchronisation des comptes X]** récupère la liste des abonnées et abonnés X afin que vous puissiez leur envoyer des messages directs. [En savoir plus](../connect/ac-tw.md#synchro-tw-accounts)

Pour envoyer des messages directs à vos abonnés, procédez comme suit :

1. Créez une diffusion X basée sur le modèle de diffusion intégré **[!UICONTROL Tweeter (Direct Message)]**.

1. Sélection de la cible principale

   ![Boîte de dialogue Select Target avec mappage des abonnements des visiteurs et bouton Ajouter en surbrillance pour un message direct](assets/tw-dm-define-target.png)

   1. Sélectionnez le lien **[!UICONTROL À]** et le bouton **[!UICONTROL Ajouter]**.

   1. Choisir un type de ciblage

      * Sélectionnez **[!UICONTROL Abonnés d’un compte Twitter]** pour envoyer un message direct à tous vos abonnés.

      * Sélectionnez **[!UICONTROL Conditions des filtres]** pour définir une requête et afficher son résultat. Découvrez comment créer un filtre dans [Filtres avancés](../audiences/create-filters.md#advanced-filters).

1. Sélectionnez la cible du BAT dans l’onglet **[!UICONTROL Cible des BAT]** : ce compte recevra le BAT de votre message direct.

   Comme indiqué dans les [étapes de configuration](../connect/ac-tw.md#tw-test-account), vous devez créer un compte test X privé dédié à l’envoi de BAT.


   >[!NOTE]
   >
   >Si vous souhaitez envoyer tous les BAT de vos messages directs au même compte X, vous pouvez enregistrer la cible du BAT dans le modèle de diffusion **[!UICONTROL Poster (message direct)]**, accessible via le nœud **[!UICONTROL Ressources > Modèles > Modèles de diffusion]**.

1. Saisissez le contenu du message dans l&#39;onglet **[!UICONTROL Contenu]**.

   ![Onglet Contenu d&#39;une diffusion de messages directs Twitter avec du texte de message personnalisé](assets/tw-dm-content.png)

   Comme pour une diffusion par e-mail, il est possible d&#39;utiliser les champs de personnalisation, par exemple si vous souhaitez ajouter le nom de l&#39;abonné dans le corps du message. En savoir plus dans [Prise en main de la personnalisation](../send/personalize.md).

1. Prévisualisez votre message

   Accédez à l&#39;onglet **[!UICONTROL Aperçu]** pour vérifier le rendu de votre publication.

   ![Onglet Aperçu d&#39;un message direct Twitter affichant le texte personnalisé pour un abonné sélectionné](assets/tw-dm-preview.png)

   1. Cliquez sur l&#39;onglet **[!UICONTROL Aperçu]**.
   1. Cliquez sur le menu déroulant **[!UICONTROL Tester la personnalisation]** et sélectionnez **[!UICONTROL Abonnements des visiteurs]**.
   1. Choisissez un compte X avec lequel vous souhaitez tester l’aperçu.

1. Envoi d&#39;un BAT

   Avant d’envoyer votre message, veillez à le valider en [envoyant un BAT vers un compte test](../send/preview-and-proof.md) : vous pouvez ensuite obtenir un rendu exact du message sur un compte X privé et vérifier le contenu et la personnalisation.

1. Envoi du message direct

   1. Une fois le contenu validé, cliquez sur le bouton **[!UICONTROL Envoyer]**.
   1. Choisissez **[!UICONTROL Diffuser dès que possible]** et cliquez sur le bouton **[!UICONTROL Analyser]**.
   1. Une fois l&#39;analyse terminée, vérifiez le résultat de l&#39;analyse.
   1. Cliquez sur le bouton **[!UICONTROL Confirmer l&#39;envoi]**, puis cliquez sur **[!UICONTROL Oui]**.

>[!CAUTION]
>
>Vous ne pouvez pas envoyer plus de 250 messages directs par jour. Pour éviter de dépasser ce seuil, vous pouvez effectuer une diffusion par vagues. Pour plus d’informations à ce sujet, consultez cette [section](configure-and-send.md#sending-using-multiple-waves).


## Accès aux données de suivi {#tw-tracking}

Dans le modèle de diffusion **[!UICONTROL Tweet]** natif, le tracking est activé par défaut.

Les données de tracking sont visualisables dans les rapports de diffusion et dans l&#39;onglet **[!UICONTROL Modifier > Tracking]** de la diffusion et du service.

La configuration du tracking est le même que pour une diffusion e-mail. En savoir plus sur le [tracking](tracking.md).

