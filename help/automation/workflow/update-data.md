---
product: campaign
title: Mise à jour de données
description: En savoir plus sur l’activité de workflow de mise à jour des données
feature: Workflows, Targeting Activity, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 63b214c7-bbbf-448b-b3af-b3b7a7a5b65c
TQID: 'https://experienceleague.adobe.com/9-8CMVv6UNU-0cggEat72cStNKk4Bv9wqApeatuq-Fo'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 84%
---
# Mise à jour de données{#update-data}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment choisir un type d&#39;opération, identifier des enregistrements dans la base de données et sélectionner les champs à mettre à jour afin de pouvoir effectuer une mise à jour en masse des champs de la base de données.

>[!ENDSHADEBOX]

Une activité de type **Mise à jour de données** permet de mettre à jour en masse les champs de la base de données.

## Type d&#39;opération {#operation-type}

Le champ **[!UICONTROL Type d&#39;opération]** permet de choisir le traitement à réaliser sur les données de la base de données :

* **[!UICONTROL Ajouter ou mettre à jour]** : ajouter des données ou les mettre à jour si elles ont déjà été ajoutées auparavant.
* **[!UICONTROL Ajouter]** : ajouter des données uniquement.
* **[!UICONTROL Mettre à jour]** : mettre à jour des données uniquement.
* **[!UICONTROL Mettre à jour et fusionner les collections]** : mettre à jour les données et choisir un enregistrement principal, puis lier les éléments liés aux doublons de cet enregistrement principal. Les doublons peuvent ensuite être supprimés sans créer d’éléments orphelins attachés.
* **[!UICONTROL Supprimer]** : supprimez des données.

![L&#39;activité Mise à jour de données avec la liste de type Opération ouverte, affichant Insérer ou mettre à jour via Supprimer.](assets/s_advuser_update_data_1.png)

Le champ **[!UICONTROL Taille de lot]** permet de sélectionner le nombre d’éléments de la transition entrante qui seront mis à jour. Par exemple, si vous indiquez 500, les 500 premiers enregistrements traités seront mis à jour.

## Identification des enregistrements {#record-identification}

Indiquez comment identifier les enregistrements dans la base de données :

* Si les données en entrée correspondent à une dimension de ciblage existante, sélectionnez l&#39;option **[!UICONTROL En utilisant directement la dimension de ciblage]** et sélectionnez-la dans le champ **[!UICONTROL Dimension mise à jour]**.

  Vous pouvez afficher les champs de la dimension sélectionnée à l&#39;aide du bouton en forme de loupe **[!UICONTROL Editer ce lien]**.

* Dans le cas contraire, indiquez un ou plusieurs liens qui permettront d&#39;identifier les données dans la base ou utilisez directement des clés de réconciliation.

![Activité Mise à jour de données, Identification des enregistrements : sélection du schéma Destinataires comme dimension Mise à jour.](assets/s_advuser_update_data_2.png)

## Sélection des champs à mettre à jour {#selecting-the-fields-to-be-updated}

Utilisez l&#39;icône **[!UICONTROL Associer automatiquement les champs de même nom]** pour que Adobe Campaign identifie automatiquement les champs à mettre à jour.

![Champs pour mettre à jour le tableau renseigné par le bouton de la baguette qui associe automatiquement les champs du même nom.](assets/s_advuser_update_data_3b.png)

Vous pouvez également utiliser l&#39;icône **[!UICONTROL Ajouter]** pour sélectionner manuellement les champs de la base de données à mettre à jour.

![Bouton Modifier l’expression sur une nouvelle ligne Champs à mettre à jour, ouvrant le sélecteur de champ pour le document Destinataires.](assets/s_advuser_update_data_3.png)

Sélectionnez tous les champs à mettre à jour et, au besoin, ajoutez des conditions pour que cette mise à jour soit réalisée. Pour cela, utilisez la colonne **[!UICONTROL Prise en compte si]**. Les conditions sont appliquées les unes après les autres, dans l&#39;ordre de la liste. Utilisez les flèches situées à droite pour modifier l&#39;ordre des mises à jour.

Vous pouvez utiliser plusieurs fois le même champ de destination.

Dans le cadre d&#39;une opération de type **[!UICONTROL Ajouter ou mettre à jour]**, vous pouvez sélectionner individuellement, pour chaque champ, l&#39;opération à appliquer. Pour cela, sélectionner la valeur souhaitée dans la colonne **[!UICONTROL Opération]**.

![Colonne Opération des champs pour mettre à jour le tableau avec les options Tous, Insérer et Mettre à jour.](assets/s_advuser_update_data_5.png)

Les champs **[!UICONTROL modifiedDate]**, **[!UICONTROL modifiedBy]**, **[!UICONTROL createdDate]** et **[!UICONTROL createdBy]** sont automatiquement mis à jour lors d&#39;une mise à jour de données, sauf si leur gestion est explicitement paramétrée dans le tableau de mise à jour des champs.

La mise à jour des enregistrements n’est effectuée que pour les enregistrements contenant au moins une différence. Si les valeurs sont les mêmes, aucune mise à jour n’est effectuée.

Le lien **[!UICONTROL Paramètres avancés]** vous permet de spécifier des options supplémentaires pour le traitement des données mises à jour ainsi que pour la gestion des doublons. Vous pouvez également effectuer les actions suivantes :

* **[!UICONTROL Désactiver la gestion automatique des clés]**.
* **[!UICONTROL Désactiver l&#39;audit]**.
* **[!UICONTROL Vider la valeur destination si la valeur source est vide (NULL)]**. Cette option est automatiquement cochée par défaut.
* **[!UICONTROL Mettre à jour toutes les colonnes dont les noms correspondent]**.
* Préciser les conditions de prise en compte des éléments de la source à l&#39;aide d&#39;une expression dans le champ **[!UICONTROL Prise en compte]**.
* Préciser les conditions de prise en compte des doublons à l&#39;aide d&#39;une expression. Si vous cochez l&#39;option **[!UICONTROL Ignorer les enregistrements concernant la même cible]**, seul le premier de la liste des expressions sera pris en compte.

**[!UICONTROL Générer une transition sortante]**

Crée une transition sortante qui sera activée à la fin de l’exécution. La mise à jour marque généralement la fin d’un workflow de ciblage et l’option n’est donc pas activée par défaut.

**[!UICONTROL Générer une transition sortante pour les rejets]**

Crée une transition sortante qui contient les enregistrements qui n’ont pas été correctement traités après la mise à jour (par exemple en cas de doublon). La mise à jour marque généralement la fin d’un workflow de ciblage et l’option n’est donc pas activée par défaut.

## Mise à jour et fusion des collections {#updating-and-merging-collections}

La mise à jour des données et la fusion des collections vous permet de mettre à jour les données contenues dans un enregistrement à l’aide de données provenant d’un ou plusieurs enregistrements secondaires, afin de n’en conserver qu’un seul si vous le souhaitez. Ces mises à jour sont gérées par un ensemble de règles.

>[!NOTE]
>
>Cette option vous permet également de traiter les références aux enregistrements secondaires des tables de travail des workflows (targetWorkflow), des diffusions (targetDelivery) et des listes (targetList). Le cas échéant, ces liens apparaissent dans la liste de sélection des champs et collections.

1. Sélectionnez le type d&#39;opération **[!UICONTROL Mettre à jour et fusionner les collections]**.

   ![L&#39;activité Mise à jour de données avec le type d&#39;opération Mettre à jour et fusionner les collections sélectionné dans la liste Type d&#39;opération .](assets/update_and_merge_collections1.png)

1. Sélectionnez l’ordre de priorité des liens. Vous pouvez ainsi identifier l’enregistrement principal. Les liens disponibles varient en fonction de la transition entrante.

   ![Section d&#39;identification des enregistrements répertoriant les liens, par ordre de priorité, utilisés pour trouver l&#39;enregistrement principal.](assets/update_and_merge_collections2.png)

1. Indiquez les collections à déplacer vers l&#39;enregistrement primaire et les champs à mettre à jour.

   Renseignez également les règles s&#39;appliquant à ces derniers lorsqu&#39;un ou plusieurs enregistrements secondaires sont identifiés. Pour ce faire, vous pouvez utiliser le [Générateur d&#39;expression](../../v8/start/filter-conditions.md#list-of-functions). Par exemple, en indiquant que c&#39;est la valeur mise à jour le plus récemment parmi les différents enregistrements qui doit être conservée.

   Indiquez ensuite les conditions de prise en compte de la règle.

   Enfin, indiquez le type de mise à jour à effectuer. Vous pouvez par exemple choisir de supprimer les enregistrements secondaires après la mise à jour des données.

   Vous pouvez par exemple configurer la fusion de collections contenant des données hétérogènes telles que la liste des abonnements d’une personne destinataire. Grâce aux règles, vous pouvez ainsi créer des historiques d’abonnements à partir des abonnements des enregistrements secondaires, ou encore déplacer la liste des abonnements d’un enregistrement secondaire vers un enregistrement primaire.

1. Indiquez éventuellement l&#39;ordre dans lequel vous souhaitez que les enregistrements secondaires soient traités, en sélectionnant **[!UICONTROL Paramètres avancés]** > **[!UICONTROL Doublons]**.

   ![Champs et collections de l&#39;enregistrement cible à mettre à jour, avec l&#39;expression Source et les colonnes Pris en compte si.](assets/update_and_merge_collections3.png)

Les données des enregistrements secondaires sont associées à l’enregistrement principal si les règles définies sont applicables. En fonction du type de mise à jour sélectionné, les enregistrements secondaires peuvent être supprimés.

## Exemple : mise à jour de données suite à un enrichissement {#example--update-data-following-an-enrichment}

La section [Étape 2 : Écriture des données enrichies dans la table « Achats »](create-a-summary-list.md#step-2--writing-enriched-data-to-the--purchases--table) du cas d’utilisation qui détaille la création d’une liste de récapitulation offre un exemple de mise à jour de données après une activité d’enrichissement.

## Paramètres d&#39;entrée {#input-parameters}

* tableName
* schéma

Chacun des événements entrants doit spécifier une cible définie par ces paramètres.
