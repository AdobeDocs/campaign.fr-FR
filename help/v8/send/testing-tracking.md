---
title: Test du tracking des messages
description: Découvrez comment tester le tracking des messages avant d'envoyer vos diffusions
feature: Monitoring
role: User
level: Beginner
exl-id: 16ad36b7-c13e-4b77-86ca-41c9ef174172
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/sCrSBuIMzs-KanEWOMDXuWTHjSnwNtkJe-PxOcumIBE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '765'
ht-degree: 6%
---
# Test du tracking des messages {#testing-tracking}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer et envoyer une diffusion test, vérifier le workflow de tracking et les logs, et vérifier l’onglet Tracking des destinataires afin d’identifier et de résoudre les problèmes de tracking avant la mise en ligne de votre campagne.

>[!ENDSHADEBOX]

Avant d’envoyer votre diffusion à l’ensemble de votre audience, il est essentiel de tester la fonctionnalité de tracking pour vous assurer que tous les liens fonctionnent correctement et que les données de tracking sont capturées correctement. Ce processus de vérification vous permet d’identifier et de résoudre les problèmes de tracking avant la mise en ligne de votre campagne, en évitant les problèmes potentiels liés aux redirections de liens, au chargement des pixels de tracking ou à la collecte de données.

Le test du tracking vous permet d’effectuer les opérations suivantes :

* Vérifiez que tous les liens de votre message sont correctement suivis et redirigés
* Vérifiez que le lien de la page miroir fonctionne et est suivi.
* Vérifiez que les pixels de tracking se chargent correctement pour le tracking des ouvertures
* Vérifiez que les paramètres personnalisés dans les URL sont capturés avec précision
* Vérifier que le workflow technique de tracking traite correctement les données

Vous pouvez tester le suivi sur les pages miroir, les journaux d’e-mail et les liens en suivant les étapes ci-dessous :

## Étape 1 : créer une diffusion test {#create-test-delivery}

1. Créez une diffusion e-mail qui sera utilisée à des fins de test. [Apprendre à créer une diffusion](../start/create-message.md)
1. Concevez le contenu de votre e-mail avec les liens que vous souhaitez suivre. [En savoir plus sur la conception du contenu des e-mails](defining-the-email-content.md)
1. Ajoutez un bloc de personnalisation de page miroir dans le contenu de l’e-mail. [En savoir plus sur les blocs de personnalisation](personalization-blocks.md)

   ![Menu Personalization avec Inclure et Lier à la page miroir sélectionné dans l’éditeur de contenu d’e-mail](assets/mirror-page-insert.png)

1. Spécifiez l&#39;utilisateur qui recevra l&#39;email. Comme cet utilisateur devra ouvrir l’e-mail et cliquer sur les liens qu’il contient, veillez à sélectionner une adresse de destinataire de test que vous contrôlez. [En savoir plus sur les profils de test](../audiences/test-profiles.md)

## Étape 2 : envoyer la diffusion test {#send-test}

1. Vérifiez que le tracking est activé dans les paramètres de la diffusion :
   * Ouvrez les **[!UICONTROL Propriétés]** de votre diffusion
   * Accédez à la section **[!UICONTROL Tracking et images]**
   * Assurez-vous que l’option **[!UICONTROL Activer le suivi]** est cochée
   * Assurez-vous que le suivi des **[!UICONTROL ouvertures]** est coché si vous souhaitez suivre les ouvertures

   ![Boîte de dialogue Tracking et Images avec Activer le tracking et Suivi des ouvertures vérifié et liste des URL suivies](assets/s_ncs_user_email_del_tracking_param.png)

   [En savoir plus sur les options de tracking des URL](url-tracking.md)

1. Envoyez la diffusion à votre destinataire test. [En savoir plus sur l&#39;envoi de diffusions](configure-and-send.md)

## Étape 3 : vérification de la fonctionnalité de suivi {#verify-tracking}

1. Une fois que vous avez reçu l’e-mail, ouvrez-le et cliquez sur le lien de la page miroir. [En savoir plus sur les pages miroir](mirror-page.md)
1. Cliquez sur différents liens de l’e-mail pour générer des données de tracking.
1. Après avoir été correctement redirigé vers la page miroir, accédez au dossier **[!UICONTROL Administration > Exploitation > Workflows techniques]**. [En savoir plus sur les workflows](../config/workflows.md)
1. Ouvrez le workflow **[!UICONTROL Tracking]**.
1. Démarrez le workflow ou cliquez avec le bouton droit sur l&#39;activité **[!UICONTROL Planificateur]** et sélectionnez **[!UICONTROL Exécuter la tâche en attente maintenant]**.
1. Patientez environ 30 secondes pour que le workflow traite les logs de tracking.
1. Select de l’onglet **[!UICONTROL Audit]** du workflow. Assurez-vous qu’au moins un enregistrement de log de tracking est trouvé. Cliquez sur **[!UICONTROL Rafraîchir]** si vous ne voyez aucun nouveau log.

1. Vérifiez les logs de tracking dans la diffusion :
   * Retourner à votre diffusion
   * Select de l’onglet **[!UICONTROL Tracking]**
   * Vérifiez que la liste des logs de tracking s’affiche avec les URL sur lesquelles l’utilisateur a cliqué et les autres événements de tracking

   ![Onglet Tracking des diffusions avec une liste des logs de tracking indiquant les libellés, les types de clics et d’ouvertures, et les destinataires](assets/s_ncs_user_delivery_tracking_tab.png)

## Etape 4 : vérification de l&#39;onglet tracking des destinataires {#check-recipient-tracking}

1. Accédez à la page du profil du destinataire que vous avez utilisé pour le test. [En savoir plus sur l&#39;affichage des profils](../audiences/view-profiles.md)
   * La page du profil du destinataire figure par défaut dans le dossier **[!UICONTROL Profils et Cibles > Destinataires]**.

1. Select de l’onglet **[!UICONTROL Tracking]**. [En savoir plus sur les logs de tracking](tracking-logs.md)

   ![Onglet Tracking du profil du destinataire répertoriant les logs de tracking avec la date, le libellé, le type et la diffusion](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

1. Vérifiez que les enregistrements de tracking s&#39;affichent avec :
   * La valeur **[!UICONTROL Page miroir]** dans la colonne **[!UICONTROL Type]**
   * **[!UICONTROL Ouvrir]** les valeurs dans la colonne **[!UICONTROL Type]** pour les ouvertures d’e-mail
   * **[!UICONTROL Valeurs de]** clic par e-mail dans la colonne **[!UICONTROL Type]** pour les clics sur les liens

## Dépannage du test de tracking {#troubleshooting-tracking-test}

Si les logs de tracking n’apparaissent pas :

1. **Vérifiez les paramètres de diffusion** : accédez à la diffusion et accédez à ses **[!UICONTROL Propriétés]** pour vous assurer que les options **[!UICONTROL Activer le suivi]** et **[!UICONTROL Suivi des ouvertures]** sont cochées. [En savoir plus sur les options de tracking des URL](url-tracking.md)

1. **Vérifier le workflow de tracking** : assurez-vous que le workflow technique de **[!UICONTROL tracking]** s’exécute sans erreur. [En savoir plus sur le dépannage des workflows de tracking](tracking-logs.md#check-tracking-workflow)

1. **Vérifier le format de l’URL** : vérifiez que vos URL sont correctement formatées et entourées de délimiteurs. [En savoir plus sur la configuration des liens suivis](tracked-links.md)

1. **Vérifier le comportement des clients de messagerie** : certains clients de messagerie peuvent bloquer les pixels de tracking ou modifier les liens. Essayez de tester avec différents clients de messagerie. [En savoir plus sur les bonnes pratiques de diffusion](../start/delivery-best-practices.md)

1. **Attente de traitement** : le workflow Tracking s&#39;exécute toutes les heures par défaut. Si vous le déclenchez manuellement, prévoyez suffisamment de temps pour le traitement avant de vérifier les résultats. [En savoir plus sur les logs de tracking](tracking-logs.md)

## Rubriques connexes {#related-topics}

* [Découvrez comment configurer des liens suivis](tracked-links.md)
* [Découvrez comment accéder aux logs de tracking](tracking-logs.md)
* [Présentation des rapports de suivi](../reporting/delivery-reports.md#tracking-indicators)

