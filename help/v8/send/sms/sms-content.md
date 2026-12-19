---
title: Définir et personnaliser le contenu des SMS
description: Découvrez comment définir et personnaliser le contenu d’une diffusion SMS.
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 71d9376c-86e8-41ec-92dc-863455d40c7a
TQID: 'https://experienceleague.adobe.com/N4C8Rkg-Kl-82FCZAvJ12KofuRObW170ySJaCHgW5wM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 58%
---
# Définition du contenu du SMS {#sms-content}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment saisir du texte SMS, insérer des champs de personnalisation et prévisualiser le message en sélectionnant un destinataire afin de pouvoir vérifier vos paramètres de personnalisation.

>[!ENDSHADEBOX]

Pour configurer le contenu de votre diffusion SMS :

1. Saisissez le contenu du message dans l’onglet **[!UICONTROL Contenu texte]**.

   ![Onglet Contenu textuel de la diffusion SMS avec le texte du message saisi](assets/sms_content.png){zoomable="yes"}

1. Vous pouvez personnaliser votre message en insérant des champs de personnalisation (par exemple, en ajoutant le prénom) ou des blocs de personnalisation prédéfinis (par exemple, en ajoutant des salutations). Cliquez sur le bouton de personnalisation pour ajouter ces éléments :

   ![Menu Personalization ouvert dans le contenu texte du SMS avec sous-menu Destinataire affichant le prénom et d&#39;autres champs](assets/sms_perso.png){zoomable="yes"}

   Par exemple, après avoir cliqué sur **[!UICONTROL Destinataire]** > **[!UICONTROL Prénom]**, le contenu du SMS est mis à jour avec le champ de personnalisation, comme ci-dessous :

   ![Contenu textuel du SMS avec le champ de personnalisation Prénom inséré dans le message](assets/sms_perso_recipient.png){zoomable="yes"}

   En savoir plus sur la personnalisation dans Adobe Campaign dans [Prise en main de la personnalisation](../personalize.md).

1. Vous pouvez prévisualiser le contenu de votre diffusion à partir de l’onglet **[!UICONTROL Aperçu]**. Pour vérifier vos paramètres de personnalisation, cliquez sur la liste déroulante **[!UICONTROL Tester la personnalisation]** et sélectionnez une personne destinataire.

   ![Onglet Aperçu du SMS avec le menu déroulant Tester la personnalisation ouvert pour sélectionner un destinataire](assets/sms_preview.png){zoomable="yes"}

   Vous pouvez vérifier la prévisualisation de votre SMS avec la personnalisation :

   ![Aperçu SMS avec le prénom remplacé par la valeur du destinataire, affiché sous forme de texte et sur une maquette téléphonique](assets/sms_preview_phone.png){zoomable="yes"}

>[!NOTE]
>
>* Les SMS sont limités à une longueur de 160 caractères si la page de code Latin-1 (ISO-8859-1) est utilisée. Si le message est écrit en Unicode, il ne doit pas dépasser 70 caractères. Certains caractères spéciaux peuvent affecter la longueur du message. Pour plus d’informations sur la longueur des messages, voir la section [Translittération des caractères SMS](smpp-external-account.md#smpp-channel-settings).
>
>* Lors de la présence de champs de personnalisation ou champs de contenu conditionnel, la taille du message varie d’une personne destinataire à l’autre. La longueur du message doit être évaluée une fois la personnalisation effectuée.
>
>*Lorsque vous lancez l’analyse, la longueur des messages est contrôlée et un message d’avertissement est affiché en cas de dépassement.

Après avoir créé le contenu de votre diffusion, vous pouvez [sélectionner votre audience](sms-audience.md).
