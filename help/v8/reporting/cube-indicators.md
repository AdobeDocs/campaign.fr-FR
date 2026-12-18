---
title: Créer un cube dans Adobe Campaign
description: Découvrez comment créer des cubes.
feature: Reporting
role: Developer
level: Beginner
exl-id: 03a6816b-e51a-4eaf-ab76-02d24f97ba46
TQID: 'https://experienceleague.adobe.com/XLxFJOA5J9hP-CxI3JmYBHyvCBZyerwJYBrX1IkvrMY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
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
source-wordcount: '1078'
ht-degree: 68%
---
# Créer un cube{#create-a-cube}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment sélectionner la table de travail, définir des dimensions et créer des indicateurs pour un cube afin d&#39;exporter directement des données dans un rapport ou d&#39;insérer un tableau croisé dynamique basé sur un cube.

>[!ENDSHADEBOX]

## Espace de travail des cubes {#cube-workspace}

Pour utiliser les cubes, accédez à **[!UICONTROL Administration > Configuration > Cubes]** dans l’Explorateur Campaign.

![Nœud Cubes sous Administration > Configuration dans l&#39;explorateur, avec la liste des cubes et les détails des cubes sélectionnés](assets/cube-node.png)

Les cubes vous permettent d’effectuer les opérations suivantes :

* Exporter les données directement dans un rapport, conçu sous l’onglet **[!UICONTROL Rapports]** de la plateforme Adobe Campaign.

  Pour cela, créez un nouveau rapport et sélectionnez le cube à utiliser.

  ![Création d&#39;un nouveau rapport à partir des modèles de cube disponibles, avec les destinataires sélectionnés et un libellé saisi avant la création](assets/create-new-cube.png)

  Les cubes sont des modèles à partir desquels des rapports sont créés. Une fois le modèle sélectionné, cliquez sur **[!UICONTROL Créer]** pour configurer et afficher le nouveau rapport.

  Vous pouvez alors adapter les mesures, modifier le mode d&#39;affichage ou configurer le tableau, puis afficher le rapport à partir du bouton central.

  ![Nouveau rapport basé sur un cube, avec des mesures, des champs Age et Pays/Région et le bouton permettant d&#39;afficher le tableau croisé dynamique](assets/display-cube-table.png)

* Vous pouvez référencer un cube dans la boîte de **[!UICONTROL Requête]** d’un rapport afin d’en utiliser les indicateurs, comme illustré dans l’exemple ci-dessous :

  ![Activité de requête d&#39;un rapport avec l&#39;option Utiliser un cube sélectionnée et un cube choisi dans le champ Cube](assets/cube-report-query.png)

* Insérer un tableau croisé dynamique basé sur un cube dans n’importe quelle page d’un rapport. Pour ce faire, référencez le cube à utiliser sous l’onglet **[!UICONTROL Données]** du tableau croisé dynamique de la page concernée.

  ![Onglet Données d&#39;un tableau croisé dynamique sur une page de rapport, avec un cube sélectionné dans le champ Cube et les dimensions Âge et Ville](assets/cube-in-a-report.png)

  Pour plus dʼinformations, consultez la section [Exploration des données dans un rapport](cube-tables.md#explore-the-data-in-a-report).


>[!CAUTION]
>
>Pour créer des cubes, vous avez besoin d’autorisations d’administrateur.
>

## Créer un cube{#cube-create}

Avant de créer un rapport basé sur un cube, identifiez les dimensions et mesures pertinentes, puis créez-les dans le cube.

Pour créer un cube, procédez comme suit :

1. Sélectionner la table de travail. [En savoir plus](#select-the-work-table).
1. Définissez des dimensions. [En savoir plus](#define-dimensions).
1. Définissez des mesures. [En savoir plus](#build-indicators).
1. Créez des agrégats (facultatif). [En savoir plus](customize-cubes.md#calculate-and-use-aggregates).

Dans l’exemple ci-dessous, vous allez découvrir comment créer rapidement un cube simple et l’utiliser dans un rapport afin d’en exporter ses mesures.

### Sélection de la table de travail {#select-the-work-table}

Pour créer un cube, procédez comme suit :

1. Cliquez sur le bouton **[!UICONTROL Nouveau]** situé au-dessus de la liste des cubes.

   ![Boîte de dialogue Nouveau cube avec les options de la source de faits, le champ de schéma de faits, un libellé et le bouton Enregistrer](assets/create-a-cube.png)

1. Sélectionnez le schéma qui contient les éléments que vous souhaitez explorer (également appelé « schéma des faits »). Dans cet exemple, sélectionnez le tableau par défaut **Destinataire**.
1. Cliquez sur **[!UICONTROL Enregistrer]** pour créer le cube. Il est alors ajouté à la liste des cubes. Vous pouvez maintenant utiliser les onglets pour le configurer.

1. Cliquez sur le lien **[!UICONTROL Filtrer les données de la source...]** pour appliquer les calculs de ce cube aux données de la base de données.

   ![Onglet Général du cube avec le lien Filtrer les données sources ouvrant la boîte de dialogue Modifier le filtre avec la condition Âge supérieur à 18](assets/cube-filter-source.png)

### Définition des dimensions {#define-dimensions}

Une fois le cube créé, vous pouvez définir ses dimensions. Les dimensions sont les angles d’analyse définis pour chaque cube en fonction du schéma des faits qui leur est associé. Il s’agit des dimensions explorées dans l’analyse, comme le temps (année, mois, date), une classification de produits ou de contrats (famille, référence, etc.), un segment de population (par ville, tranche d’âge, statut, etc.).

Pour créer des dimensions, procédez comme suit :

1. Accédez à l’onglet **[!UICONTROL Dimension]** du cube et cliquez sur le bouton **[!UICONTROL Ajouter]** pour créer une dimension.
1. Dans le **[!UICONTROL Champ d’expression]**, cliquez sur l’icône **[!UICONTROL Éditer l’expression]** pour sélectionner le champ qui contient les données concernées.

   ![Onglet Dimensions avec le bouton Ajouter et la boîte de dialogue de nouvelle dimension ; l’icône Modifier l’expression sélectionne le champ](assets/cube-add-dimension.png)

1. Dans cet exemple, nous avons choisi l’**Âge** du destinataire. Pour ce champ, vous pouvez définir un compartimentage afin de regrouper les âges et faciliter la lisibilité des informations. Il est recommandé de définir un compartimentage lorsqu’il peut y avoir plusieurs valeurs distinctes.

Pour cela, cochez l&#39;option **[!UICONTROL Activer la mise en classe.]** [En savoir plus](customize-cubes.md#data-binning).

1. Ajoutez une dimension de type **Date**. Ici, nous souhaitons afficher les dates de création des profils de destinataires. Pour cela, cliquez sur **[!UICONTROL Ajouter]** et choisissez le champ **[!UICONTROL Date de création]** dans la table des destinataires.
Vous pouvez personnaliser le mode d’affichage de la date. Pour ce faire, sélectionnez la hiérarchie à utiliser et les niveaux à générer :

![Boîte de dialogue de la dimension Date de création avec les Niveaux pour créer des options : Années, Trimestres, Mois, Jours et Heures](assets/cube-date-dimension.png)

Dans notre exemple, nous souhaitons afficher uniquement les années, mois et jours. Il n’est pas possible d’utiliser à la fois les semaines et les trimestres/mois : ces niveaux ne sont pas compatibles.

1. Créez une autre dimension pour analyser les données relatives à la ville du destinataire. Pour cela, ajoutez une nouvelle dimension et sélectionnez la ville, sous le noeud **[!UICONTROL Localisation]** du schéma des destinataires.

Vous pouvez activer le compartimentage pour faciliter la lecture des informations et lier les valeurs à une [énumération](../config/enumerations.md).

Sélectionnez l’énumération dans la liste déroulante. Notez que cette énumération doit être définie comme **[!UICONTROL Réservée au compartimentage]**.

![Dimension de ville avec Activer la mise en classe, lier dynamiquement les valeurs à une énumération et Libellé des autres valeurs](assets/cube-dimension-with-enum.png)

Seules les valeurs présentes dans l’énumération seront affichées. Toutes les autres seront regroupées sous le libellé défini dans le champ **[!UICONTROL Libellé des autres valeurs]**.

Pour plus d&#39;informations, consultez la section [Gérer dynamiquement les classes](customize-cubes.md#dynamically-manage-bins).

### Construction des indicateurs {#build-indicators}

Une fois les dimensions définies, vous pouvez indiquer un mode de calcul pour les valeurs à afficher dans les cellules.

Pour ce faire, créez les indicateurs sous l’onglet **[!UICONTROL Mesures]**. Créez autant de mesures qu’il y a de colonnes à afficher dans les rapports basés sur ce cube.

Pour créer les indicateurs, procédez comme suit :

1. Accédez à l’onglet **[!UICONTROL Mesures]** et cliquez sur le bouton **[!UICONTROL Ajouter]**.
1. Sélectionnez le type de mesure et la formule à appliquer. Dans cet exemple, nous souhaitons comptabiliser le nombre de femmes parmi les destinataires. Notre mesure se base sur le schéma des faits et utilise l&#39;opérateur **[!UICONTROL Comptage]**.

   ![Boîte de dialogue de nouvelle mesure avec la mesure définie à l&#39;aide du schéma des faits, de l&#39;opérateur Compter et du lien Filtrer les données de la mesure](assets/cube-new-measure.png)

   Utilisez le lien **[!UICONTROL Filtrer les données de la mesure...]** pour ne sélectionner que les femmes. [En savoir plus](customize-cubes.md#define-measures).

   ![Boîte de dialogue Modifier le filtre avec la condition Genre égal à et la valeur Femme sélectionnée dans la liste Valeur](assets/cube-filter-measure-data.png)

1. Saisissez le libellé de la mesure et enregistrez-la.

   ![Les femmes terminées mesurent avec l&#39;opérateur Comptage, le genre de filtre égal à Femme et le champ Libellé avant d&#39;enregistrer](assets/cube-save-measure.png)

1. Enregistrez le cube.


Vous pouvez maintenant créer un rapport basé sur ce cube. [En savoir plus](cube-tables.md).
