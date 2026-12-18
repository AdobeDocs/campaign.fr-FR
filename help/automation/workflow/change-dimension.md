---
product: campaign
title: Changement de dimension dans un workflow
description: Découvrez comment utiliser l’activité « Changement de dimension ».
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 71f36413-377a-4be6-921c-9e794fe882fd
TQID: 'https://experienceleague.adobe.com/BkGTNKy7N35h3jO5-Ao2x2-nClcv96wqT2AqIsAXlSA'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 67%
---
# Changement de dimension{#change-dimension}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment sélectionner une nouvelle dimension de ciblage, configurer la manière dont les doublons sont traités et ajouter des données dans l’onglet Résultat afin de pouvoir déplacer l’axe de la cible au fur et à mesure que vous créez une audience.

>[!ENDSHADEBOX]

Utilisez l’activité **[!UICONTROL Changement de dimension]** pour changer la dimension de ciblage au fur et à mesure que vous créez une audience. Cette activité déplace l’axe en fonction du modèle de données et de la dimension d’entrée. Par exemple, vous passez de la dimension « contrats » à la dimension « clients ».

Vous pouvez également utiliser cette activité pour définir les colonnes supplémentaires de la nouvelle cible et définir les critères de déduplication des données.

>[!IMPORTANT]
>
>Notez que les activités **[!UICONTROL Changer la dimension]** et **[!UICONTROL Modifier la source de données]** ne doivent pas être ajoutées sur une même ligne. Si vous devez utiliser les deux activités consécutivement, veillez à inclure une activité **[!UICONTROL Enrichissement]** entre les deux. Cela garantit une bonne exécution et évite les erreurs et conflits potentiels.

Pour configurer l’activité de **[!UICONTROL changement de dimension]**, respectez les étapes suivantes :

1. Sélectionnez la nouvelle dimension de ciblage à partir du champ **[!UICONTROL Changement de dimension]**.

   ![Modifier le champ de dimension de l’activité avec le sélecteur de champ ouvert et les abonnements sélectionnés comme nouvelle dimension](assets/s_user_change_dimension_param1.png)

1. Lors du changement de dimension, vous pouvez conserver tous les éléments ou sélectionner les éléments à conserver dans la sortie. Dans l’exemple suivant, le nombre maximum de doublons est défini sur 2.

   ![Option Limiter le nombre d&#39;éléments dans le nouveau document de ciblage sélectionné avec le champ Limite défini sur 2](assets/s_user_change_dimension_limit.png)

   Lorsque vous choisissez de ne conserver qu’un seul enregistrement, une collection s’affiche dans le schéma de travail : cette collection représente tous les enregistrements qui ne seront pas ciblés dans le résultat final (puisqu’un seul enregistrement est conservé). Cette collection vous permet, comme toute autre collection, de calculer des agrégats ou de récupérer des informations en colonnes.

   Par exemple, si on passe de la dimension des **[!UICONTROL Clients]** à celle des **[!UICONTROL Destinataires]**, il sera possible de cibler les clients d&#39;un magasin, en précisant le nombre d&#39;achats réalisés.

1. Si vous choisissez de ne pas conserver tous les enregistrements, vous pouvez configurer le mode de gestion des doublons.

   ![Boîte de dialogue de déduplication répertoriant les champs d&#39;e-mail et de numéro de compte avec les flèches qui définissent leur priorité](assets/s_user_change_dimension_param2.png)

   Les flèches bleues permettent de définir l&#39;ordre de priorité de traitement des doublons.

   Dans l’exemple ci-dessus, les destinataires seront dédupliqués d’abord sur leur adresse e-mail puis, au besoin, sur leur numéro de compte.

1. L&#39;onglet **[!UICONTROL Résultat]** permet d&#39;ajouter des informations complémentaires.

   Vous pouvez par exemple récupérer le numéro du département à partir du code postal en utilisant une fonction de type **Substring**. Pour cela :

   * Cliquez sur le lien **[!UICONTROL Ajouter des données...]** et sélectionnez **[!UICONTROL Données liées à la dimension de filtrage]**.

     ![Onglet Résultat Ajouter un lien de données ouvrant l&#39;assistant Données additionnelles avec Données liées à la dimension de filtrage sélectionnée](assets/wf_change-dimension_sample_01.png)

     >[!NOTE]
     >
     >Pour plus d’informations sur la création et la gestion des colonnes additionnelles, reportez-vous à la section [Ajouter des données](query.md#adding-data).

   * Choisissez la dimension de ciblage précédente (avant le basculement d&#39;axe) et sélectionnez le **[!UICONTROL Code Postal]** dans la sous-arborescence **[!UICONTROL Localisation]** du destinataire, puis cliquez sur **[!UICONTROL Editer l&#39;expression]**.

     ![Assistant de données supplémentaires avec code postal de la sous-arborescence Emplacement ajouté comme colonne de sortie et Modifier l&#39;expression](assets/wf_change-dimension_sample_02.png)

   * Cliquez sur **[!UICONTROL Sélection avancée]** et choisissez **[!UICONTROL Editer la formule à partir d&#39;une expression]**.

     ![Bouton de sélection avancée ouvrant le type de formule avec Modifier la formule à l&#39;aide d&#39;une expression sélectionnée](assets/wf_change-dimension_sample_03.png)

   * Utilisez les fonctions proposées dans la liste et indiquez le calcul à réaliser.

     ![Éditeur d&#39;expression avec la formule Sous-chaîne du code postal du caractère 1 avec la longueur 2 et la liste des fonctions](assets/wf_change-dimension_sample_04.png)

   * Pour finir, saisissez le libellé de la colonne que vous venez de créer.

     ![Colonnes de sortie avec le libellé Comté et l’expression Sous-chaîne(zip/Postcode, 1, 2)](assets/wf_change-dimension_sample_05.png)

1. Exécutez le workflow pour visualiser le résultat de cette configuration. Comparez les données contenues dans les tables avant et après l’activité de changement de dimension, et comparez la structure des tables du workflow, comme dans les exemples suivants :

   ![Afficher l&#39;option cible sur la transition avant le changement de dimension, avec ses données et son schéma dans Afficher la population](assets/wf_change-dimension_sample_06.png)

   ![Afficher l&#39;option cible après le changement de dimension, affichant les données avec la colonne Comté et le nouveau schéma](assets/wf_change-dimension_sample_07.png)
