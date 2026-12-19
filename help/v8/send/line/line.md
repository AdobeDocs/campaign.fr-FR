---
title: Envoi de messages LINE directs avec Adobe Campaign
description: Prise en main des messages LINE
feature: Line App
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 4de3b2c2-7eb7-4fd9-9350-64a6e9e2b7f8
TQID: 'https://experienceleague.adobe.com/urm8-2koO46hRe8XeCDoKYVU-WDqxM7tq0TwqDC8Sc0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1781'
ht-degree: 68%
---
# Création de diffusions LINE

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer le canal LINE, créer une diffusion, définir le type de contenu et accéder aux rapports afin d&#39;envoyer des messages LINE et de mesurer l&#39;efficacité de votre diffusion.

>[!ENDSHADEBOX]

LINE est une application gratuite de messagerie instantanée, d’appels vocaux et vidéo, disponible sur tous les appareils mobiles et sur PC. Vous pouvez utiliser Adobe Campaign pour envoyer des messages LINE.

[!DNL LINE] peut également être associé au module des messages transactionnels pour envoyer des messages en temps réel sur l&#39;application [!DNL LINE] installée sur les appareils mobiles des clients. Pour en savoir plus à ce sujet, consultez cette [page](https://experienceleague.adobe.com/fr/docs/campaign-classic/using/transactional-messaging/configure-transactional-messaging/transactional-messaging-architecture#transactional-messaging-and-line) dans la documentation de Campaign Classic v7.

![Conversation de l&#39;application LINE affichant un message texte reçu d&#39;un compte de boutique](assets/line_message.png)

Pour utiliser le canal [!DNL LINE], les étapes sont les suivantes :

1. [Configuration du canal LINE](#setting-up-line-channel)
1. [Création dʼune diffusion](#creating-the-delivery)
1. [Configuration du type de contenu](#defining-the-content)
1. [Su de la diffusion (tracking, mise en quarantaine, rapports, etc.)](#accessing-reports)

## Configuration du canal LINE {#setting-up-line-channel}

Avant de créer un compte [!DNL LINE] et un compte externe, le package LINE doit être installé sur votre instance. Contactez votre représentant Adobe.

Vous devez d&#39;abord créer un compte [!DNL LINE] afin de pouvoir ensuite l&#39;associer à Adobe Campaign. Vous pouvez ensuite envoyer des messages [!DNL LINE] aux utilisateurs qui ont ajouté votre compte [!DNL LINE] dans leur application mobile. Les comptes externes et le compte [!DNL LINE] ne peuvent être gérés que par l&#39;administrateur fonctionnel de la plateforme.

Pour créer et configurer un compte [!DNL LINE], consultez la [documentation destinée aux développeurs LINE](https://developers.line.me/).

### Création et configuration du service LINE {#configure-line-service}

Pour créer votre service [!DNL LINE] :

1. Sur la page d&#39;accueil d&#39;Adobe Campaign Classic, sélectionnez l&#39;onglet **[!UICONTROL Profils et Cibles]**.

1. Dans le menu de gauche, sélectionnez **[!UICONTROL Services et abonnements]** et cliquez sur **[!UICONTROL Créer]**.

   ![Liste des services et abonnements avec le bouton Créer en surbrillance](assets/line_service_1.png)

1. Ajoutez un **[!UICONTROL libellé]** et un **[!UICONTROL nom interne]** à votre nouveau service.

1. Sélectionnez **[!UICONTROL LINE]** dans la liste déroulante **[!UICONTROL Type]**.

   ![Boîte de dialogue de création de service avec LINE sélectionnée dans la liste déroulante Type](assets/line_service_2.png)

1. Cliquez sur **[!UICONTROL Enregistrer]**.

Pour plus d&#39;informations sur les abonnements et les services, voir [Gestion des abonnements](../../start/subscriptions.md).

### Configuration du compte externe LINE {#configure-line-external}

Après avoir créé votre service [!DNL LINE], vous devez configurer le compte externe [!DNL LINE] sur Adobe Campaign :

1. Dans l&#39;arborescence **[!UICONTROL Administration]** > **[!UICONTROL Plateforme]**, cliquez sur l&#39;onglet **[!UICONTROL Comptes externes]**.

1. Sélectionnez le compte externe **[!UICONTROL Routage LINE V2]** intégré.

   ![Liste des comptes externes avec le compte de routage LINE V2 intégré sélectionné](assets/line_config.png)

1. Cliquez sur l&#39;onglet **[!UICONTROL LINE]** de votre compte externe pour commencer à le configurer. Remplissez les champs suivants :

   ![Onglet LINE du compte externe avec les champs identifiant du canal, clé secrète, jeton d&#39;accès et service d&#39;abonnement LINE](assets/line_config_2.png)

   * **[!UICONTROL Alias du canal]**&#x200B;[!DNL LINE] : est fourni via votre compte dans l&#39;onglet **[!UICONTROL Channels]** > **[!UICONTROL Technical configuration]**.
   * **[!UICONTROL Identifiant du canal]**&#x200B;[!DNL LINE] : est fourni via votre compte dans l&#39;onglet **[!UICONTROL Channels]**> **[!UICONTROL Basic Information panel]**.
   * **[!UICONTROL Clé secrète du canal]**&#x200B;[!DNL LINE] : est fourni via votre compte dans l&#39;onglet **[!UICONTROL Channels]**> **[!UICONTROL Basic Information panel]**.
   * **[!UICONTROL Jeton d&#39;accès]**&#x200B;[!DNL LINE] : est fourni via votre compte sur le portail destiné aux développeurs ou en cliquant sur le bouton **[!UICONTROL Récupérer le jeton d&#39;accès]**.
   * **[!UICONTROL Date d&#39;expiration du jeton d&#39;accès]** : permet de spécifier la date d&#39;expiration d&#39;Access token.
   * **[!UICONTROL Service d&#39;abonnement LINE]** : permet de spécifier le service auquel les utilisateurs seront abonnés.

1. Une fois la configuration effectuée, cliquez sur **[!UICONTROL Enregistrer]**.

1. Dans l&#39;**[!UICONTROL Explorateur]**, sélectionnez **[!UICONTROL Administration]** > **[!UICONTROL Exploitation]** > **[!UICONTROL Workflows techniques]** > **[!UICONTROL Workflows LINE]** pour vérifier si la **[!UICONTROL mise à jour du jeton d&#39;accès LINE V2 (updateLineAccessToken)]** et les workflows **[!UICONTROL Nettoyage des utilisateurs LINE bloqués (deleteBlockedLineUsers)]** ont commencé.

[!DNL LINE] est maintenant configuré dans Adobe Campaign. Vous pouvez commencer à créer et à envoyer des diffusions LINE aux abonnés.

## Création d&#39;une diffusion LINE {#creating-the-delivery}

>[!NOTE]
>
>Lors de l&#39;envoi initial d&#39;une diffusion [!DNL LINE] à un nouveau destinataire, vous devez y ajouter le message LINE officiel concernant les conditions d&#39;utilisation et de consentement. Le message officiel est disponible sur le [lien suivant](https://terms.line.me/OA_privacy/).

Pour créer une diffusion [!DNL LINE] vous devez suivre les étapes suivantes :

1. Depuis l&#39;onglet **[!UICONTROL Campagnes]**, sélectionnez **[!UICONTROL Diffusions]** puis cliquez sur le bouton **[!UICONTROL Créer]**.

   ![Liste des diffusions dans l&#39;onglet Campagnes avec le bouton Créer en surbrillance](assets/line_message_07.png)

1. Sélectionnez le modèle de diffusion **[!UICONTROL Diffusion LINE V2]**.

   ![Nouvelle boîte de dialogue de diffusion avec le modèle de diffusion LINE V2 sélectionné](assets/line_message_01.png)

1. Identifiez votre diffusion avec un **[!UICONTROL Libellé]**, un **[!UICONTROL Code de diffusion]** et une **[!UICONTROL Description]**. Voir à ce sujet la section [Créer la diffusion](../../start/create-message.md#create-the-delivery).

1. Cliquez sur **[!UICONTROL Continuer]** pour valider la création de votre diffusion.

1. Dans l&#39;éditeur de diffusion, sélectionnez **[!UICONTROL Pour]** afin de cibler les destinataires de votre diffusion [!DNL LINE]. Le ciblage est réalisé sur **[!UICONTROL les abonnements des visiteurs (nms:visitorSub)]**.

   Pour plus d&#39;informations, voir [Utilisation des mappings de ciblage](../../audiences/target-mappings.md).

   ![Diffusion LINE V2 avec le lien À mis en surbrillance et une liste de messages LINE vide](assets/line_message_08.png)

1. Cliquez sur **[!UICONTROL Ajouter]** pour sélectionner la **[!UICONTROL population cible de la diffusion]**.

   ![Boîte de dialogue de la cible Select, onglet Cible principale, avec le bouton Ajouter pour la population cible de la diffusion](assets/line_message_09.png)

1. Choisissez si vous souhaitez cibler directement les abonnés [!DNL LINE] ou si vous souhaitez cibler les utilisateurs en fonction de leur abonnement [!DNL LINE] et cliquez sur **[!UICONTROL Suivant]**. Dans cet exemple, nous avons sélectionné **[!UICONTROL Par abonnement LINE V2]**.

1. Sélectionnez **[!UICONTROL Line-V2]** dans la liste déroulante **[!UICONTROL Dossier]**, puis votre service [!DNL LINE]. Cliquez sur **[!UICONTROL Terminer]** puis sur **[!UICONTROL Ok]** pour commencer à personnaliser votre diffusion.

   ![Boîte de dialogue de l&#39;élément cible avec le dossier LINE-V2 et le service LINESVC sélectionné](assets/line_message_10.png)

1. Dans l’éditeur de diffusion, cliquez sur **[!UICONTROL Ajouter]** pour ajouter un ou plusieurs messages et sélectionnez le **[!UICONTROL Type de contenu]**.

   Pour plus d&#39;informations sur les différents **[!UICONTROL types de contenu]** disponibles, consultez la section [Définition du type de contenu](#defining-the-content).

   ![Diffusion LINE V2 ciblant les abonnés du service avec le bouton Ajouter mis en surbrillance dans la section Message LINE](assets/line_message_11.png)

1. Lorsque votre diffusion est correctement créée et paramétrée, vous pouvez l&#39;envoyer à la cible définie précédemment.

   Pour plus d&#39;informations sur l&#39;envoi d&#39;une diffusion, voir la section [Envoyer les messages](../configure-and-send.md).

1. Une fois votre message envoyé, accédez à votre rapport pour mesurer l&#39;efficacité de votre diffusion.

   Pour plus d&#39;informations sur les rapports [!DNL LINE], voir [Consultation des rapports](#accessing-reports).

## Définition du type de contenu {#defining-the-content}

Pour définir le contenu d&#39;une diffusion [!DNL LINE], vous devez d&#39;abord ajouter un type de message à votre diffusion. Chaque diffusion [!DNL LINE] peut contenir jusqu&#39;à 5 messages.

Vous pouvez effectuer un choix entre trois types de messages :

* [Message texte](#configuring-a-text-message-delivery)
* [Image et lien](#configuring-an-image-and-link-delivery)
* [Message vidéo](#configuring-a-video-message-delivery)

### Paramétrer une diffusion de type Message texte {#configuring-a-text-message-delivery}

>[!NOTE]
>
>La syntaxe `<%@ include option='NmsServer_URL' %>/webApp/APP3?id=<%=escapeUrl(cryptString(visitor.id))%>` permet d&#39;inclure un lien vers une application web dans un message LINE.

Une diffusion [!DNL LINE] de type **[!UICONTROL Message texte]** est un message envoyé aux destinataires sous forme de texte.

![Éditeur de messages LINE avec type de message texte et texte promotionnel de trois paragraphes dans l&#39;onglet Contenu](assets/line_message_02.png)

La configuration de ce type de message est similaire à la configuration du format **[!UICONTROL texte]** dans un e-mail. Pour plus d&#39;informations, consultez cette [page](../defining-the-email-content.md#message-content).

### Paramétrer une diffusion de type Image et lien {#configuring-an-image-and-link-delivery}

Une diffusion de type **[!UICONTROL Image et lien]** est un message envoyé aux destinataires sous la forme d&#39;une image pouvant contenir une ou plusieurs URL.[!DNL LINE]

Vous pouvez utiliser :

* une **[!UICONTROL image personnalisée]**,

  >[!NOTE]
  >
  >Vous pouvez utiliser la variable **%SIZE%** pour optimiser l&#39;affichage de l&#39;image en fonction de la taille de l&#39;écran de l&#39;appareil mobile du destinataire de la diffusion.

  ![Image et message de lien avec image personnalisée sélectionnée, URL de l’image et champs Texte secondaire mis en surbrillance](assets/line_message_04.png)

* une **[!UICONTROL URL d&#39;image]** par taille d&#39;écran de l&#39;appareil,

  ![Message d’image et de lien avec Définir les images par taille d’écran d’appareil sélectionnée et quatre champs d’URL d’image par résolution](assets/line_message_03.png)

  L&#39;option **[!UICONTROL Définir les images par taille d&#39;écran d&#39;appareil]** vous permet d&#39;utiliser différentes résolutions d&#39;image pour optimiser la visibilité de la diffusion sur les appareils mobiles. Seules les images de même hauteur et largeur sont prises en charge.

  Les images peuvent être définies en fonction de la taille de l&#39;écran :

  * 1040 px
  * 700 px
  * 460 px
  * 300 px
  * 240 px

  >[!CAUTION]
  >
  >La taille 1 040 x 1 040 px est obligatoire pour toutes les images LINE avec un lien.

  Vous devez ensuite ajouter un texte alternatif qui apparaîtra en pop-up sur l&#39;appareil mobile du destinataire.

* et les **[!UICONTROL Liens]**.

  La section **[!UICONTROL Liens]** permet d’effectuer un choix parmi différentes dispositions qui divisent votre image en plusieurs zones cliquables. Vous pouvez ensuite affecter à chacune d&#39;elles une **[!UICONTROL URL de lien]** dédiée.

  ![Section de liens avec une disposition à trois régions sélectionnée et un champ URL de lien pour chacune des régions A, B et C](assets/line_message_05.png)

### Paramétrage d&#39;une diffusion de type Message vidéo {#configuring-a-video-message-delivery}

Une diffusion de type **[!UICONTROL Message vidéo]** [!DNL LINE] est un message envoyé aux destinataires sous la forme d&#39;une vidéo pouvant contenir une URL.

Le champ **[!UICONTROL URL de l&#39;image d&#39;aperçu]** permet d&#39;ajouter l&#39;URL d&#39;une image d&#39;aperçu avec une limite de caractères de 1 000. Les formats JPEG et PNG sont pris en charge avec une taille de fichier limitée à 1 Mo.

Le champ **[!UICONTROL URL de l&#39;image vidéo]** vous permet d&#39;ajouter l&#39;URL de votre fichier vidéo avec une limite de caractères de 1 000. Seul le format mp4 est pris en charge avec une taille de fichier limitée à 200 Mo.

Veuillez noter que les vidéos larges ou de grande taille peuvent être recadrées lors de la lecture sur certains appareils.

![Contenu du message vidéo avec les champs URL de l&#39;image d&#39;aperçu et URL de l&#39;image vidéo](assets/line_message_06.png)

## Accès aux rapports {#accessing-reports}

Après l&#39;envoi de votre diffusion, vous pouvez afficher vos rapports [!DNL LINE] à partir du menu **[!UICONTROL Gestion de campagnes]** > **[!UICONTROL Diffusions]** à partir de l&#39;**[!UICONTROL Explorateur]**.

>[!NOTE]
>
>Les rapports de suivi indiquent le taux de clics. [!DNL LINE] ne prend pas en compte le taux d&#39;ouverture.

![Résumé de la diffusion LINE avec l&#39;onglet Rapports mis en surbrillance en regard de Général](assets/line_reports_01.png)

Pour les rapports de service [!DNL LINE], accédez au menu **[!UICONTROL Profils et Cibles]** > **[!UICONTROL Services et abonnements]** > **[!UICONTROL LINE-V2]** à partir de l&#39;onglet **[!UICONTROL Explorateur]**. Cliquez ensuite sur l&#39;icône **[!UICONTROL Rapports]** dans le service [!DNL LINE].

Tableau de bord du service ![LINESVC avec l&#39;onglet Rapports mis en surbrillance en regard de Général](assets/line_reports.png)

## Exemple : créer et envoyer un message LINE personnalisé {#example--create-and-send-a-personalized-line-message}

Dans cet exemple, nous allons créer et paramétrer un message texte et une image contenant des données qui seront personnalisées en fonction du destinataire.

1. Créez votre diffusion [!DNL LINE] en cliquant sur le bouton **[!UICONTROL Créer]** depuis l&#39;onglet **[!UICONTROL Campagne]**.

   ![Liste des diffusions dans l&#39;onglet Campagnes avec le bouton Créer en surbrillance](assets/line_usecase.png)

1. Sélectionnez le modèle de diffusion **[!UICONTROL Diffusion LINE V2]** et nommez votre diffusion.

   ![Nouvelle boîte de dialogue de diffusion avec le modèle de diffusion LINE V2 sélectionné dans la liste déroulante](assets/line_usecase_01.png)

1. Dans la fenêtre de paramétrage de votre diffusion, sélectionnez votre population cible.

   Pour plus d&#39;informations, voir la section [Identification des populations ciblées](../../start/create-message.md#target-population).

   ![Diffusion avec le lien À et la boîte de dialogue Select Target affichant le bouton Ajouter pour définir la population cible](assets/line_usecase_02.png)

1. Cliquez sur **[!UICONTROL Ajouter]** pour créer votre message et sélectionnez le **[!UICONTROL Type de contenu]**.

   Nous voulons d&#39;abord créer un **[!UICONTROL message texte]**.

   ![Éditeur de messages LINE avec le type Message défini sur Message texte et un texte de bienvenue avec un code promotion](assets/line_usecase_03.png)

1. Positionnez votre curseur à l&#39;endroit où vous souhaitez insérer le texte personnalisé, cliquez sur l&#39;icône déroulante, puis sélectionnez **[!UICONTROL Visiteur]** > **[!UICONTROL Prénom]**.

   ![Menu Personalization avec Visiteur, puis Prénom sélectionné pour insérer le prénom dans le texte](assets/line_usecase_05.png)

1. Suivez la même procédure pour ajouter une image, en sélectionnant **[!UICONTROL Image et liens]** dans la liste déroulante **[!UICONTROL Type de message]**.

   Ajoutez l&#39;**[!UICONTROL image URL]**.

   ![Image et lien du message avec le type de message, l&#39;URL de l&#39;image et le texte de remplacement 20 % de réduction renseignés](assets/line_usecase_07.png)

1. Dans la section **[!UICONTROL Liens]**, sélectionnez la disposition qui divisera l’image en plusieurs zones cliquables.

1. Attribuez une URL à chaque zone géographique de votre image.

   ![Message d&#39;image et de lien avec deux régions, A et B, chacune avec sa propre URL de lien mise en surbrillance](assets/line_usecase_08.png)

1. Sauvegardez votre diffusion puis cliquez sur **[!UICONTROL Envoyer]** afin de l&#39;analyser puis de l&#39;envoyer à la cible.

   La diffusion est envoyée à la cible :

   ![Réception d&#39;un message LINE avec un message de salutations personnalisé, du texte de code promotion et une image de 20 % de réduction sur les chaussures](assets/line_usecase_06.png)

