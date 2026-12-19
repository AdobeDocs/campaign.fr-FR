---
product: campaign
title: Mise à jour de liste
description: Mise à jour de liste
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: abb7f777-0b4a-4bf2-bcb6-32264f340a58
TQID: 'https://experienceleague.adobe.com/jUe51eJ7c3SJn-Lggdn4mmMzpdzsfckpY1FwpbswcxI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
source-wordcount: '650'
ht-degree: 82%
---
# Mise à jour de liste{#list-update}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment stocker une population dans une liste de destinataires, créer la liste avec un nom calculé et la purger ou l&#39;ajouter afin de pouvoir contrôler le contenu de la liste à chaque mise à jour.

>[!ENDSHADEBOX]

Une activité de type **Mise à jour de liste** enregistre la population spécifiée par la transition dans une liste de destinataires.

![L&#39;éditeur d&#39;activité de mise à jour de liste avec Spécifié explicitement sélectionné, le dossier Listes et les options de type d&#39;enregistrement.](assets/s_user_segmentation_update_group.png)

La liste peut être sélectionnée parmi les listes existantes.

Il est également possible de la créer à l’aide des options **[!UICONTROL Créer la liste si besoin (Nom calculé)]** et **[!UICONTROL Créer la liste si besoin (Dossier et nom calculés)]**. Ces options vous permettent de sélectionner le libellé de votre choix pour créer une liste, puis le dossier dans lequel elle sera enregistrée. Le libellé peut également être généré automatiquement en insérant des champs dynamiques ou un script. Les différents champs dynamiques sont disponibles dans le menu pop-up situé à droite du libellé.

![Activité de mise à jour de liste avec l&#39;option Créer la liste si nécessaire (Nom calculé) sélectionnée et un script de libellé calculé.](assets/s_user_segmentation_update_list_calc.png)

Si la liste existe déjà, les personnes destinataires seront ajoutées au contenu existant, sauf si vous cochez l’option **[!UICONTROL Purger la liste si elle existe (sinon ajouter à la liste)]**. Dans ce cas, le contenu de la liste est supprimé avant la mise à jour.

Si vous souhaitez que la liste créée ou mise à jour utilise une autre table que la table des destinataires, cochez l&#39;option **[!UICONTROL Créer ou utiliser une liste ayant sa propre table]**.

Pour utiliser cette option, les tables spécifiques concernées doivent avoir été configurées dans votre instance Adobe Campaign.

Généralement, la sauvegarde d&#39;une cible dans une liste marque la fin d&#39;un workflow. Par défaut, l&#39;activité **[!UICONTROL Mise à jour de liste]** n&#39;a donc pas de transition sortante. Cochez l&#39;option **[!UICONTROL Générer une transition sortante]** pour en ajouter une.

![Icône du bouton de lecture pour le lien vidéo.](assets/do-not-localize/how-to-video.png) [Découvrez comment créer une liste de destinataires à partir de l&#39;Explorateur en vidéo](#video)

## Exemple : mise à jour de liste {#example--list-update}

Dans l’exemple suivant, l’activité de mise à jour de liste suit une requête qui cible les hommes de plus de 30 ans résidant en France. La liste est initialement créée à partir des résultats de la requête. Elle est ensuite mise à jour chaque fois qu’elle est lancée à partir du workflow. Elle peut, par exemple, être utilisée régulièrement pour des offres promotionnelles ciblées de campagnes.

1. Placez une activité de type **[!UICONTROL Mise à jour de liste]** directement à la suite d&#39;une requête puis ouvrez-la pour pouvoir l&#39;éditer.

   Pour plus d&#39;informations sur la création d&#39;une requête dans un workflow, consultez la section [Requête](query.md).

1. Choisissez éventuellement un libellé pour l&#39;activité.
1. Sélectionnez l&#39;option **[!UICONTROL Créer la liste si besoin (Nom calculé)]** afin d&#39;indiquer que la liste sera créée lors de la première exécution du workflow, puis mise à jour lors des exécutions suivantes.
1. Sélectionnez le dossier dans lequel vous souhaitez enregistrer la liste.
1. Saisissez un libellé pour la liste. Vous pouvez insérer des champs dynamiques pour générer automatiquement le nom à partir de la liste. Dans cet exemple, la liste porte le même nom que la requête, afin d’identifier plus simplement son contenu.
1. Laissez l&#39;option **[!UICONTROL Purger la liste si elle existe (sinon la complète)]** sélectionnée afin de supprimer les destinataires ne correspondant plus aux critères de ciblage et d&#39;y insérer les nouveaux.
1. Laissez également l&#39;option **[!UICONTROL Créer ou utiliser une liste ayant sa propre table]** sélectionnée.
1. Laissez l&#39;option **[!UICONTROL Générer une transition sortante]** désélectionnée.
1. Cliquez sur **[!UICONTROL Ok]** puis lancez l&#39;exécution du workflow.

   ![Activité de mise à jour de liste définie pour créer la liste M_WestUS_18-30 dans le dossier Listes, avec purge et réutilisation vérifiées.](assets/s_user_segmentation_update_list_calc_example.png)

   La liste de destinataires correspondante est alors créée ou mise à jour.

## Paramètres d&#39;entrée {#input-parameters}

* tableName
* schéma

Identifie la population à sauvegarder dans le groupe.

## Paramètres de sortie {#output-parameters}

* groupId : Identifiant du groupe.

## Tutoriel vidéo {#video}

Cette vidéo montre comment créer une liste de destinataires à partir de l’Explorateur.

>[!VIDEO](https://video.tv.adobe.com/v/30599?captions=fre_fr)

D’autres vidéos pratiques sur Campaign sont disponibles [ici](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=fr){target="_blank"}.