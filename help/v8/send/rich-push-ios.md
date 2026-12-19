---
audience: end-user
title: Concevoir une diffusion de notification push iOS enrichie
description: Découvrir comment concevoir une diffusion de notification push iOS enrichie avec Adobe Campaign Web
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 75a57ddb-558e-4dd2-a684-e63e51545554
TQID: 'https://experienceleague.adobe.com/dsY9ca4rRoixG-P-u6SG4gjfRCcT4xtjST7H7ZEiS70'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1541'
ht-degree: 77%
---
# Concevoir une diffusion de notification push iOS enrichie {#rich-push}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment définir du contenu push riche iOS avec les modèles Par défaut, De base, Carrousel et Minuteur, et comment définir le son, le badge et les options avancées afin de personnaliser davantage vos notifications push.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Avant de concevoir une notification push enrichie, vous devez d’abord configurer votre connecteur V2. Consultez [cette page](https://experienceleague.adobe.com/fr/docs/campaign-classic/using/sending-messages/sending-push-notifications/configure-the-mobile-app/configuring-the-mobile-application) pour accéder à la procédure détaillée.

## Définir le contenu d’une notification iOS {#push-message}

Une fois votre diffusion push créée, vous pouvez définir son contenu à l’aide d’un des modèles suivants :

* Le **modèle par défaut** vous permet d’envoyer des notifications avec une simple icône et une image associée.

* Le **modèle de base** peut inclure du texte, des images et des boutons dans vos notifications.

* Le **carousel** vous permet d’envoyer des notifications avec du texte et plusieurs images que les utilisateurs et utilisatrices peuvent faire défiler.

Accédez aux onglets ci-dessous pour en savoir plus sur la personnalisation de ces modèles.

>[!BEGINTABS]

>[!TAB Par défaut]

1. Sélectionnez **[!UICONTROL Notification générale (alerte, son, pastille)]** comme **[!UICONTROL Type de notification]**.

1. Dans le menu déroulant **[!UICONTROL Type de notification]**, sélectionnez **[!UICONTROL Par défaut]**.

   ![Onglet Général avec la liste déroulante Type de notification par défaut, De base, Carrousel et Minuteur](assets/rich_push_ios_default_1.png)

1. Dans le champ **[!UICONTROL Titre]**, saisissez le libellé du titre qui doit apparaître dans la liste des notifications disponibles depuis le centre de notifications.

   Ce champ vous permet de définir la valeur du paramètre **Titre** de la payload de notification iOS.

1. Vous pouvez éventuellement ajouter un **[!UICONTROL Sous-titre]**, qui correspond à la valeur du paramètre **sous-titre** du payload de notification iOS.

1. Saisissez le contenu du message dans la section **[!UICONTROL Contenu du message]** de l’assistant.

   ![Onglet Général avec Type de notification par défaut, titre et contenu du message renseigné](assets/rich_push_ios_default_2.png)

1. Accédez à l’onglet **[!UICONTROL Son et pastille]** pour personnaliser des paramètres supplémentaires tels que les options de son et de pastille pour vos notifications. [En savoir plus](#sound-badge)

   ![Onglet Son et pastille avec l&#39;option Nettoyer la pastille activée, paramètres Mode d&#39;alerte critique et Nom du son](assets/rich_push_ios_default_3.png)

1. Dans l’onglet **[!UICONTROL Variables de l’application]**, vos **[!UICONTROL variables d’application]** sont automatiquement ajoutées. Elles permettent de définir le comportement des notifications. Par exemple, vous pouvez configurer l’affichage d’un écran spécifique lorsque l’utilisateur active la notification.

1. Pour une personnalisation plus poussée, explorez les **[!UICONTROL options avancées]** disponibles pour vos notifications push. [En savoir plus](#push-advanced)

   ![Onglet Avancé avec les champs Thread-id, Catégorie, ID de contenu Target, Image de Launch et Score de pertinence](assets/rich_push_ios_default_4.png)

1. Une fois la notification configurée, cliquez sur l&#39;onglet **[!UICONTROL Aperçu]** pour la prévisualiser.

>[!TAB De base]

1. Sélectionnez **[!UICONTROL Notification générale (alerte, son, pastille)]** comme **[!UICONTROL Type de notification]**.

1. Dans le menu déroulant **[!UICONTROL Type de notification]**, sélectionnez **[!UICONTROL De base]**.

   Liste déroulante ![Type de notification avec l’option De base sélectionnée, en ajoutant les champs Titre développé et Message développé](assets/rich_push_ios_basic_1.png)

1. Pour composer votre message, saisissez votre texte dans les champs **[!UICONTROL Titre]**, **[!UICONTROL Message étendu]**, **[!UICONTROL Message]** et **[!UICONTROL Message étendu]**.

   Le texte **[!UICONTROL Message]** s’affiche dans la vue réduite, alors que le **[!UICONTROL Message étendu]** s’affiche lorsque la notification est développée.

   ![Notification de base avec champs Titre, Titre développé, Message et Message développé renseignés](assets/rich_push_ios_basic_2.png)

1. Vous pouvez éventuellement ajouter un **[!UICONTROL Sous-titre]**, qui correspond à la valeur du paramètre **sous-titre** du payload de notification iOS.

1. Accédez à l’onglet **[!UICONTROL Son et pastille]** pour personnaliser des paramètres supplémentaires tels que les options de son et de pastille pour vos notifications. [En savoir plus](#sound-badge)

1. Dans l’onglet **[!UICONTROL Variables de l’application]**, vos **[!UICONTROL variables d’application]** sont automatiquement ajoutées. Elles permettent de définir le comportement des notifications. Par exemple, vous pouvez configurer l’affichage d’un écran spécifique lorsque l’utilisateur active la notification.

1. Pour une personnalisation plus poussée, explorez les **[!UICONTROL options avancées]** disponibles pour vos notifications push. [En savoir plus](#push-advanced)

   ![Onglet Avancé avec les champs Thread-id, Catégorie, ID de contenu Target, Image de Launch et Score de pertinence](assets/rich_push_ios_default_4.png)

1. Dans le menu **[!UICONTROL Options des couleurs]**, saisissez les codes hexadécimaux des couleurs de votre **[!UICONTROL Titre]**, **[!UICONTROL Message]** et **[!UICONTROL Arrière-plan]**.

   ![Onglet Options de couleur avec les champs Couleur du titre, Couleur du message et Couleur d’arrière-plan](assets/rich_push_ios_basic_3.png)

Une fois que vous avez défini le contenu de votre message, vous pouvez utiliser des personnes abonnées de test pour prévisualiser et tester le message.

>[!TAB Carrousel]

1. Sélectionnez **[!UICONTROL Notification générale (alerte, son, pastille)]** comme **[!UICONTROL Type de notification]**.

1. Dans le menu déroulant **[!UICONTROL Type de notification]**, sélectionnez **[!UICONTROL Carrousel]**.

   ![Liste déroulante Type de notification avec le carrousel sélectionné, ajout des onglets Options de couleur et Options de carrousel](assets/rich_push_ios_carousel_1.png)

1. Pour composer votre message, saisissez votre texte dans les champs **[!UICONTROL Titre]**, **[!UICONTROL Message étendu]** et **[!UICONTROL Message]**.

   ![Notification du carrousel avec champs Titre, Titre développé et Message renseignés](assets/rich_push_ios_carousel_2.png)

1. Accédez à l’onglet **[!UICONTROL Son et pastille]** pour personnaliser des paramètres supplémentaires tels que les options de son et de pastille pour vos notifications. [En savoir plus](#sound-badge)

1. Dans l’onglet **[!UICONTROL Variables de l’application]**, vos **[!UICONTROL variables d’application]** sont automatiquement ajoutées. Elles permettent de définir le comportement des notifications. Par exemple, vous pouvez configurer l’affichage d’un écran spécifique lorsque l’utilisateur active la notification.

   ![Onglet Avancé d’une notification de carrousel avec les champs Thread-id, Target Content id et ClickAction](assets/rich_push_ios_carousel_4.png)

1. Pour une personnalisation plus poussée, explorez les **[!UICONTROL options avancées]** disponibles pour vos notifications push. [En savoir plus](#push-advanced)

1. Dans le menu **[!UICONTROL Options des couleurs]**, saisissez les codes hexadécimaux des couleurs de votre **[!UICONTROL Titre]**, **[!UICONTROL Message]** et **[!UICONTROL Arrière-plan]**.

1. Choisissez le fonctionnement du **[!UICONTROL carrousel]** dans l’onglet **[!UICONTROL Options de carrousel]** :

   * **[!UICONTROL Auto]** : fait automatiquement défiler les images sous forme de diapositives, selon des transitions à intervalles prédéfinis.
   * **[!UICONTROL Manuel]** : permet de passer manuellement d’une diapositive à l’autre pour naviguer dans les images.

1. Cliquez sur **[!UICONTROL Ajouter une image]** et saisissez l’**[!UICONTROL URL de l’image]**, le **[!UICONTROL texte]** et l’**[!UICONTROL URL de l’action]**.

   Veillez à inclure trois images minimum et cinq maximum.

   ![Onglet Options de carrousel avec mode de fonctionnement manuel et liste d&#39;images avec URI d&#39;action](assets/rich_push_ios_carousel_3.png)

Une fois que vous avez défini le contenu de votre message, vous pouvez utiliser des personnes abonnées de test pour prévisualiser et tester le message.

>[!TAB Retardateur]

1. Sélectionnez **[!UICONTROL Notification générale (alerte, son, pastille)]** comme **[!UICONTROL Type de notification]**.

1. Dans le menu déroulant **[!UICONTROL Type de notification]**, sélectionnez **[!UICONTROL Retardateur]**.

   ![Liste déroulante Type de notification avec Minuteur sélectionné, ajout des onglets Options de couleur et Options de minuteur](assets/rich_push_ios_timer_1.png)

1. Pour composer votre message, saisissez le texte dans les champs **[!UICONTROL Titre]**, **[!UICONTROL Titre développé]**, **[!UICONTROL Message]** et **[!UICONTROL Message développé]**.

   Le texte **[!UICONTROL Message]** s’affiche dans la vue réduite, alors que le **[!UICONTROL Message étendu]** s’affiche lorsque la notification est développée.

   ![Notification du minuteur avec champs Titre, Titre développé et Message renseignés](assets/rich_push_ios_timer_2.png)

1. Vous pouvez éventuellement ajouter un **[!UICONTROL Sous-titre]**, qui correspond à la valeur du paramètre **sous-titre** du payload de notification iOS.

1. Accédez à l’onglet **[!UICONTROL Son et pastille]** pour personnaliser des paramètres supplémentaires tels que les options de son et de pastille pour vos notifications. [En savoir plus](#sound-badge)

1. Dans l’onglet **[!UICONTROL Variables de l’application]**, vos **[!UICONTROL variables d’application]** sont automatiquement ajoutées. Elles permettent de définir le comportement des notifications. Par exemple, vous pouvez configurer l’affichage d’un écran spécifique lorsque l’utilisateur active la notification.

1. Pour une personnalisation plus poussée, explorez les **[!UICONTROL options avancées]** disponibles pour vos notifications push. [En savoir plus](#push-advanced)

1. Dans le menu **[!UICONTROL Options des couleurs]**, saisissez les codes hexadécimaux des couleurs de votre **[!UICONTROL Titre]**, **[!UICONTROL Message]** et **[!UICONTROL Arrière-plan]**.

   ![Onglet Options de couleur avec les champs Couleur du titre, Couleur du message, Couleur d&#39;arrière-plan et Couleur du minuteur](assets/rich_push_ios_timer_4.png)

1. Dans l’onglet **[!UICONTROL Retardateur]**, définissez la **[!UICONTROL durée du retardateur]** en secondes ou l’**[!UICONTROL horodatage de fin du retardateur]** sur un horodatage d’époque spécifique.

1. Saisissez le texte et l’image qui s’afficheront une fois le retardateur expiré dans les champs **[!UICONTROL Autre titre]**, **[!UICONTROL Autre message]** et **[!UICONTROL Autre image]**.

   ![Onglet Options du minuteur avec les champs Titre alternatif, Durée du minuteur, Image alternative et Message alternatif](assets/rich_push_ios_timer_3.png)

Une fois que vous avez défini le contenu de votre message, vous pouvez utiliser des personnes abonnées de test pour prévisualiser et tester le message.

>[!ENDTABS]

## Paramètres avancés des notifications Push {#push-advanced}

### Options de son et pastille {#sound-badge}

| Paramètre | Description |
|---------|---------|
| **[!UICONTROL Nettoyer la pastille]** | Activez cette option pour actualiser la valeur de la pastille. |
| **[!UICONTROL Valeur]** | Définissez un nombre qui sera utilisé pour afficher directement sur l’icône de l’application le nombre de nouvelles informations non lues. |
| **[!UICONTROL Mode d’alerte critique]** | Activez cette option pour ajouter du son à votre notification, même si le téléphone de l’utilisateur est en mode thème ou si l’iPhone est en mode silencieux. |
| **[!UICONTROL Nom]** | Sélectionnez le son que doit émettre le terminal mobile à la réception de la notification. |
| **[!UICONTROL Volume]** | Définissez le volume de votre son de 0 à 100. Les sons doivent être inclus dans l’application et définis lors de la création du service. |

### Options avancées {#notification-options}

| Paramètre | Description |
|---------|---------|
| **[!UICONTROL Contenu modifiable]** | Activez cette option pour permettre à l’application mobile de télécharger le contenu multimédia. |
| **[!UICONTROL Thread-id]** | Définissez l’identifiant utilisé pour regrouper les notifications associées. |
| **[!UICONTROL Catégorie]** | Définissez le nom de votre identifiant de catégorie qui affichera les boutons d’action. Ces notifications permettent à l&#39;utilisateur d&#39;effectuer plus rapidement différentes tâches en réponse à celles-ci, sans ouvrir l&#39;application ou la parcourir. |
| **[!UICONTROL Identifiant du contenu Target]** | Définissez l’identifiant utilisé pour cibler la fenêtre d’application à afficher au premier plan à l’ouverture de la notification. |
| **[!UICONTROL Image de Launch]** | Définissez le nom du fichier image de lancement à afficher. Si l’utilisateur choisit de lancer votre application, l’image sélectionnée s’affichera au lieu de l’écran de lancement de votre application. |
| **[!UICONTROL Action de clic]** | Définissez l’action associée à un clic d’un utilisateur ou d’une utilisatrice sur votre notification. |
| **[!UICONTROL Niveau d’interruption]** | <ul><li>Actif : défini par défaut, le système présente immédiatement la notification, illumine l’écran et peut émettre un son. Les notifications ne passent pas en mode Thème.</li><li>Passif : le système ajoute la notification à la liste de notifications sans allumer l’écran ni émettre de son. Les notifications ne passent pas en mode Thème.</li><li> Sensible à l’heure : le système présente immédiatement la notification, allume l’écran, peut émettre un son et outrepasser le mode Concentration. Ce niveau ne nécessite pas d’autorisation spéciale de la part d’Apple.</li><li>Critique : le système présente immédiatement la notification, allume l’écran et contourne le bouton de désactivation du son ou le mode Concentration. Notez que ce niveau nécessite une autorisation spéciale de la part d’Apple.</li></ul> |
| **[!UICONTROL Score de pertinence]** | Définissez un score de pertinence compris entre 0 et 100. Le système l’utilise pour trier les notifications dans le résumé de la notification. |
