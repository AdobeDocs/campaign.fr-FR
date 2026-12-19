---
title: Utiliser la fonctionnalité de fusion de l’activité de déduplication
description: Découvrez comment utiliser la fonctionnalité de fusion de l’activité de déduplication.
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ee201cfd-a351-41d8-a5ad-2f2e538dc643
TQID: 'https://experienceleague.adobe.com/kGX1fF3yFVneX-HV67BJtS-h2v-HNhG9cXHH7wRw2Tw'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '805'
ht-degree: 74%
---
# Utiliser la fonctionnalité de fusion de l’activité de déduplication {#deduplication-merge}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment activer la fonctionnalité de fusion, configurer les règles pour les champs à fusionner et passer en revue l’enregistrement fusionné afin de pouvoir définir un groupe de champs à fusionner en un seul enregistrement de données obtenu.

>[!ENDSHADEBOX]

## À propos de ce cas d&#39;utilisation {#about-this-use-case}

Ce cas d’utilisation décrit l’utilisation de la fonctionnalité **[!UICONTROL Fusion]** dans l’activité **[!UICONTROL Déduplication]**.

Pour plus d&#39;informations sur cette fonctionnalité, consultez la section [Fusion de champs en un seul enregistrement de données](deduplication.md#merging-fields-into-single-record).

L’activité **[!UICONTROL Déduplication]** est utilisée pour supprimer des lignes en double d’un jeu de données. Dans ce cas pratique, les données présentées ci-dessous sont dupliquées en fonction du champ E-mail.

| Date de la dernière modification | Prénom | Nom | Email | Téléphone mobile | Phone |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

Avec la fonctionnalité **[!UICONTROL Fusion]** de l&#39;activité Déduplication, vous pouvez configurer un jeu de règles pour que la déduplication définisse un groupe de champs à fusionner dans un seul enregistrement de données obtenu. Par exemple, avec un ensemble d’enregistrements en double, vous pouvez choisir de conserver le numéro de téléphone le plus ancien ou le nom le plus récent.

## Activation de la fonctionnalité Fusion {#activating-merge}


Pour activer la fonctionnalité de fusion, vous devez d&#39;abord configurer l&#39;activité **[!UICONTROL Déduplication]**. Pour ce faire, procédez comme suit :

1. Ouvrez l’activité, puis cliquez sur le lien **[Editer la configuration]**.

1. Sélectionnez le champ de réconciliation à utiliser pour la déduplication, puis cliquez sur **[!UICONTROL Suivant]**. Dans cet exemple, nous voulons dédupliquer en fonction du champ de l’e-mail.

   ![Fenêtre de dimension de ciblage Déduplication avec Destinataires sélectionnés et le champ de réconciliation d&#39;e-mail choisi.](assets/uc_merge_edit.png)

1. Cliquez sur le lien **[!UICONTROL Paramètres avancés]**, puis activez les options **[!UICONTROL Fusionner les enregistrements]** et **[!UICONTROL Utiliser plusieurs critères de fusion des enregistrements]**.

   ![Boîte de dialogue du paramètre de déduplication avec les options Fusionner les enregistrements et Utiliser plusieurs critères de fusion d&#39;enregistrements cochées.](assets/uc_merge_advanced_parameters.png)

1. L&#39;onglet **[!UICONTROL Fusion]** est ajouté à l&#39;écran de configuration de **[!UICONTROL Déduplication]**. Cet onglet permet de spécifier les données à fusionner lors de l&#39;exécution de la déduplication.

## Configuration des champs à fusionner {#configuring-rules}

Voici les règles à utiliser pour fusionner les données en un seul enregistrement :

* Conserver le nom le plus récent (champs de prénom et de nom),
* Conserver le téléphone portable le plus récent,
* Conserver le numéro de téléphone le plus ancien,
* Tous les champs d’un groupe doivent être non nuls pour être éligibles à l’enregistrement final.

Pour configurer ces règles, procédez comme suit :

1. Ouvrez l&#39;onglet **[!UICONTROL Fusion]**, puis cliquez sur le bouton **[!UICONTROL Ajouter]**.

   ![Onglet Fusionner de l&#39;activité Déduplication avec le bouton Ajouter au-dessus d&#39;une liste vide de données fusionnées.](assets/uc_merge_add.png)

1. Indiquez l&#39;identifiant et le libellé du groupe de champs à fusionner.

   ![Étape Identifiant et libellé de l&#39;assistant de sélection des données à fusionner, avec le nom de l&#39;identifiant et le nom du libellé saisis.](assets/uc_merge_identifier.png)

1. Indiquez les conditions de sélection des enregistrements à prendre en compte.

   ![L&#39;étape de filtrage avec des conditions Prénom n&#39;est pas vide et Nom n&#39;est pas vide pour la sélection des enregistrements à fusionner.](assets/uc_merge_filter.png)

1. Triez la date de la dernière modification afin de sélectionner le nom le plus récent.

   ![Étape de tri avec date de modification triée par ordre décroissant pour sélectionner l’enregistrement le plus récent.](assets/uc_merge_sort.png)

1. Sélectionnez les champs à fusionner. Dans cet exemple, nous voulons conserver les champs de prénom et de nom.

   ![Les champs à conserver s’exécutent avec le prénom et le nom sélectionnés comme colonnes de sortie.](assets/uc_merge_keep.png)

1. Les champs sont ajoutés au jeu de données à fusionner et un nouvel élément est ajouté au schéma de workflow.

   Répétez ces étapes pour configurer les champs de téléphone et de téléphone mobile.

   ![Onglet Fusionner répertoriant les groupes fusionnés Nom, mobile et téléphone avec leurs alias et conditions enabled-if.](assets/dedup8.png)

   ![Onglet Schéma affichant la structure de données générée de la déduplication avec les nœuds mobile, de nom et de téléphone.](assets/dedup9.png)

## Résultats {#results}

Après avoir configuré ces règles, les données suivantes sont reçues à la fin de l&#39;activité **[!UICONTROL Déduplication]**.

| Date de modification | Prénom | Nom | Email | Téléphone mobile | Phone |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

Le résultat est fusionné à partir des trois enregistrements selon les règles configurées précédemment. Après comparaison, il est conclu que le nom et le téléphone mobile les plus récents sont utilisés, ainsi que le numéro de téléphone original.

| Prénom | Nom | Email | Téléphone mobile | Phone |
|------------|-----------|-------|--------------|------|
| Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

>[!NOTE]
>
> Notez que le prénom qui a été fusionné est &quot;Bobby&quot;, car nous avons configuré une règle &quot;Nom&quot; composée à la fois du prénom et des derniers champs.
>
>Par conséquent, &quot;Bob&quot; (prénom le plus récent) n’a pas pu être pris en compte car le champ de nom associé était vide. La combinaison la plus récente de prénom et nom a été fusionnée dans l’enregistrement final.
