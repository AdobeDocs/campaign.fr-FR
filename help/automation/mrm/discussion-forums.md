---
product: campaign
title: Forums de discussion
description: Découvrez comment utiliser les forums de discussion de Campaign
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: c2336507-beea-4ddb-aa8c-1ec591eb5683
TQID: 'https://experienceleague.adobe.com/I855vY4L1Lz8qBtecg-bvTf-Rh2ci6Wd8MCsKJ7UqVo'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
subfeature_v2:
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 88%
---
# Forums de discussion{#discussion-forums}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment accéder à un forum et le publier, vous y abonner afin de pouvoir recevoir un e-mail de notification chaque fois qu’un message est publié et résoudre les problèmes liés à la diffusion des notifications.

>[!ENDSHADEBOX]

Les opérateurs d’Adobe Campaign peuvent utiliser les forums de discussion pour partager des informations. Les éléments suivants disposent de leur propre forum : plans, programmes, campagnes, ressources marketing, simulations, stocks. Chaque opérateur/opératrice possède également un forum personnel. Toutes les discussions sont publiques, même sur des forums personnels.

Les opérateurs/opératrices peuvent s’abonner à des forums afin de recevoir un e-mail de notification à chaque message posté dans ceux-ci.

## Accéder à un forum {#accessing-a-forum}

Pour consulter un forum, accédez à un tableau de bord et cliquez sur le lien **[!UICONTROL Forum]**, dans le coin supérieur droit.

![Tableau de bord de la campagne avec une flèche pointant vers le lien Forum et la liste des discussions.](assets/mrm-forum-icon.png)

Les messages et leurs réponses sont classés du plus récent au plus ancien.

Pour démarrer un nouveau thread, cliquez sur le bouton **[!UICONTROL Ajouter une discussion]** dans le coin supérieur droit. La boîte de dialogue **[!UICONTROL Forum de discussion]** s’affiche alors (cf. image ci-dessous).

![Boîte de dialogue de forum de discussion avec l&#39;objet, le message, l&#39;opérateur à avertir, joindre un document et créer le message.](assets/mrm-forum-new-thread.png)


Saisissez votre texte dans la zone **[!UICONTROL Message]** et, le cas échéant, un titre pour la discussion dans le champ **[!UICONTROL Objet]**.

Les opérateurs/opératrices ayant déjà publié un message dans ce forum reçoivent une notification par défaut. Vous pouvez sélectionner un opérateur/opératrice supplémentaire à avertir. Pour avertir plusieurs opérateurs/opératrices, sélectionnez un groupe d’opérateurs/opératrices.

Vous pouvez ajouter une pièce jointe au message à l’aide du bouton **[!UICONTROL Parcourir...]** La pièce jointe sera également incluse dans l’e-mail de notification. Une seule pièce jointe peut être ajoutée par message : pour envoyer plusieurs fichiers, vous devez les compresser dans un fichier .zip.

>[!CAUTION]
>
>Une fois un message publié dans le forum, il ne peut plus être modifié ni supprimé.

## Poster un message dans le forum personnel d&#39;un opérateur {#posting-to-the-personal-forum-of-an-operator}

Vous pouvez publier un message dans le forum d’un opérateur ou d’une opératrice. Les forums personnels sont publics et votre message est visible par tous les opérateurs/opératrices. L’opérateur/opératrice reçoit une notification par e-mail chaque fois qu’une personne publie sur son forum personnel.

Pour accéder au forum d’un opérateur/une opératrice, procédez comme suit :

* Accédez au dossier **[!UICONTROL Administration > Gestion des accès > Opérateurs]** de l’explorateur Campaign, sélectionnez l’opérateur/opératrice afin d’ouvrir son tableau de bord, puis cliquez sur le lien **[!UICONTROL Forum]** dans le coin supérieur droit.
* Recherchez le nom de l’opérateur/opératrice dans l’interface utilisateur d’Adobe Campaign (via un message publié dans le forum par cet opérateur/cette opératrice ou une tâche qui lui est affectée) et cliquez dessus pour accéder à son tableau de bord.

## S&#39;abonner à un forum {#subscribing-to-a-forum}

Vous pouvez vous abonner à un forum pour suivre toutes les discussions. Une fois abonné(e), vous recevez une notification par e-mail chaque fois qu’un message est publié sur le forum.

Pour répondre à un message, cliquez dans le corps de l’e-mail, puis connectez-vous à l’interface web d’Adobe Campaign.

* Pour vous abonner à un forum, cliquez sur le bouton **[!UICONTROL Suivre les discussions]** dans le bandeau au-dessus de la liste des messages, à droite.

  Le bandeau devient bleu et indique que vous êtes abonné au forum.

* Pour vous désabonner d&#39;un forum, cliquez sur le bouton **[!UICONTROL Se désabonner]** dans le bandeau.

* Dans votre tableau de bord personnel, vous pouvez voir la liste des forums auxquels vous êtes abonné afin de pouvoir accéder à ceux-ci plus rapidement. Cliquez sur le lien **[!UICONTROL Abonnements aux forums de discussion]** pour afficher la liste, puis cliquez sur le nom de l’élément désiré pour accéder à son forum.

  ![Tableau de bord de l&#39;opérateur avec la liste Abonnements aux forums de discussion mise en surbrillance.](assets/forum-subscribed.png)


## Résoudre les problèmes de diffusion des notifications {#checking-notification-delivery}

Si des opérateurs/opératrices abonné(e)s à un forum ne reçoivent pas les notifications attendues, procédez comme suit :

* Vérifiez que les opérateurs ont bien une adresse email renseignée dans leur profil.
* Accédez au dossier **[!UICONTROL Administration > Exploitation > Workflows techniques > Processus de Campaign]** de l’explorateur Campaign et vérifiez que le workflow **[!UICONTROL Traitements dans les forums de discussion]** a démarré sans erreur.
* Vérifiez les logs de diffusion :

  * Depuis la page d’accueil d’Adobe Campaign, accédez à **[!UICONTROL Campagnes > Navigation > Diffusions]**, puis ouvrez la diffusion **[!UICONTROL Notification des forums de discussion]**.
  * Dans l’explorateur Campaign, accédez à **[!UICONTROL Administration > Exploitation > Objets créés automatiquement > Diffusions techniques > Notifications de workflow]**, puis cliquez sur **[!UICONTROL Notification des forums de discussion]**.

  Dans la boîte **[!UICONTROL Notification des forums de discussion]**, les logs de diffusion se trouvent dans l’onglet **[!UICONTROL Édition > Diffusion]**. Consultez également les onglets **[!UICONTROL Tracking > Log]** et **[!UICONTROL Causes d&#39;exclusion]**.
