---
title: SMS dans une infrastructure de midsourcing
description: Découvrir comment configurer une diffusion SMS sur une infrastructure de midsourcing
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: b5eb9eaa-0ca8-478c-9ed5-e5006e9b5609
TQID: 'https://experienceleague.adobe.com/JMj3tFG6i-bWXlEGyvFzlNpAj4fZoqZC4mdej5N3Qcw'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 68%
---
# SMS dans une infrastructure de midsourcing {#sms-mid}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer l&#39;opérateur SMS, le compte externe SMS et le compte externe SMPP, puis configurez un modèle de diffusion qui référence le compte externe pour rationaliser le processus d&#39;envoi dans une infrastructure de mid-sourcing.

>[!ENDSHADEBOX]

L’envoi de diffusions SMS avec une infrastructure de midsourcing requiert les éléments suivants :

1. Opérateur SMS sur le serveur de midsourcing. [Découvrir ici comment le créer](#sms-operator-mid)
1. Compte externe SMS sur le serveur Marketing qui utilisera l’opérateur créé précédemment. [Découvrir ici comment le créer](#sms-external-account)
1. Compte externe sur le serveur de midsourcing, spécifiant le canal et le mode de diffusion midsourcing. [Découvrir ici comment le créer](#smpp-external-account-mid)
1. Modèle de diffusion qui référence le compte externe pour rationaliser le processus d’envoi. [Découvrir ici comment le créer](#sms-delivery-template)

## Créer l’opérateur SMS sur le serveur de midsourcing {#sms-operator-mid}

Tout d’abord, vous devez créer un opérateur SMS sur le serveur de midsourcing, qui sera utilisé par le compte externe SMS sur le serveur Marketing.

Pour créer votre opérateur/opératrice SMS, procédez comme suit :

1. Dans **[!UICONTROL Administration]** > **[!UICONTROL Gestion des accès]** > **[!UICONTROL Opérateurs]**, cliquez sur **[!UICONTROL Nouveau]** et remplissez le formulaire dans la nouvelle fenêtre ouverte.

   * Les champs **[!UICONTROL Nom (login)]** et **[!UICONTROL Libellé]** sont obligatoires.
   * Le mot de passe n’est pas obligatoire, mais il est vivement recommandé pour des raisons de sécurité.

   Notez que le champ Nom (login) sera utilisé ultérieurement pour nommer votre compte externe SMPP dans le serveur de midsourcing.

   ![Nouveau formulaire de l&#39;opérateur SMS sur le mid-server avec Nom (login), Mot de passe et Libellé, et le bouton Ajouter pour les droits](assets/smsoperator_mid.png){zoomable="yes"}

1. Dans la partie **[!UICONTROL Groupes et droits nommés]**, cliquez sur le bouton **[!UICONTROL Ajouter]**.
Dans la nouvelle fenêtre ouverte, sélectionnez **[!UICONTROL Droits nommés]** dans la liste **[!UICONTROL Dossier]** et sélectionnez **[!UICONTROL ADMINISTRATION]** dans la liste de droite.

1. Cliquez sur le bouton **[!UICONTROL OK]**.

   ![Boîte de dialogue Ajouter des groupes ou des droits nommés avec le droit nommé ADMINISTRATION sélectionné](assets/smsoperator_rights.png){zoomable="yes"}

1. Cliquez sur le bouton **[!UICONTROL Enregistrer]** pour finaliser la création de votre opérateur SMS.

   ![Formulaire de l&#39;opérateur SMS avec le droit ADMINISTRATION ajouté et le bouton Enregistrer mis en surbrillance](assets/smsoperator_save.png){zoomable="yes"}

Vous pouvez maintenant le voir dans la liste des opérateurs.

![Liste des opérateurs affichant le nouvel opérateur Sms Mid (smsOperator)](assets/smsoperator_list.png){zoomable="yes"}

## Créer un compte SMS externe sur le serveur Marketing {#sms-external-account}

Dans une infrastructure intermédiaire, vous devez créer un compte externe SMS sur le serveur marketing, comme indiqué ci-dessous

>[!IMPORTANT]
>
>L’utilisation du même compte et du même mot de passe pour plusieurs comptes SMS externes peut entraîner des conflits et des chevauchements entre les comptes. En savoir plus sur la [page de dépannage des SMS](smpp-connection.md#sms-troubleshooting).

1. Dans **[!UICONTROL Administration]** > **[!UICONTROL Plateforme]** > **[!UICONTROL Comptes externes]**, cliquez sur l’icône **[!UICONTROL Nouveau]**

   ![Liste des comptes externes dans Administration > Plateforme avec l&#39;icône Nouveau en surbrillance](assets/sms_extaccount.png){zoomable="yes"}

1. Définissez le **[!UICONTROL Libellé]** et le **[!UICONTROL Nom interne]** du compte externe. Définissez le type de compte sur **[!UICONTROL Routage]**, cochez la case **[!UICONTROL Activé]**, sélectionnez **[!UICONTROL Mobile (SMS)]** pour le canal et **[!UICONTROL Midsourcing]** pour le mode de diffusion.

   ![Onglet Général du compte externe : Type de routage, Activé, Canal mobile (SMS) et Mode de diffusion en midsourcing](assets/mid_smsextaccount.png){zoomable="yes"}

1. Dans l’onglet **[!UICONTROL Midsourcing]**, renseignez le formulaire avec l’URL du serveur de midsourcing et l’opérateur SMS créé précédemment sur le serveur de midsourcing.

   Confirmez la connexion en cliquant sur le bouton **[!UICONTROL Tester la connexion]**.

   ![Onglet Mid-sourcing avec URL de serveur, compte d&#39;opérateur SMS, mot de passe et bouton Tester la connexion](assets/midtab_smsextaccount.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Enregistrer]**.

## Créer un compte externe SMPP sur le serveur mid {#smpp-external-account-mid}

>[!IMPORTANT]
>
>L’utilisation du même compte et du même mot de passe pour plusieurs comptes SMS externes peut entraîner des conflits et des chevauchements entre les comptes. Reportez-vous à la [page de résolution des problèmes de SMS](smpp-connection.md#sms-troubleshooting).

L’objectif est maintenant d’établir votre compte externe SMPP sur le serveur de midsourcing.

Pour ce faire, procédez comme suit :

1. Dans la section **[!UICONTROL Administration]** > **[!UICONTROL Plateforme]** > **[!UICONTROL Comptes externes]** du serveur de midsourcing, cliquez sur l’icône **[!UICONTROL Nouveau]**.

1. Définissez le **[!UICONTROL Libellé]** et le **[!UICONTROL Nom interne]** du compte externe.

   >[!WARNING]
   >
   >Lors de l’attribution d’un nom interne, veillez à respecter la convention de nommage spécifiée : `SMS Operator Name_Internal Name of the Marketing SMS external account`.
   >

   Définissez le type de compte sur **[!UICONTROL Routage]**, cochez la case **[!UICONTROL Activé]**, sélectionnez **[!UICONTROL Mobile (SMS)]** pour le canal et **[!UICONTROL Envoi en masse]** pour le mode de diffusion.
   ![Onglet Général du compte externe de serveur intermédiaire : Type de routage, Activé, Canal mobile (SMS) et Mode de diffusion en masse](assets/mid_extaccount.png){zoomable="yes"}

1. Dans l’onglet **[!UICONTROL Mobile]**, sélectionnez **[!UICONTROL SMPP générique étendu]** dans la liste déroulante **[!UICONTROL Connecteur]**.

   La case **[!UICONTROL Envoyer les messages par le biais d’un processus dédié]** est cochée par défaut.

   ![Onglet Mobile avec le connecteur SMPP générique étendu et Envoyer des messages via un processus dédié vérifié](assets/sms_extaccount_connector.png){zoomable="yes"}

   Pour configurer la connexion, vous devez remplir les onglets de ce formulaire. Pour plus d’informations, consultez la rubrique [en savoir plus sur le compte externe SMPP](smpp-external-account.md#smpp-connection-settings).

## Configurer le modèle de diffusion {#sms-delivery-template}

Pour faciliter la création de votre diffusion SMS, créez un modèle de diffusion SMS où tous vos paramètres sont référencés.

Dans **[!UICONTROL Ressources]** > **[!UICONTROL Modèles]** > **[!UICONTROL Modèles de diffusion]** sur le serveur Marketing, cliquez avec le bouton droit de la souris sur le modèle de diffusion Mobile existant, puis sélectionnez **[!UICONTROL Dupliquer]**.

![Liste des modèles de diffusion avec l&#39;option Dupliquer sélectionnée dans le menu contextuel pour le modèle Mobile (SMS)](assets/sms_template_duplicate.png){zoomable="yes"}

Modifiez le **[!UICONTROL libellé]** et le **[!UICONTROL nom interne]** de votre modèle pour le reconnaître facilement, puis cliquez sur le bouton **[!UICONTROL Propriétés]**.

![Modèle de diffusion dupliqué avec les champs Libellé et Nom interne et le bouton Propriétés mis en surbrillance](assets/sms_template_name.png){zoomable="yes"}

Dans l’onglet **[!UICONTROL Général]**, dans **[!UICONTROL Routage]**, sélectionnez votre compte externe SMPP.

![Onglet Général des propriétés de la diffusion avec le champ Routage défini sur le compte externe SMPP](assets/mid_template.png){zoomable="yes"}

Dans l’onglet **[!UICONTROL SMS]**, vous pouvez ajouter des paramètres facultatifs à votre modèle.

![Onglet SMS des propriétés de diffusion avec des paramètres généraux et des paramètres SMPP facultatifs (TLV)](assets/sms_template_properties.png){zoomable="yes"}

[En savoir plus sur cette configuration de l’onglet SMS](sms-delivery-settings.md).
