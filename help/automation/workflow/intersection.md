---
product: campaign
title: Intersection
description: Intersection
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 12777107-5ccc-4f19-9dcd-8f6cade3ee98
TQID: 'https://experienceleague.adobe.com/YZ8ONYG9SwzsTKbVi7RwDkv2BIBq45DfMchcFAVr3Gw'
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
source-wordcount: '493'
ht-degree: 83%
---
# Intersection{#intersection}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer l&#39;activité Intersection , générer un complémentaire pour la population restante et créer une liste à partir des résultats de plusieurs requêtes afin de pouvoir extraire la population commune à tous les résultats de l&#39;activité entrante.

>[!ENDSHADEBOX]

Une activité de type **Intersection** crée une cible à partir de l&#39;intersection des cibles reçues.

Une intersection permet d’extraire uniquement la population commune à tous les résultats de l’activité entrante. La cible est créée avec tous les résultats reçus : toutes les activités antérieures doivent donc être terminées avant que l’intersection puisse être exécutée. Pour configurer cette activité, vous devez saisir son libellé ainsi que les options relatives au résultat.

![Activité Intersection avec réconciliation définie sur Clés uniquement, un libellé Résultat et l&#39;option Générer le complémentaire](assets/s_user_segmentation_inter.png)

Pour plus d&#39;informations sur la configuration et l&#39;utilisation de l&#39;activité Intersection, voir la section [Extraire les données communes (Intersection)](targeting-workflows.md#extract-joint-data--intersection-).

Cochez l’option **[!UICONTROL Générer le complémentaire]** si vous souhaitez exploiter la population restante. Le complémentaire contiendra l’union des résultats de toutes les activités entrantes, moins l’intersection. Une seconde transition sortante sera alors ajoutée à l’activité, comme suit :

![Activité Intersection avec deux transitions sortantes, Résultat et Complémentaire](assets/s_user_segmentation_inter_compl.png)

## Exemple d&#39;intersection {#intersection-example}

Dans l&#39;exemple suivant, l&#39;intersection a pour but de calculer les destinataires communs à trois requêtes simples afin de les associer à une liste.

1. Insérez une activité de type **[!UICONTROL Intersection]** à la suite de trois requêtes simples.

   Dans cet exemple, les requêtes ciblent respectivement les destinataires masculins, les destinataires vivant à Paris et les destinataires âgés de 18 à 30 ans.

1. Paramétrez l&#39;intersection. Pour cela, sélectionnez la méthode de réconciliation **[!UICONTROL Uniquement les clés]** dans la mesure où les populations issues des requêtes contiennent des données homogènes.
1. Si vous avez ajouté des données additionnelles au niveau des requêtes, vous pouvez éventuellement choisir de ne conserver que celles qui sont communes en cochant la case correspondante.
1. Si vous souhaitez utiliser le reste des données (correspondant aux requêtes, mais pas à leur intersection), cochez la case **[!UICONTROL Générer le complémentaire]**.
1. Ajoutez une activité de mise à jour de liste après le résultat de l’intersection. Vous pouvez aussi ajouter une mise à jour de liste après le complémentaire dans le cas où vous souhaiteriez également l’utiliser.
1. Exécutez le workflow. Ici, deux personnes destinataires correspondent aux trois requêtes en entrée. Le complémentaire est composé de cinq personnes destinataires qui correspondent uniquement à une ou deux des trois requêtes.

   Le résultat de l’intersection est envoyé vers la première mise à jour de liste. Si vous avez choisi d’utiliser le complémentaire, ce dernier est également envoyé vers la seconde mise à jour de liste.

   ![Trois requêtes alimentant une Intersection dont le résultat et le complément vont à deux activités de mise à jour de liste](assets/intersection_example.png)

## Paramètres d&#39;entrée {#input-parameters}

* tableName
* schéma

Chacun des événements entrants doit spécifier une cible définie par ces paramètres.

## Paramètres de sortie {#output-parameters}

* tableName
* schéma
* recCount

Ce triplet de valeurs identifie la cible résultant de l&#39;intersection. **[!UICONTROL tableName]** est le nom de la table qui mémorise les identifiants de la cible, **[!UICONTROL schema]** est le schéma de la population (habituellement **[!UICONTROL nms:recipient]**) et **[!UICONTROL recCount]** est le nombre d’éléments dans la table.
