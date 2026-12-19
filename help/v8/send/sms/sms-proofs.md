---
title: Envoyer des BAT SMS
description: Découvrir comment envoyer des BAT d’une diffusion SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: d2ec4d92-7f00-47c8-98e6-0613d6387de0
TQID: 'https://experienceleague.adobe.com/mAVky406-MXlkv76bqxfmolzhemVCUYKhQF1ESceRdE'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '377'
ht-degree: 69%
---
# Envoyer un BAT pour une diffusion SMS {#sms-proof}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment envoyer un BAT d&#39;une diffusion SMS avec une cible de BAT spécifique, une substitution d&#39;adresse ou des adresses de contrôle, et exécutez l&#39;analyse pour vous assurer que votre contenu est approuvé avant de l&#39;envoyer à votre audience.

>[!ENDSHADEBOX]

Adobe recommande vivement de configurer un cycle de validation de diffusion. Assurez-vous que votre contenu est approuvé avant de l’envoyer à votre audience.

Vous pouvez envoyer un BAT pour votre diffusion SMS afin de la valider :

1. Cliquez sur le bouton **[!UICONTROL Envoyer un BAT]**, une fenêtre s’ouvre.

   ![Envoyez une boîte de dialogue de BAT avec la liste Mode de ciblage : cible du BAT spécifique, substitution d&#39;adresse, adresses de contrôle ou les deux](assets/proof_targeting.png){zoomable="yes"}

   Vous avez plusieurs modes pour envoyer un BAT :

   * **[!UICONTROL Définition d’une cible spécifique au BAT]** : permet d’interroger avec des filtres les adresses de la base de données en tant que cible du BAT.
   * **[!UICONTROL Substitution de l’adresse]** : vous permet de saisir les adresses e-mail et d’utiliser les données des personnes destinataires cibles pour valider le contenu. Les adresses de substitution peuvent être saisies manuellement ou sélectionnées dans la liste déroulante. L’[énumération](../../config/enumerations.md) associée est **[!UICONTROL Adresse de substitution (rcpAddress)]**.
     Par défaut, la substitution est effectuée de manière aléatoire, mais vous pouvez sélectionner une personne destinataire spécifique dans la cible principale à l’aide de l’icône **[!UICONTROL Détail]**.
   * **[!UICONTROL Adresses de contrôle]** : permet d’accéder aux adresses de contrôle pour en faire la cible du BAT. Ces adresses peuvent être importées à partir d’un fichier ou saisies manuellement.
   * **[!UICONTROL Cible spécifique et adresses de contrôle]** : permet de combiner des adresses de contrôle et des adresses de personnes destinataires.

1. Après avoir choisi le **[!UICONTROL mode de ciblage]**, ajoutez vos adresses de BAT en fonction de celui-ci.

   Dans l’exemple ci-dessous, nous choisissons **[!UICONTROL Définition d’une cible spécifique au BAT]** et ajoutons une personne destinataire :

   ![Envoyez une boîte de dialogue sur le BAT dans la Définition d’un mode cible de BAT spécifique avec un destinataire ajouté et le bouton Analyser](assets/proof_recipient.png){zoomable="yes"}

1. Cliquez sur le bouton **[!UICONTROL Analyser]**.
Adobe Campaign effectuera tout le contrôle avant de valider l’envoi du BAT. À la fin de l’analyse, le bouton **[!UICONTROL Confirmer la diffusion]** ne sera pas cliquable.

   ![Envoyer une boîte de dialogue de BAT après l&#39;analyse : préparation terminée, 1 message à envoyer, journal d&#39;analyse et bouton Confirmer la diffusion](assets/proof_analyze.png){zoomable="yes"}

1. Pour envoyer le BAT de votre diffusion SMS, cliquez sur le bouton **[!UICONTROL Confirmer la diffusion]**.

Si tout va bien à ce stade, vous pouvez avancer et [envoyer votre diffusion SMS à l’audience](sms-audience.md).
