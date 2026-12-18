---
product: campaign
title: Configuration dʼun dʼimport récurrent
description: Découvrez comment paramétrer un modèle de workflow pour les imports récurrents.
feature: Workflows, Data Management
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 13f0091b-b62c-47df-9658-6631ba1cf03a
TQID: 'https://experienceleague.adobe.com/vIpmjGcrExOXwjT5E81kTdPKSzs79XZumZDKU-hWqSI'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1336'
ht-degree: 85%
---
# Configuration d’un workflow d’import récurrent {#setting-up-a-recurring-import}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer un modèle de workflow avec les activités Chargement, Enrichissement, Partage, Déduplication et Mise à jour des données afin de pouvoir importer régulièrement des fichiers avec la même structure.

>[!ENDSHADEBOX]

L&#39;utilisation d&#39;un modèle de workflow est une bonne pratique si vous devez importer régulièrement des fichiers de structure identique.

Cet exemple montre comment pré-paramétrer un workflow qui pourra être réutilisé pour importer des profils en provenance d’un CRM dans la base de données Adobe Campaign. Pour plus d’informations sur tous les paramètres possibles pour chaque activité, consultez cette [section](activities.md).

1. Créez un nouveau modèle de workflow à partir de **[!UICONTROL Ressources > Modèles > Modèles de workflow]**.
1. Ajoutez les activités suivantes :

   * **[!UICONTROL Chargement (fichier)]** : définissez la structure attendue du fichier contenant les données à importer.
   * **[!UICONTROL Enrichissement]** : réconciliez les données importées avec celles de la base de données.
   * **[!UICONTROL Partage]** : créez des filtres pour traiter les enregistrements différemment selon qu&#39;ils aient pu ou non être réconciliés.
   * **[!UICONTROL Déduplication]** : dédupliquez les données du fichier entrant avant son import dans la base de données.
   * **[!UICONTROL Mise à jour de données]** : mettez la base de données à jour avec les profils importés.

   ![Workflow d&#39;import de modèle : chargement des données (fichier), enrichissement, partage, déduplication, deux activités Mise à jour de données et Fin.](assets/import_template_example0.png)

1. Configurez l&#39;activité **[!UICONTROL Chargement (fichier)]** :

   * Définissez la structure attendue du fichier en chargeant un exemple de fichier. Il ne doit contenir que quelques lignes, mais toutes les colonnes nécessaires à l’import doivent y figurer. Vérifiez et modifiez le format du fichier pour vous assurer que le type de chaque colonne est correctement défini : texte, date, entier, etc. Par exemple :

     ```
     lastname;firstname;birthdate;email;crmID
     Smith;Hayden;23/05/1989;hayden.smith@mailtest.com;123456
     ```

   * Dans la section **[!UICONTROL Nom du fichier à charger]**, sélectionnez **[!UICONTROL Charger un fichier présent sur le poste local]** et laissez le champ vide. A chaque fois qu’un nouveau workflow sera créé à partir de ce modèle, vous pourrez préciser ici le fichier souhaité (tant qu’il correspond à la structure définie).

     Toutes les options sont utilisables, mais il faut modifier le modèle en conséquence. Par exemple, en sélectionnant **[!UICONTROL Spécifié dans la transition]**, vous pouvez ajouter une activité **[!UICONTROL Transfert de fichier]** en amont pour récupérer le fichier à importer à partir d’un serveur FTP/SFTP. Avec la connexion S3 ou SFTP, vous pouvez également importer des données de segments vers Adobe Campaign avec Adobe Real-time Customer Data Platform. Pour plus d’informations, consultez la [documentation d’Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=fr){target="_blank"}.

     ![Activité Chargement (fichier) avec un exemple de fichier aperçu et Chargez un fichier à partir de l&#39;ordinateur local sélectionné.](assets/import_template_example1.png)

1. Configurez l’activité **[!UICONTROL Enrichissement]**. Dans ce contexte, le but de cette activité est d’identifier les données entrantes.

   * Dans l’onglet **[!UICONTROL Enrichissement]**, sélectionnez **[!UICONTROL Ajouter des données]** et définissez un lien entre les données importées et la dimension de ciblage des personnes destinataires. Dans cet exemple, le champ personnalisé **Identifiant dans le CRM** permet de créer la condition de jointure. Utilisez le champ ou la combinaison de champs nécessaire tant que l’identification des enregistrements uniques reste possible.
   * Dans l&#39;onglet **[!UICONTROL Réconciliation]**, laissez l&#39;option **[!UICONTROL Identifier le document de ciblage à partir des données de travail]** décochée.

   ![Activité d&#39;enrichissement avec l&#39;écran de définition du lien : lien dont la cible peut ne pas exister, schéma Destinataires (nms) .](assets/import_template_example2.png)

1. Configurez l&#39;activité de **[!UICONTROL Partage]** pour récupérer les destinataires réconciliés dans une transition, et les destinataires qui n&#39;ont pas pu être réconciliés mais qui disposent de suffisamment de données dans une autre transition.

   La transition des personnes destinataires réconciliées peut alors être utilisée pour mettre à jour la base de données. La transition des personnes destinataires inconnues peut servir à créer de nouvelles entrées de destinataires dans la base de données si un ensemble d’informations minimum est disponible dans le fichier.

   Les destinataires ne pouvant pas être réconciliés et ne disposant pas de suffisamment de données sont sélectionnés dans une transition sortante complémentaire et peuvent être exportés dans un fichier séparé ou tout simplement ignorés.

   * Dans l&#39;onglet **[!UICONTROL Général]** de l&#39;activité, sélectionnez **[!UICONTROL Utiliser les données additionnelles uniquement]** comme paramètre de filtrage et vérifiez que la **[!UICONTROL Dimension de ciblage]** est paramétrée automatiquement sur **[!UICONTROL Enrichissement]**.

     Cochez l’option **[!UICONTROL Générer le complémentaire]** pour voir si des enregistrements n’ont pas pu être intégrés dans la base de données. Le cas échéant, vous pourrez alors appliquer d’autres traitements aux données complémentaires : export de fichier, mise à jour de liste, etc.

   * Dans le premier sous-ensemble de l’onglet **[!UICONTROL Sous-ensembles]**, ajoutez une condition de filtrage sur la population entrante pour sélectionner uniquement les enregistrements pour lesquels la clé primaire de la personne destinataire est différente de 0. De cette manière, les données du fichier réconciliées avec les destinataires de la base de données sont sélectionnées dans ce sous-ensemble.

     ![Diviser la clé primaire du sous-ensemble non égale à 0 avec le filtre Requête : clé primaire des destinataires non égale à 0.](assets/import_template_example3.png)

   * Ajoutez un second sous-ensemble pour sélectionner les enregistrements non réconciliés disposant de suffisamment de données pour être intégrés dans la base de données. Par exemple : adresse email, prénom et nom de famille.

     Les sous-ensembles sont traités dans l&#39;ordre dans lequel ils ont été créés, ce qui veut dire que lorsque ce second sous-ensemble est traité, tous les enregistrements qui existent déjà dans la base de données sont déjà sélectionnés dans le premier sous-ensemble.

     ![Divisez suffisamment les données du sous-ensemble pour insérer un filtrage sur l&#39;e-mail, le prénom et le nom non vide.](assets/import_template_example3_2.png)

   * Tous les enregistrement qui ne sont pas sélectionnés dans les deux premiers sous-ensembles sont sélectionnés dans le **[!UICONTROL Complémentaire]**.

1. Configurez l&#39;activité **[!UICONTROL Mise à jour de données]** située après la première transition sortante de l&#39;activité **[!UICONTROL Partage]** paramétrée précédemment.

   * Sélectionnez **[!UICONTROL Mise à jour]** comme **[!UICONTROL Type d&#39;opération]**, puisque la transition entrante contient uniquement des destinataires déjà présents dans la base de données.
   * Dans la section **[!UICONTROL Identification des enregistrements]**, sélectionnez **[!UICONTROL En utilisant des clés de réconciliation]** et définissez une clé entre la dimension de ciblage et le lien créé via l’**[!UICONTROL Enrichissement]**. Dans cet exemple, le champ personnalisé **Identifiant dans le CRM** est utilisé.
   * Dans la section **[!UICONTROL Champs à mettre à jour]**, indiquez les champs de la dimension des destinataires à mettre à jour avec la valeur de la colonne correspondante du fichier. Si les noms des colonnes du fichier sont identiques ou presque identiques aux noms des champs de la dimension des personnes destinataires, utilisez le bouton baguette magique pour faire correspondre les différents champs automatiquement.

     ![Mettez à jour les données avec l&#39;opération de mise à jour, les @crmid de clé de réconciliation sur les destinataires et les colonnes de fichier mappées aux champs.](assets/import_template_example6.png)

1. Configurez l&#39;activité **[!UICONTROL Déduplication]** située après la transition contenant les destinataires non réconciliés :

   * Sélectionnez **[!UICONTROL Editer la configuration]** et paramétrez la dimension de ciblage sur le schéma temporaire généré à partir de l&#39;activité **[!UICONTROL Enrichissement]** du workflow.

     ![Écran Dimension de ciblage de déduplication avec le schéma temporaire sélectionné et le schéma d&#39;enrichissement choisi.](assets/import_template_example4.png)

   * Dans cet exemple, le champ d’e-mail est utilisé pour trouver les profils uniques. Vous pouvez utiliser n’importe quel champ dont vous avez la certitude qu’il est rempli et qu’il fait partie d’une combinaison unique.
   * Dans l&#39;écran **[!UICONTROL Méthode de déduplication]**, sélectionnez **[!UICONTROL Paramètres avancés]** et cochez l&#39;option **[!UICONTROL Désactiver le filtrage automatique des enregistrements d&#39;identifiant 0]** pour veiller à ce que les enregistrements dont la clé primaire est égale à 0 (normalement, tous les enregistrements de cette transition) sont exclus.

   ![Activité Déduplication configurée pour dédupliquer dans le champ d’e-mail avec la méthode Choisir pour moi.](assets/import_template_example7.png)

1. Configurez l&#39;activité **[!UICONTROL Mise à jour de données]** située après l&#39;activité **[!UICONTROL Déduplication]** paramétrée précédemment.

   * Sélectionnez **[!UICONTROL Insertion]** comme **[!UICONTROL Type d&#39;opération]** comme la transition entrante contient uniquement des destinataires non présents dans la base de données.
   * Dans la section **[!UICONTROL Identification des enregistrements]**, sélectionnez **[!UICONTROL En utilisant directement la dimension de ciblage]** et choisissez la dimension **[!UICONTROL Destinataires]**.
   * Dans la section **[!UICONTROL Champs à mettre à jour]**, indiquez les champs de la dimension des destinataires à mettre à jour avec la valeur de la colonne correspondante du fichier. Si les noms des colonnes du fichier sont identiques ou presque identiques aux noms des champs de la dimension des personnes destinataires, utilisez le bouton baguette magique pour faire correspondre les différents champs automatiquement.

     ![Mettez à jour les données 2 avec l’opération d’insertion, la dimension de ciblage Destinataires et les colonnes de fichiers mappées aux champs de destinataire.](assets/import_template_example8.png)

1. Après la troisième transition de l’activité **[!UICONTROL Partage]**, ajoutez une activité **[!UICONTROL Extraction des données (fichier)]** et une activité **[!UICONTROL Transfert de fichier]** si vous voulez tracker les données non insérées dans la base de données. Paramétrez ces activités afin d’exporter la colonne dont vous avez besoin et de transférer le fichier sur un serveur FTP ou SFTP, où vous pourrez le récupérer.
1. Ajoutez une activité **[!UICONTROL Fin]** et enregistrez le modèle de workflow.

Le modèle est à présent utilisable et disponible pour chaque nouveau workflow. Il suffit alors de spécifier le fichier qui contient les données à importer dans l’activité **[!UICONTROL Chargement de données (fichier)]**.

![Workflow d&#39;import exécuté affichant le nombre d&#39;enregistrements sur chaque transition, y compris la transition Complémentaire vers Fin.](assets/import_template_example9.png)
