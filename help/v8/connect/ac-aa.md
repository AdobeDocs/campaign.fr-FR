---
title: Utilisation de Campaign et Adobe Analytics
description: Découvrez comment intégrer Campaign et Analytics
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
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
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2114'
ht-degree: 66%
---
# Utilisation de Campaign et Adobe Analytics {#ac-aa}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une suite de rapports, des variables de conversion, des événements de succès et un ensemble de classifications dans Adobe Analytics, puis configurer votre compte externe Campaign afin de pouvoir envoyer des indicateurs et des attributs de campagne par e-mail à Adobe Analytics.

>[!ENDSHADEBOX]

Vous pouvez également configurer Adobe Analytics pour intégrer Campaign et Analytics.

Cette intégration permet à Adobe Campaign et Adobe Analytics d&#39;interagir par le biais du module complémentaire des **connecteurs Web Analytics**. Cette intégration envoie des indicateurs et des attributs de campagnes par e-mail diffusées par Adobe Campaign à Adobe Analytics.

>[!NOTE]
>
>En tant qu&#39;utilisateur Managed Cloud Services, [contactez Adobe](../start/campaign-faq-comprehensive.md#support) pour connecter Campaign aux services et solutions [!DNL Adobe CX Enterprise]. Le module complémentaire de connecteur Web Analytics doit être installé sur votre environnement, via le package dédié.

Avec le connecteur Adobe Analytics, Adobe Campaign permet de mesurer l&#39;audience Internet (Web Analytics). Les outils Web Analytics permettent à Adobe Campaign de transférer des indicateurs et des attributs de campagne vers Analytics.

Le périmètre d&#39;action de chaque outil est le suivant :

* **Adobe Analytics** marque les campagnes e-mail lancées avec Adobe Campaign

* **Adobe Campaign** envoie les indicateurs et les attributs de la campagne vers le connecteur qui les transfère vers l&#39;outil Web Analytics


>[!CAUTION]
>
>Le connecteur Adobe Analytics n’est pas compatible avec les messages transactionnels (Message Center).

Pour configurer la connexion Campaign-Analytics, vous devez effectuer les opérations suivantes :

1. [Création de votre suite de rapports dans Adobe Analytics](#report-suite-analytics)
1. [Configuration des variables de conversion et des événements de succès](#configure-conversion-success)
1. [Créer un ensemble de classifications](#create-classification-set)
1. [Configuration de votre compte externe dans Adobe Campaign](#external-account-ac)

## Création de votre suite de rapports Analytics {#report-suite-analytics}

Pour créer votre **[!UICONTROL suite de rapports]** dans [!DNL Adobe Analytics], procédez comme suit :

1. Dans [!DNL Adobe Analytics], sélectionnez l&#39;**[!UICONTROL onglet Admin]** puis cliquez sur **[!UICONTROL Tous les administrateurs]**.

   ![Menu Administration d’Adobe Analytics avec Tous les administrateurs mis en surbrillance](assets/analytics_connnector_1.png)

1. Cliquez sur **[!UICONTROL Suites de rapports]**.

   ![Page d’administration dans Adobe Analytics avec le lien Suites de rapports en surbrillance](assets/analytics_connnector_2.png)

1. Sur la page **[!UICONTROL Responsable des suites de rapports]**, cliquez sur **[!UICONTROL Créer]**, puis sur **[!UICONTROL Suite de rapports]**.

   Pour la procédure détaillée de création de **[!UICONTROL suites de rapports]**, consultez la [documentation d’Adobe Analytics](https://experienceleague.adobe.com/fr/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}.

   ![Gestionnaire de suites de rapports avec le menu Créer ouvert et l’option Suite de rapports](assets/analytics_connnector_3.png)

1. Choisissez un modèle.

1. Configurez votre nouvelle suite de rapports avec les informations suivantes :

   * **[!UICONTROL Identifiant de suite de rapports]**
   * **[!UICONTROL Titre du site]**
   * **[!UICONTROL Fuseau horaire]**
   * **[!UICONTROL Date de mise en ligne]**
   * **[!UICONTROL Estimation du nombre de pages vues par jour]**

   ![Configurez votre nouveau formulaire de suite de rapports avec l’ID, le titre du site, le fuseau horaire, la date d’activation et les pages vues](assets/analytics_connnector_4.png)

1. Une fois la configuration terminée, cliquez sur **[!UICONTROL Créer une suite de rapports]**.

## Configuration des variables de conversion et des événements de succès {#configure-conversion-success}

Après avoir créé votre **[!UICONTROL suite de rapports]**, vous devez configurer vos **[!UICONTROL variables de conversion]** et **[!UICONTROL événements de succès]** comme suit :

1. Sélectionnez la **[!UICONTROL suite de rapports]** précédemment configurée.

1. À partir du bouton **[!UICONTROL Modifier les paramètres]**, sélectionnez **[!UICONTROL Conversion]** > **[!UICONTROL Variables de conversion]**.

   ![Menu Modifier les paramètres avec Conversion > Variables de conversion en surbrillance](assets/analytics_connnector_5.png)

1. Cliquez sur **[!UICONTROL Ajouter]** pour créer les identifiants nécessaires à la mesure de l&#39;impact de la campagne par e-mail, c&#39;est-à-dire le nom interne de la campagne (cid) et l&#39;identifiant de la table iNmsBroadlog (bid).

   Pour découvrir comment modifier les **[!UICONTROL variables de conversion]**, consultez la [documentation d’Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=fr#admin-tools){target="_blank"}.

   ![Liste des variables de conversion avec eVar 5 nommé ID de campagne et eVar 6 nommé ID de broadlog](assets/analytics_connnector_6.png)

1. Cliquez sur **[!UICONTROL Enregistrer]** lorsque vous avez terminé.

1. Ensuite, pour créer vos **[!UICONTROL Événements de succès]**, sélectionnez **[!UICONTROL Conversion]** > **[!UICONTROL Événements de succès]** à partir du bouton **[!UICONTROL Modifier les paramètres]**.

   ![Menu Modifier les paramètres avec Conversion > Événements de succès en surbrillance](assets/analytics_connnector_7.png)

1. Cliquez sur **[!UICONTROL Ajouter]** pour configurer les **[!UICONTROL événements de succès]** suivants :

   * **[!UICONTROL Ont cliqué]**
   * **[!UICONTROL Ayant ouvert]**
   * **[!UICONTROL Personnes ayant cliqué]**
   * **[!UICONTROL Traités]**
   * **[!UICONTROL Différés]**
   * **[!UICONTROL Envoyés]**
   * **[!UICONTROL Nombre total de rebonds]**
   * **[!UICONTROL Clics uniques]**
   * **[!UICONTROL Ouvertures uniques]**
   * **[!UICONTROL Désabonnement]**

   Pour découvrir comment configurer les **[!UICONTROL événements de succès]**, reportez-vous à la [documentation Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=fr).

   ![Liste des événements de succès personnalisés avec événements 7 à 16 activés : sur lesquels l’utilisateur a cliqué, ouvert, envoyé, désabonné](assets/analytics_connnector_8.png)

1. Cliquez sur **[!UICONTROL Enregistrer]** lorsque vous avez terminé.

## Créer un ensemble de classifications {#create-classification-set}

Depuis la migration vers l’API Adobe Analytics 2.0, vous devez également créer un **[!UICONTROL ensemble de classifications]** dans Adobe Analytics avant de configurer votre compte externe dans Campaign. Cet ensemble de classifications lie la variable de conversion que vous venez de créer (le nom de votre campagne interne) à la suite de rapports, de sorte que Campaign puisse automatiquement la découvrir et l’utiliser lorsque vous configurez le compte externe à l’étape suivante.

Pour créer votre ensemble de classifications :

1. Dans la barre de menu supérieure [!DNL Adobe Analytics], sélectionnez **[!UICONTROL Composants]** > **[!UICONTROL Ensembles de classifications]**, puis cliquez sur **[!UICONTROL Nouveau]**.

   ![Menu Composants d’Adobe Analytics avec les ensembles de classifications en surbrillance](assets/analytics_connnector_16.png)

1. Dans la boîte de dialogue **[!UICONTROL Ajouter un nouvel ensemble de classifications]** :

   ![Boîte de dialogue Ajouter un nouvel ensemble de classifications avec le nom, le type de Principal, les notifications et l’abonnement à la suite de rapports](assets/analytics_connnector_17.png)

   * Saisissez un **[!UICONTROL Nom]** pour l’ensemble de classifications.
   * Définissez le **[!UICONTROL Type]** sur **[!UICONTROL Principal]**.
   * Dans **[!UICONTROL Notifications de traitement]**, choisissez les personnes à avertir de la réussite ou de l’échec des traitements de l’ensemble de classification et indiquez les adresses e-mail correspondantes.
   * Dans **[!UICONTROL Abonnements]**, sélectionnez votre suite de rapports et la variable de conversion que vous avez créée pour le nom de la campagne interne à l’étape précédente.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

Pour plus d’informations sur les ensembles de classification, consultez la [documentation Adobe Analytics](https://experienceleague.adobe.com/fr/docs/analytics/components/classifications/sets/create-set){target="_blank"}.

Lorsque votre suite de rapports, vos variables de conversion, vos événements de succès et votre ensemble de classifications seront configurés, vous devrez configurer les **[!UICONTROL comptes externes]** dans Adobe Campaign.

## Configuration de votre compte externe Campaign {#external-account-ac}

Vous devez alors configurer votre compte externe **[!UICONTROL Web Analytics]** dans Adobe Campaign pour activer la synchronisation entre les deux solutions.

Veuillez noter que si l&#39;une de vos **[!UICONTROL suites de rapports]**, **[!UICONTROL variables de conversion]** ou **[!UICONTROL événements de succès]** n&#39;est pas visible lors de la configuration de votre compte externe, cela signifie que vous ne disposez pas d&#39;une autorisation pour ce nouveau composant dans le **[!UICONTROL profil de produit]** associé à l&#39;utilisateur.

Pour plus d’informations, consultez la page [Profils de produit pour Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=fr#product-profile-admins){target="_blank"}.

1. Accédez au dossier **[!UICONTROL Administration]** > **[!UICONTROL Plateforme]** > **[!UICONTROL Comptes externes]** dans l’arborescence de l’explorateur d’Adobe Campaign et cliquez sur **[!UICONTROL Nouveau]**.

   ![Liste des comptes externes dans l&#39;Explorateur Campaign avec le bouton Nouveau indiqué](assets/analytics_connnector_9.png)

1. Utilisez la liste déroulante pour sélectionner le type **[!UICONTROL Web Analytics]** et **[!UICONTROL Adobe Analytics]** dans la liste déroulante **[!UICONTROL Intégration]**.

   ![Nouveau compte externe de type Web Analytics et intégration d&#39;Adobe Analytics, Configuration du lien](assets/analytics_connnector_10.png)

1. Cliquez sur **[!UICONTROL Configurer]** en regard de la liste déroulante **[!UICONTROL Intégration]**.

1. Dans la fenêtre **[!UICONTROL Configurer l&#39;intégration d&#39;Analytics]**, associez votre compte externe à la suite de rapports créée précédemment en fournissant les informations suivantes :

   * **[!UICONTROL E-mail]**
   * **[!UICONTROL Org. IMS]**
   * **[!UICONTROL Société Analytics]**
   * **[!UICONTROL Suite de rapports]**


1. Dans la catégorie **[!UICONTROL eVars]**, mappez les deux **[!UICONTROL variables de conversion]** configurées dans [!DNL Adobe Analytics].

   >[!NOTE]
   >
   >Les champs Identifiant de la campagne et Identifiant du broadlog sont collectés via JavaScript sur la landing page ou via des règles de traitement. [En savoir plus sur les règles de traitement](https://experienceleague.adobe.com/fr/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![Configurer l’intégration avec la suite de rapports de mappage d’onglets Adobe Analytics, les eVars et les événements de succès](assets/analytics_connnector_11.png)

1. Dans la catégorie **[!UICONTROL Événements]**, mappez les dix **[!UICONTROL événements de succès]** configurés dans [!DNL Adobe Analytics].

1. Cliquez sur **[!UICONTROL Soumettre]** lorsque vous avez terminé. Adobe Campaign va créer une **[!UICONTROL source de données]**, des **[!UICONTROL mesures calculées]**, des **[!UICONTROL segments de remarketing]** et des **[!UICONTROL classifications]** dans la **[!UICONTROL suite de rapports]** mappée.

   Une fois cette synchronisation entre [!DNL Adobe Analytics] et Adobe Campaign effectuée, vous pouvez fermer la fenêtre.

1. Les paramètres sont visibles dans l&#39;onglet **[!UICONTROL Paramètres des données]** de la fenêtre **[!UICONTROL Configurer l&#39;intégration d&#39;Analytics]**.

   À l&#39;aide du bouton **[!UICONTROL Synchroniser]**, [!DNL Adobe Campaign] synchronise les modifications de nom effectuées dans [!DNL Adobe Analytics]. Si le composant est supprimé dans [!DNL Adobe Analytics], il est barré dans [!DNL Adobe Campaign] ou affiché avec le message **introuvable**.

   ![Onglet Paramètres de données répertoriant les eVars d’intégration, les événements et les classifications, avec le bouton Synchroniser](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > Vous ne pouvez pas ajouter ni supprimer de segments dans cette version de Campaign v8.

1. Depuis votre **[!UICONTROL compte externe]**, cliquez sur le lien **[!UICONTROL Enrichir la formule...]** pour modifier la formule de calcul des URL afin de spécifier les informations d&#39;intégration pour l&#39;outil de Web Analytics (soit les identifiants de campagne) et les domaines des sites dont l&#39;activité doit faire l&#39;objet d&#39;un tracking.

   ![Compte externe avec le lien Enrichir la formule mis en surbrillance](assets/analytics_connnector_13.png)

1. Indiquez le ou les noms de domaine des sites.

   ![Enrichissement de la formule de calcul pour la boîte de dialogue des URL trackées avec le champ Domaine(s)](assets/analytics_connnector_14.png)

1. Cliquez sur **[!UICONTROL Suivant]** et vérifiez que les noms de domaines ont bien été enregistrés.

   ![Éditeur de formules de calcul avec l&#39;option Surcharger la formule et le script de tracking](assets/analytics_connnector_15.png)

1. Au besoin, vous pouvez surcharger la formule de calcul. Pour cela, cochez la case et modifiez la formule directement dans la fenêtre.

   >[!IMPORTANT]
   >
   >Ce type de paramétrage s&#39;adresse à des utilisateurs experts : toute erreur dans cette formule risque de bloquer la diffusion des e-mails.

1. L’onglet **[!UICONTROL Avancé]** vous permet de configurer ou modifier des paramètres plus techniques.

   * **[!UICONTROL Durée de vie]** : permet de définir un délai (en jours) après lequel les événements web seront récupérés dans Adobe Campaign par les workflows techniques. Par défaut : 180 jours.
   * **[!UICONTROL Persistance]** : permet de définir la période pendant laquelle tout événement web (un achat, par exemple) peut être attribué à une campagne de remarketing. Valeur par défaut : 7 jours.

>[!NOTE]
>
>Si vous utilisez plusieurs outils de mesure d’audience, vous pouvez sélectionner **[!UICONTROL Autre]** dans la liste déroulante **[!UICONTROL Partenaires]** lors de la création du compte externe. Vous ne pouvez référencer qu&#39;un seul compte externe dans les propriétés des diffusions : vous devrez donc adapter la formule des URL trackées en ajoutant les paramètres attendus par l&#39;Adobe et tous les autres outils de mesure utilisés.

## Workflow technique des processus Web Analytics {#technical-workflows-of-web-analytics-processes}

L’échange des données entre Adobe Campaign et Adobe Analytics est géré par un workflow technique qui s’exécute en arrière-plan.

Ce workflow est disponible à partir de l&#39;arborescence de l&#39;explorateur Campaign, sous le dossier **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Workflows techniques]** > **[!UICONTROL Processus Web Analytics]**.

![Workflow technique de processus Web Analytics avec étapes d&#39;envoi de signal, de calcul delta et d&#39;indicateur](assets/webanalytics_workflows.png)

Le workflow **[!UICONTROL Envoi des indicateurs et des attributs de campagne]** permet d&#39;envoyer les indicateurs des campagnes par e-mail via Adobe Campaign vers [!DNL CX Enterprise] à l&#39;aide du connecteur Adobe Analytics. Ce workflow est déclenché à 4 heures du matin tous les jours et peut prendre 24 heures pour que les données soient envoyées à Analytics.

Veuillez noter que ce workflow ne devrait pas être redémarré. Dans le cas contraire, il renverrait toutes les données précédentes, ce qui peut fausser les résultats dAnalytics.

Les indicateurs concernés sont les suivants :

* **[!UICONTROL Messages à envoyer]** (@toDeliver)
* **[!UICONTROL Traités]** (@processed)
* **[!UICONTROL Succès]** (@success)
* **[!UICONTROL Nombre total d&#39;ouvertures]** (@totalRecipientOpen)
* **[!UICONTROL Destinataires ayant ouvert]** (@recipientOpen)
* **[!UICONTROL Nombre total de destinataires ayant cliqué]** (@totalRecipientClick)
* **[!UICONTROL Personnes ayant cliqué]** (@personClick)
* **[!UICONTROL Nombre de clics distincts]** (@recipientClick)
* **[!UICONTROL Désinscription (opt-out)]** (@optOut)
* **[!UICONTROL Erreurs]** (@error)

>[!NOTE]
>
>Les données envoyées sont le delta basé sur le dernier instantané qui peut entraîner des valeurs négatives dans les données de mesure.

Les attributs envoyés sont les suivants :

* **[!UICONTROL Nom interne]** (@internalName)
* **[!UICONTROL Libellé]** (@label)
* **[!UICONTROL Libellé]** (operation/@label) : uniquement si le package **Campaign** est installé
* **[!UICONTROL Nature]** (operation/@nature) : uniquement si le package **Campaign** est installé
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Date de contact]** (scheduling/@contactDate)

## Suivi des diffusions {#tracking-deliveries-in-adobe-campaign}

Pour que [!DNL CX Enterprise] puisse suivre l&#39;activité sur les sites une fois la diffusion envoyée par Adobe Campaign, vous devez référencer le connecteur correspondant dans les propriétés de la diffusion. Pour cela, les étapes sont les suivantes :

1. Ouvrez la diffusion de la campagne destinée à être suivie.

   ![Diffusion par e-mail dans un workflow de campagne avec une flèche vers le bouton Propriétés de la diffusion](assets/webanalytics_delivery_properties_003.png)

1. Ouvrez les propriétés de la diffusion.
1. Dans l&#39;onglet **[!UICONTROL Web Analytics]**, sélectionnez le compte externe créé précédemment. Voir [Configuration de votre compte externe dans Adobe Campaign](#external-account-ac).

   ![Onglet Propriétés de diffusion de Web Analytics avec la liste des comptes Web Analytics affichant l’intégration d’Adobe Analytics](assets/webanalytics_delivery_properties_002.png)

1. Vous pouvez maintenant envoyer votre diffusion et accéder au rapport correspondant dans Adobe Analytics.


## Créer une campagne de remarketing {#create-a-re-marketing-campaign}

Pour préparer votre campagne de remarketing, il vous suffit de créer des modèles de diffusion à utiliser pour les campagnes de remarketing. Configurez ensuite votre campagne de remarketing et liez-la à un segment. Chaque segment doit comporter une campagne de remarketing différente.

Les campagnes de remarketing démarrent automatiquement une fois qu’Adobe Campaign a récupéré les segments qui analysent le comportement des personnes ciblées par la campagne initiale. En cas d’abandon de panier ou de consultation de produits sans achat, une diffusion est envoyée aux personnes destinataires concernées afin que leur navigation sur le site entraîne la finalisation de leur achat.

Adobe Campaign fournit des modèles de diffusion personnalisés que vous pouvez utiliser ou dont vous pouvez vous inspirer pour préparer vos campagnes.

1. Dans l&#39;**[!UICONTROL Explorateur]**, accédez au dossier **[!UICONTROL Ressources]** > **[!UICONTROL Modèles]** > **[!UICONTROL Modèles de diffusion]** de l&#39;arborescence Adobe Campaign.
1. Dupliquez le modèle **[!UICONTROL Diffuser par e-mail (remarketing)]** ou les exemples de modèles de remarketing proposés par Adobe Campaign.
1. Personnalisez le modèle selon vos besoins, puis enregistrez-le.
1. Créez une opération et sélectionnez le modèle **[!UICONTROL Opération de remarketing]** dans la liste déroulante.
1. Cliquez sur le lien **[!UICONTROL Paramétrer...]** pour indiquer le segment et le modèle de diffusion associé à l&#39;opération.
1. Sélectionnez le [compte externe](#external-account-ac) Analytics et le segment concerné.
1. Sélectionnez le modèle de diffusion à utiliser pour cette opération de remarketing, puis cliquez sur **[!UICONTROL Terminer]** pour fermer la fenêtre.
1. Cliquez sur **[!UICONTROL OK]** pour fermer la fenêtre de l&#39;opération.

Le rapport **[!UICONTROL Efficacité du remarketing]** est accessible via la page des rapports globaux. Il permet de visualiser le nombre de contacts convertis (ayant effectué un achat) par rapport au nombre d’abandons de panier suite à la campagne de remarketing d’Adobe Campaign. Le taux de conversion est calculé par semaine, par mois ou depuis le début de la synchronisation entre Adobe Campaign et Adobe Analytics.

**Rubriques connexes :**

* [Intégration Campaign - Triggers Experience Cloud](ac-triggers.md)
