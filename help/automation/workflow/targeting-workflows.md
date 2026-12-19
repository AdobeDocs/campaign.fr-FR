---
title: Créer un workflow de ciblage
description: Découvrez comment créer des audiences cibles dans un workflow.
feature: Query Editor, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 27be9d5a-168c-470e-a480-f3c71858fc75
TQID: 'https://experienceleague.adobe.com/njUqAgkAYMjYMBQvnwt9HOO0aBNX8BRmKJZeccYejhc'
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
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2800'
ht-degree: 83%
---
# Créer un workflow de ciblage{#target-data}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment définir les dimensions de ciblage et de filtrage, créer des requêtes avec des données supplémentaires, segmenter les données avec l’union, l’intersection, l’exclusion et le partage, et gérer les données afin de pouvoir créer plusieurs cibles de diffusion.

>[!ENDSHADEBOX]

Le workflow peut être utilisé pour interroger la base de données et segmenter vos données. Le module de workflow de campagne est un outil puissant permettant d&#39;exécuter des activités de gestion des données, d&#39;extraire, d&#39;enrichir et de transformer des données, de gérer des audiences et d&#39;affiner les populations.

Les workflows de ciblage vous permettent de créer plusieurs cibles de diffusion. Grâce aux activités de workflow, vous pouvez créer des requêtes, définir des unions ou des exclusions en fonction de critères spécifiques, ou encore ajouter des planifications. Le résultat de ce ciblage peut être transféré automatiquement vers une liste qui pourra servir de cible aux actions de diffusion.

En complément de ces activités, les options de Data Management permettent de manipuler les données et d&#39;accéder à des fonctionnalités avancées pour répondre à des problématiques de ciblage complexes. Voir à ce sujet la section [Data Management](targeting-workflows.md#data-management).

Toutes ces activités sont regroupées dans le premier onglet du workflow.

>[!NOTE]
>
>Les activités de ciblage sont présentées dans la section [À propos des activités de workflow](activities.md).

Les workflows de ciblage peuvent être créés et édités à partir du noeud **[!UICONTROL Profils et Cibles > Traitements > Workflows de ciblage]** de l&#39;arborescence Adobe Campaign ou à partir du menu **[!UICONTROL Profils et Cibles > Workflows de ciblage]** de la page d&#39;accueil.

![Liste des workflows de ciblage dans la console cliente sous Profils et cibles, avec les workflows existants et un bouton Créer.](assets/target_wf.png)

Les workflows de ciblage qui s&#39;inscrivent dans le contexte d&#39;une opération sont stockés avec tous les workflows des opérations.

## Étapes essentielles pour créer un workflow de ciblage {#implementation-steps-}

Les étapes de création d’un workflow de ciblage sont détaillées dans les sections suivantes :

1. **Identification** des données dans la base de données : consultez la section [Création de requêtes](#create-queries).
1. **Préparation** des données pour répondre aux besoins des diffusions : consultez la section [Enrichissement et modification des données](#enrich-and-modify-data).
1. **Utilisation** des données pour effectuer des mises à jour ou dans une diffusion : consultez la section [Mise à jour de la base de données](use-workflow-data.md#update-the-database).

Les résultats de tous les enrichissements et manipulations effectués lors du ciblage sont stockés pour être accessibles dans les champs de personnalisation, notamment pour les utiliser dans la création de messages personnalisés. Pour plus d’informations, consultez la section [Données de la cible](use-workflow-data.md#target-data).

## Dimension de ciblage et dimension de filtrage {#targeting-and-filtering-dimensions}

Lors des opérations de segmentation des données, la clé de ciblage est mappée à une dimension de filtrage. La dimension de ciblage vous permet de définir la population ciblée par l’opération : personnes destinataires, personnes titulaires d’un contrat, opérateur ou opératrice, personnes abonnées, etc. La dimension de filtrage vous permet de sélectionner la population selon certains critères : détention d’un contrat, inscription à une newsletter, etc.

Par exemple, pour sélectionner les clientes et clients détenteurs d’une assurance-vie depuis plus de 5 ans, sélectionnez la dimension de ciblage **Clientes et clients** et la dimension de filtrage **Détention d’un contrat**. Vous pouvez ensuite définir les conditions de filtrage dans l’activité de requête.

Lors de la sélection d&#39;une dimension de ciblage, seules les dimensions de filtrage compatibles sont proposées dans l&#39;interface.

Ces deux dimensions doivent être liées. Ainsi, le contenu de la liste **[!UICONTROL Dimension de filtrage]** dépend de la dimension de ciblage indiquée dans le premier champ.

Par exemple, pour les destinataires (**recipient**), les dimensions de filtrage disponibles seront les suivantes :

![Boîte de dialogue de requête avec la dimension de ciblage Destinataires et la liste Filtrage des dimensions ouverte, affichant le log de diffusion des destinataires.](assets/query-filter-dimensions.png)

Tandis que pour les **visiteurs**, la liste proposera les dimensions de filtrage suivantes :

![Boîte de dialogue de requête avec la dimension de ciblage Visiteurs et la liste Dimension de filtrage ouverte, affichant l’abonnement des visiteurs.](assets/query-filter-dimension-2.png)

## Création de requêtes {#create-queries}

### Travailler avec les données additionnelles {#select-data}

Une activité **[!UICONTROL Requête]** permet de sélectionner des données de base pour créer la population cible. Voir à ce sujet la section [Créer une requête](query.md#creating-a-query).

Les activités suivantes peuvent également servir à lancer des requêtes et à affiner les données de la base de données : [Requête incrémentale](incremental-query.md), [Lecture de liste](read-list.md).

Il est possible de collecter des données supplémentaires pour les transférer et les traiter tout au long du cycle de vie du workflow. Pour en savoir plus à ce sujet, consultez les sections [Ajouter des données](query.md#adding-data) et [Modifier les données additionnelles](#edit-additional-data).

### Modification des données additionnelles {#edit-additional-data}

Une fois que des données additionnelles ont été ajoutées, vous pouvez les éditer ou les utiliser pour affiner la cible définie dans l&#39;activité de requête.

Le lien **[!UICONTROL Editer les données additionnelles...]** permet de visualiser les données qui ont été ajoutées et éventuellement de les modifier ou d&#39;en ajouter de nouvelles.

![Activité Requête avec le lien Modifier les données additionnelles mis en surbrillance sous Informations complémentaires.](assets/edit-additional-data.png)

Pour ajouter des données aux colonnes de sortie définies précédemment, sélectionnez-les dans la liste des champs disponibles. Pour créer une colonne de sortie, cliquez sur l’icône **[!UICONTROL Ajouter]**, puis sélectionnez le champ et cliquez sur **[!UICONTROL Modifier une expression]**.

![Fenêtre de colonnes supplémentaires avec les champs disponibles, les colonnes de sortie et l&#39;icône Ajouter mise en surbrillance pour créer une colonne de sortie.](assets/query_add_an_output_column.png)

Cliquez sur le bouton **Sélection avancée**.

![Select une fenêtre d&#39;expression répertoriant les champs des destinataires, avec le bouton Sélection avancée en bas.](assets/query_add_an_output_column_formula.png)

Indiquez le mode de calcul du champ à ajouter, par exemple un agrégat.

![Étape de type formule avec Traitement sur une fonction d&#39;agrégat sélectionnée et l&#39;option Somme sélectionnée.](assets/query_add_aggregate.png)

L’option **[!UICONTROL Ajouter un sous-élément]** vous permet de rattacher des données calculées à la collection. Vous pouvez ainsi sélectionner des données supplémentaires issues de la collection ou définir des calculs d’agrégats sur les éléments de la collection.

Les sous-éléments seront représentés en sous-arborescence de la collection à laquelle ils sont associés.

Les collections s’affichent dans le sous-onglet **[!UICONTROL Collections]**. Vous pouvez filtrer les éléments collectés en cliquant sur l’icône **[!UICONTROL Détail]** de la collection sélectionnée. L’assistant de filtrage permet de sélectionner les données collectées et de définir les conditions de filtrage à appliquer aux données de la collection.

### Affiner une cible en utilisant les données supplémentaires {#refine-the-target-using-additional-data}

Les données supplémentaires collectées peuvent permettre d’affiner le filtrage des données de la base. Pour ce faire, cliquez sur le lien **[!UICONTROL Affiner la cible en utilisant les données supplémentaires...]** pour surfiltrer les données ajoutées.

![Activité Requête avec le lien Affiner la cible en utilisant les données additionnelles mis en surbrillance.](assets/wf_add_data_use_additional_data.png)

### Homogénéisation des données {#homogenize-data}

Dans les activités de type **[!UICONTROL Union]** ou **[!UICONTROL Intersection]**, vous pouvez choisir de ne conserver que les données supplémentaires communes afin d’homogénéiser les données. Dans ce cas, la table de travail de sortie temporaire de cette activité ne contiendra que les données supplémentaires présentes dans tous les ensembles en entrée.

![Activité d&#39;intersection avec l&#39;option Utiliser des données additionnelles communes uniquement mise en surbrillance et sélectionnée.](assets/use-common-add-data-only.png)

### Réconcilier avec les données supplémentaires {#reconciliation-with-additional-data}

Pendant les phases de réconciliation des données (dans les activités **[!UICONTROL Union]**, **[!UICONTROL Intersection]**, etc.), vous pouvez sélectionner les colonnes à utiliser pour la réconciliation des données parmi les colonnes supplémentaires. Pour cela, configurez une réconciliation sur une sélection de colonnes et indiquez l’ensemble principal. Sélectionnez ensuite les colonnes dans la section inférieure de la fenêtre, comme dans l’exemple ci-dessous :

![Activité Intersection avec une sélection de colonnes choisies, un ensemble principal et les colonnes utilisées pour la liste de jointures.](assets/select-column-and-join.png)

Sélectionnez une expression et confirmez.

![Select une fenêtre d’expression pour une intersection, répertoriant les champs sous la dimension de ciblage avec le numéro de compte sélectionné.](assets/select-column-and-join-2.png)


### Création de sous-ensembles {#create-subsets}

L’activité **[!UICONTROL Partage]** vous permet de créer des sous-ensembles sur des critères définis à l’aide de requêtes d’extraction. Pour chaque sous-ensemble, lorsque vous modifiez une condition de filtrage sur la population, vous accédez à l’activité de requête standard et pouvez ainsi définir les conditions de segmentation de la cible.

Vous pouvez diviser une cible en plusieurs sous-ensembles en utilisant uniquement les données supplémentaires comme conditions de filtrage, ou en complément des données de la cible. Vous pouvez également utiliser des données externes si vous avez acheté l’option **Federated Data Access**.

Voir à ce sujet la section [Création de sous-ensembles à l&#39;aide de l&#39;activité Partage](#create-subsets-using-the-split-activity).

## Données de segment {#segment-data}

### Réunion de plusieurs cibles (Union) {#combine-several-targets--union-}

L’activité d’union vous permet de regrouper le résultat de plusieurs activités dans une même transition. Les ensembles ne doivent pas nécessairement être homogènes.

![Activité d&#39;union avec les options de réconciliation Clés uniquement, Toutes les colonnes partagées et Une sélection de colonnes.](assets/union-keys-only.png)

Les options de réconciliation des données sont les suivantes :

* **[!UICONTROL Uniquement les clés]**

  Cette option peut être utilisée si les populations en entrée sont homogènes.

* **[!UICONTROL Toutes les colonnes communes]**

  Cette option permet de réconcilier les données à partir de toutes les colonnes communes aux différentes populations de la cible.

  Adobe Campaign identifie les colonnes d’après leur nom. Un seuil de tolérance est accepté : par exemple, une colonne « E-mail » pourra être reconnue comme identique à une colonne « @email ».

* **[!UICONTROL Une sélection de colonnes]**

  Sélectionnez cette option pour définir la liste des colonnes sur lesquelles sera appliquée la réconciliation des données.

  Sélectionnez d&#39;abord l&#39;ensemble principal (celui qui contient les données sources), puis les colonnes à utiliser pour la jointure.

  ![Activité d&#39;union avec une sélection de colonnes, un jeu de Principal et le compte et l&#39;origine des colonnes de jointure sélectionnés.](assets/join-reconciliation-options.png)

  >[!CAUTION]
  >
  >Lors de la réconciliation des données, les populations ne sont pas dédupliquées.

  Vous pouvez limiter la taille de la population à un nombre donné d’enregistrements. Pour cela, cliquez sur l’option correspondante et indiquez le nombre d’enregistrements à conserver.

  Indiquez également l&#39;ordre de priorité des populations entrantes : la section inférieure de la fenêtre liste les transitions entrantes de l&#39;activité d&#39;union et vous permet de les ordonner en utilisant les flèches bleues situées à droite de la fenêtre.

  Les enregistrements conservés seront issus d&#39;abord de la population de première transition entrante de la liste, puis, si le nombre maximum n&#39;est pas atteint, ils seront issus de la population de la deuxième transition entrante, etc.

  ![Activité d&#39;union avec limitation de la taille de la population générée vérifiée et des priorités des populations entrantes.](assets/join_limit_nb_priority.png)

### Extraction des données communes (Intersection) {#extract-joint-data--intersection-}

![Populations A, B et C avec des contours marquant les zones couvertes par l&#39;union, l&#39;intersection et l&#39;exclusion.](assets/traitements.png)

L&#39;intersection permet de ne récupérer que les lignes communes aux populations des transitions entrantes. Cette activité doit être configurée comme l&#39;activité d&#39;union.

Il est par ailleurs possible de ne conserver qu&#39;une sélection de colonnes ou seulement les colonnes communes entre les populations entrantes.

L’activité d’intersection est présentée dans la section [Intersection](intersection.md).

### Exclusion dʼune population (Exclusion) {#exclude-a-population--exclusion-}

L’activité d’exclusion vous permet d’exclure d’une population cible les éléments d’une autre population cible. La dimension de ciblage en sortie de cette activité sera celle de l’ensemble principal.

Si nécessaire, il est possible de manipuler les tables entrantes. En effet, pour exclure une cible d’une autre dimension, cette cible doit être replacée dans la même dimension de ciblage que la cible principale. Pour ce faire, cliquez sur le bouton **[!UICONTROL Ajouter]** et indiquez les conditions de modification des dimensions.

La réconciliation entre les données se fait au choix par identifiant, changement d&#39;axe ou jointure.

![Activité d&#39;exclusion avec la boîte de dialogue Définition de l&#39;exception ouverte, avec les options Ensemble exclu et Changement de dimension.](assets/exclusion-add-rule.png)

### Création de sous-ensembles à lʼaide de lʼactivité Partage {#create-subsets-using-the-split-activity}

L&#39;activité **[!UICONTROL Partage]** est une activité standard qui permet de créer autant d&#39;ensembles que nécessaires à partir d&#39;une ou plusieurs dimensions de filtrage et de générer en sortie une transition par sous-ensemble ou une transition unique.

Les données additionnelles véhiculées par la transition entrante peuvent être utilisées dans les critères de filtrage.

Pour la configurer, vous devez d&#39;abord sélectionner des critères :

1. Dans votre workflow, placez une activité de type **[!UICONTROL Partage]**.
1. Dans l&#39;onglet **[!UICONTROL Général]**, sélectionnez l&#39;option souhaitée : **[!UICONTROL Utiliser les données de la cible et les données additionnelles]**, **[!UICONTROL Utiliser les données additionnelles uniquement]** ou **[!UICONTROL Utiliser des données externes]**.
1. Si l&#39;option **[!UICONTROL Utiliser les données de la cible et les données additionnelles]** est sélectionnée, la dimension de ciblage permet d&#39;utiliser toutes les données véhiculées par la transition entrante.

   ![Partagez l&#39;onglet Général de l&#39;activité avec l&#39;option Utiliser les données de la cible et les données additionnelles et la liste des dimensions de filtrage.](assets/split-general-tab-options.png)

   Lors de la création des sous-ensembles, ce sont les paramètres de filtrage définis ci-avant qui sont utilisés.

   Pour définir les conditions de filtrage, choisissez l’option **[!UICONTROL Ajouter une condition de filtrage sur la population entrante]** et cliquez sur le lien **[!UICONTROL Modifier…]**. Indiquez ensuite les conditions de filtrage pour la création de ce sous-ensemble.

   ![Partage de l&#39;onglet Sous-ensembles d&#39;activités avec Ajouter une condition de filtrage sur la population entrante sélectionnée et le lien Modifier.](assets/split-subset-config-all-data.png)

   Un exemple illustrant comment utiliser les conditions de filtrage dans l&#39;activité **[!UICONTROL Partage]** pour segmenter la cible en différentes populations est décrit dans le [workflow de diffusion cross-canal](cross-channel-delivery-workflow.md).

   Le champ **[!UICONTROL Libellé]** permet d&#39;associer un nom au sous-ensemble que vous venez de créer. Ce nom sera celui de la transition sortante correspondante.

   Vous pouvez également associer un code segment au sous-ensemble afin de l&#39;identifier et l&#39;utiliser pour cibler la population de ce sous-ensemble.

   Au besoin, vous pouvez modifier les dimensions de ciblage et de filtrage individuellement pour chaque sous-ensemble à créer. Pour ce faire, modifiez la condition de filtrage du sous-ensemble et cochez la case **[!UICONTROL Utiliser une dimension de filtrage spécifique]**.

   ![Boîte de dialogue de requête avec l&#39;option Utiliser une dimension de filtrage spécifique cochée, au-dessus des dimensions de ciblage et de filtrage.](assets/split-subset-config-specific-filtering.png)

1. Si l&#39;option **[!UICONTROL Utiliser les données additionnelles uniquement]** est sélectionnée, seules les données additionnelles sont proposées pour réaliser le filtrage des sous-ensembles.

1. Si l&#39;option **Federated Data Access** est activée, l&#39;option **[!UICONTROL Utiliser des données externes]** permet d&#39;exploiter les données d&#39;une base externe déjà paramétrée ou de créer une connexion à une base de données.

Nous devons ensuite ajouter de nouveaux sous-ensembles :

1. Cliquez sur le bouton **[!UICONTROL Ajouter]** et définissez les critères de filtrage.

   ![Onglet Fractionner les sous-ensembles d’activités avec le bouton Ajouter en surbrillance pour créer un nouvel onglet de sous-ensemble à côté de Sous-ensemble.](assets/wf_split_add_a_tab.png)

1. Définissez la dimension de filtrage dans l&#39;onglet **[!UICONTROL Général]** de l&#39;activité (voir ci-dessus). Elle est appliquée par défaut à tous les sous-ensembles.

   ![Onglet Sous-ensembles d&#39;activités fractionnées affichant les onglets des sous-ensembles A, B et C et les options de condition de filtrage pour le sous-ensemble B.](assets/wf_split_edit_filtering.png)

1. Si nécessaire, vous pouvez modifier la dimension de filtrage pour chaque sous-ensemble individuellement. Cela vous permet, à partir de la même activité de partage, de créer un ensemble avec toutes les personnes titulaires d’un contrat Gold, un autre avec toutes les personnes destinataires ayant cliqué dans la dernière newsletter et un troisième regroupant les personnes de 18 à 25 ans ayant effectué un achat en magasin au cours des 30 derniers jours. Pour ce faire, sélectionnez l’option **[!UICONTROL Utiliser une dimension de filtrage spécifique]** et sélectionnez le contexte de filtrage des données.

Une fois les sous-ensembles créés, par défaut, l&#39;activité de partage propose en sortie autant de transitions que de sous-ensembles :

![Workflow dans lequel une activité Partage comporte trois transitions sortantes, Sous-ensemble 1, Sous-ensemble 2 et Sous-ensemble 3, pour séparer les activités.](assets/wf_split_multi_outputs.png)

Vous pouvez regrouper tous ces sous-ensembles dans une seule transition de sortie. Dans ce cas, le lien vers les sous-ensembles respectifs sera visible dans le code segment, par exemple. Pour ce faire, sélectionnez l’option **[!UICONTROL Générer tous les sous-ensembles dans le même tableau]**.

![Onglet Général de l’activité Partage avec l’option Générer tous les sous-ensembles d’une même table cochée et mise en surbrillance.](assets/wf_split_single_output.png)

Vous pourrez par exemple positionner une seule activité de diffusion et personnaliser le contenu de cette diffusion en fonction du code segment de chacun des ensembles de destinataires.


Vous pouvez également créer des sous-ensembles à l’aide de l’activité **[!UICONTROL Cellules]**. Pour plus d&#39;informations, consultez la section [Cellules](cells.md).

### Utilisation des données ciblées {#using-targeted-data}

Une fois les données identifiées et préparées, elles peuvent être utilisées dans les contextes suivants :

* Vous pouvez mettre à jour les données de la base suite à la manipulation des données dans les différentes étapes du workflow.

  Pour plus d&#39;informations, consultez la section [Mise à jour de données](update-data.md).

* Vous pouvez également actualiser le contenu de listes existantes.

  Pour plus d&#39;informations, consultez la section [Mise à jour de liste](list-update.md).

* Vous pouvez préparer ou démarrer des diffusions directement dans le workflow.

  Voir à ce propos les sections [Diffusion](delivery.md), [Agir sur une diffusion](delivery-control.md) et [Diffusion au fil de l’eau](continuous-delivery.md).

## Data Management {#data-management}

Dans Adobe Campaign, le module Data Management regroupe un ensemble d’activités permettant de résoudre des problèmes de ciblage complexes en proposant des outils plus efficaces et plus flexibles. Cela vous permet d’implémenter une gestion cohérente de toutes les communications vers une personne contact, en utilisant les informations liées à ses contrats, ses abonnements, sa réactivité aux diffusions, etc. Data Management vous permet de suivre le cycle de vie des données lors des opérations de segmentation, notamment :

* simplifier et optimiser les processus de ciblage, y compris en incluant des données qui n&#39;ont pas été modélisées dans le datamart (création de nouvelles tables : extension locale à chaque workflow de ciblage, en fonction de son paramétrage).
* conserver et véhiculer des calculs intermédiaires, notamment dans les phases de construction des cibles ou pour l&#39;administration des bases de données.
* accéder aux bases externes (optionnel) : prise en compte de bases de données hétérogènes dans le processus de ciblage.

Pour réaliser ces opérations, Adobe Campaign propose :

* Activités de collecte de données : [Transfert de fichier](file-transfer.md), [Chargement (fichier)](data-loading-file.md), [Chargement (SGBD)](data-loading-rdbms.md), [Mise à jour de données](update-data.md). Cette première étape de la collecte des données les prépare pour permettre leur traitement dans d’autres activités. Plusieurs paramètres doivent être surveillés afin de s’assurer que le workflow s’exécute correctement et donne les résultats attendus. Par exemple, lorsque vous importez des données, la clé primaire (Pkey) de ces données doit être unique pour chaque enregistrement.
* Les activités de ciblage enrichies avec des options de Data Management : [Requête](query.md), [Union](union.md), [Intersection](intersection.md), [Partage](split.md). Cela vous permet de configurer une union ou une intersection entre des données de plusieurs dimensions de ciblage différentes, sous réserve qu’une réconciliation des données soit possible.
* Activités de transformation des données : [Enrichissement](enrichment.md), [Changement de dimension](change-dimension.md).

>[!CAUTION]
>
>Dans les workflows, dans le cas où deux tables sont liées, la suppression d&#39;un élément de la table source n&#39;entraîne pas la suppression de ses données liées.
>  
>Par exemple, la suppression d’une personne destinataire via un workflow n’entraînera pas la suppression de ses historiques de diffusion. En revanche, la suppression d’une personne destinataire directement dans le dossier « Personnes destinataires » de l’arborescence entraînera bien la suppression de toutes les données qui lui sont liées.

### Enrichissement et modification des données {#enrich-and-modify-data}

En complément de la dimension de ciblage, la dimension de filtrage permet de préciser la nature des données collectées. Voir à ce sujet la section [Dimension de ciblage et dimension de filtrage](targeting-workflows.md#targeting-and-filtering-dimensions).

Les données identifiées et collectées peuvent être enrichies, regroupées et manipulées afin d&#39;optimiser la construction de la cible. Pour ce faire, en plus des activités de manipulation de données présentées dans [cette section](#segmen-data), utilisez les méthodes suivantes :

* L’activité **[!UICONTROL Enrichissement]** permet d’ajouter momentanément des colonnes à un schéma et d’ajouter des informations à certains éléments. Elle est présentée dans la section [Enrichissement](enrichment.md) du référentiel des activités.
* L’activité **[!UICONTROL Edition du schéma]** permet de modifier la structure d’un schéma. Elle est présentée dans la section [Edition du schéma](edit-schema.md) du référentiel des activités.
* L’activité **[!UICONTROL Changement de dimension]** permet de modifier la dimension de ciblage pendant le cycle de construction de la cible. Elle est présentée dans la section [Changement de dimension](change-dimension.md).
