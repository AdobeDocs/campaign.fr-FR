---
product: campaign
title: Workflow de diffusion cross-canal
description: En savoir plus sur les workflows de diffusion cross-canal
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fb498233-4df8-4c9e-a082-3e657c6756c9
TQID: 'https://experienceleague.adobe.com/pZMIH1ybEjeTJjrkSWK9Rch79y9MDFqK0Tjzl3g7hnQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 72%
---
# Workflow de diffusion cross-canal{#cross-channel-delivery-workflow}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une audience, créer un e-mail avec une offre et segmenter les destinataires par comportement afin de pouvoir envoyer un e-mail à un groupe et un SMS à un autre groupe.

>[!ENDSHADEBOX]

Ce cas d’utilisation présente un exemple impliquant un workflow de diffusion cross-canal. Le concept général des diffusions cross-canal est présenté dans [cette section](cross-channel-deliveries.md).

L’objectif est de segmenter une audience des destinataires de votre base de données en différents groupes dans le but d’envoyer un e-mail à un groupe et un SMS à un autre.

Les principales étapes d&#39;implémentation pour ce cas pratique sont les suivantes :

1. Création d&#39;une activité **[!UICONTROL Requête]** pour cibler votre audience
1. Création d&#39;une **[!UICONTROL diffusion Email]** contenant un lien vers une offre
1. Utilisation d&#39;une activité **[!UICONTROL Partage]** pour :

   * envoyer un autre email aux destinataires n&#39;ayant pas ouvert le premier email ;
   * envoyer un SMS aux destinataires ayant ouvert l&#39;email, mais n&#39;ayant pas cliqué sur le lien vers l&#39;offre ;
   * ajouter à la base de données les destinataires ayant ouvert l&#39;email et cliqué sur le lien.

![Workflow à partir d&#39;une requête de membres Gold et d&#39;un e-mail, via l&#39;Attente et le Partage, vers un e-mail de rappel, un SMS et une mise à jour de liste](assets/wkf_cross-channel_7.png)

## Étape 1 : créer l’audience {#step-1--build-the-audience}

Pour définir votre cible, créez une requête afin d&#39;identifier les destinataires.

1. Créez une campagne. En savoir plus sur la section [Créer des campagnes marketing](../campaigns/marketing-campaign-create.md).
1. Dans l’onglet **[!UICONTROL Ciblage et workflows]** de la campagne, ajoutez une activité **Requête** à votre workflow. Pour plus d’informations sur cette activité, consultez [cette section](query.md).
1. Définissez les personnes destinataires qui recevront vos diffusions. Par exemple, sélectionnez les membres « Gold » comme dimension cible.
1. Ajoutez des conditions de filtrage à votre requête. Dans cet exemple, sélectionnez les personnes destinataires disposant d’une adresse e-mail et d’un numéro de téléphone portable.

   ![La fenêtre de filtrage pour les membres de la liste Gold avec des conditions E-mail n&#39;est pas vide et Mobile n&#39;est pas vide](assets/wkf_cross-channel_3.png)

1. Enregistrez vos modifications.

## Étape 2 : créer un e-mail comprenant une offre {#step-2--create-an-email-including-an-offer}

1. Créez une diffusion e-mail.
1. Concevez le message et insérez un lien comprenant une offre dans le contenu.

   ![Fenêtre de gestion des offres avec les options Sélection des offres, le champ Emplacement et Exclure les destinataires non éligibles](assets/wkf_cross-channel_1.png)

   Pour plus d&#39;informations sur l&#39;intégration d&#39;une offre dans le corps d&#39;un message, consultez la section [Envoyer des e-mails avec Adobe Campaign](../../v8/send/email.md).

1. Enregistrez vos modifications.
1. Cliquez avec le bouton droit sur l&#39;activité **[!UICONTROL Diffusion Email]** pour l&#39;ouvrir.
1. Sélectionnez l&#39;option **[!UICONTROL Générer une transition sortante]** pour récupérer la population et les logs de tracking.

   ![Activité Diffusion e-mail avec l’option Générer une transition sortante sélectionnée](assets/wkf_cross-channel_2.png)

   Vous pourrez ainsi utiliser ces informations pour envoyer une autre diffusion en fonction du comportement des destinataires lors de la réception du premier email.

1. Ajoutez une activité **[!UICONTROL Attente]** afin de laisser quelques jours aux destinataires pour ouvrir l&#39;email.

   ![Activité d’attente avec le champ Durée défini sur 3d](assets/wkf_cross-channel_4.png)

## Étape 3 : segmenter l’audience obtenue {#step-3--segment-the-resulting-audience}

Une fois votre cible identifiée et votre première diffusion créée, vous devez segmenter la cible en différentes populations à l&#39;aide de conditions de filtrage.

1. Ajoutez une activité **Partage** au workflow et ouvrez-la. Pour plus d’informations sur cette activité, consultez [cette section](split.md).
1. Créez trois segments à partir de la population calculée en amont dans la requête.

   ![Onglet Sous-ensembles d’activités fractionnés avec trois sous-ensembles : n’a pas ouvert l’e-mail, a ouvert mais n’a pas cliqué sur le lien, a cliqué](assets/wkf_cross-channel_6.png)

1. Pour le premier sous-ensemble, sélectionnez l&#39;option **[!UICONTROL Ajouter une condition de filtrage sur la population entrante]** et cliquez sur **[!UICONTROL Editer]**.

   ![Fractionner le sous-ensemble N’a pas ouvert l’e-mail avec l’option Ajouter une condition de filtrage sur la population entrante et le lien Modifier](assets/wkf_cross-channel_8.png)

1. Sélectionnez **[!UICONTROL Destinataires d&#39;une diffusion]** en tant que filtre de restriction et cliquez sur **[!UICONTROL Suivant]**.

   ![Fenêtre Dimension de ciblage et de filtrage avec les destinataires d&#39;une diffusion sélectionnés dans la liste des filtres de restriction](assets/wkf_cross-channel_9.png)

1. Dans les paramètres des filtres, sélectionnez **[!UICONTROL Les destinataires n&#39;ayant ni ouvert ni cliqué (email)]** dans la liste déroulante **[!UICONTROL Comportement]** et choisissez l&#39;email comprenant l&#39;offre à envoyer depuis la liste des destinataires. Cliquez sur **[!UICONTROL Terminer]**.

   ![Fenêtre de l’élément cible avec comportement défini sur Destinataires n’ayant ni ouvert ni cliqué (e-mail) et une diffusion sélectionnée](assets/wkf_cross-channel_10.png)

1. Procédez de la même manière pour le deuxième sous-ensemble et sélectionnez **[!UICONTROL Les destinataires n&#39;ayant pas cliqué (email)]** dans la liste déroulante **[!UICONTROL Comportement]**.

   ![Liste de comportements ouverte avec les destinataires n&#39;ayant pas cliqué (e-mail) sélectionnés](assets/wkf_cross-channel_11.png)

1. Pour le troisième sous-ensemble, après avoir sélectionné **[!UICONTROL Ajouter une condition de filtrage sur la population entrante]** et cliqué sur **[!UICONTROL Editer]**, sélectionnez l&#39;option **[!UICONTROL Utiliser une dimension de filtrage spécifique]**.
1. Sélectionnez **[!UICONTROL Log de tracking d&#39;un destinataire]** dans la liste déroulante **[!UICONTROL Dimension de filtrage]**, mettez en surbrillance **[!UICONTROL Critères de filtrage]** dans **[!UICONTROL Liste des filtres de restrictions]**, puis cliquez sur **[!UICONTROL Suivant]**.

   ![Utilisez une dimension de filtrage spécifique sélectionnée avec la dimension de filtrage définie sur Log de suivi du destinataire](assets/wkf_cross-channel_12.png)

1. Sélectionnez les conditions de filtres suivants :

   ![Conditions de filtrage : Type égal à Clic email, Libellé de diffusion égal à E-mail avec offre hiver et offre hiver](assets/wkf_cross-channel_13.png)

1. Cliquez sur **[!UICONTROL Terminer]** pour enregistrer vos modifications.

## Étape 4 : finaliser le workflow {#step-4--finalize-the-workflow}

1. Ajoutez les activités adéquates à votre workflow après les trois sous-ensembles issus de l&#39;activité **[!UICONTROL Partage]** :

   * Ajoutez une activité **[!UICONTROL Diffusion Email]** pour envoyer un email de rappel au premier sous-ensemble.
   * Ajoutez une activité **[!UICONTROL Diffusion mobile]** pour envoyer un SMS au deuxième sous-ensemble.
   * Ajoutez une activité **[!UICONTROL Mise à jour des listes]** pour ajouter les destinataires correspondants à la base de données.

1. Double-cliquez sur les activités de la diffusion dans votre workflow pour les éditer.
1. Double-cliquez sur l’activité **[!UICONTROL Mise à jour des listes]** et sélectionnez l’option **[!UICONTROL Générer une transition sortante]**.
1. Cliquez sur le bouton **Démarrer** de la barre d&#39;actions pour exécuter le workflow.

La population ciblée par l&#39;activité **Requête** sera segmentée pour recevoir une diffusion email ou SMS selon le comportement des destinataires. La population restante sera ajoutée à la base de données à l&#39;aide de l&#39;activité **[!UICONTROL Mise à jour des listes]**.
