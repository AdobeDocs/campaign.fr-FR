---
product: campaign
title: Déduplication
description: En savoir plus sur l’activité de workflow de déduplication
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f79a979d-bd1d-4a86-8844-563886692941
TQID: 'https://experienceleague.adobe.com/5MjpLOWpPziNQ7Kg7O2T-HfBNcq8re0Pui8QmyiJKjM'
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
source-wordcount: '1428'
ht-degree: 81%
---
# Déduplication{#deduplication}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment unifier les flux entrants avec une activité Union, configurer la méthode de déduplication pour exclure les doublons et fusionner les champs en un seul enregistrement, afin d&#39;éviter d&#39;envoyer une diffusion au même destinataire plusieurs fois.

>[!ENDSHADEBOX]

La déduplication supprime les doublons dans le ou les résultats des activités entrantes. La déduplication peut être effectuée en fonction de l’adresse e-mail, du numéro de téléphone ou d’un autre champ.

L’activité **[!UICONTROL Déduplication]** est utilisée pour supprimer des lignes en double d’un jeu de données. Par exemple, les enregistrements ci-dessous peuvent être considérés comme des doublons, car ils ont la même adresse e-mail et le même téléphone portable et/ou de domicile.

| Date de la dernière modification | Prénom | Nom | Email | Téléphone mobile | Phone |
|-----|------------|-----------|-------|--------------|------|
| 02/03/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |
| 05/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 07/22/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

L’activité **[!UICONTROL Déduplication]** peut conserver une ligne entière comme enregistrement unique après l’identification des doublons. Par exemple, dans le cas pratique ci-dessus, si l’activité est configurée pour ne conserver que l’enregistrement avec la **[!UICONTROL Date]** la plus ancienne, le résultat est le suivant :

| Date | Prénom | Nom | Email | Téléphone mobile | Phone |
|-----|----------|------------|-------|--------------|------|
| 02/03/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

L’enregistrement principal sélectionné transfère les données sans fusionner les données de champ avec d’autres données pertinentes dans les lignes en double.

Complémentaire :

| Date | Prénom | Nom | Email | Téléphone mobile | Phone |
|-----|------------|-----------|-------|--------------|------|
| 05/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 07/22/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

## Bonnes pratiques {#best-practices}

Lors d’une déduplication, les flux entrants sont traités séparément. Si, par exemple, une personne destinataire « A » est présente dans le résultat de la requête 1 et également dans le résultat de la requête 2, elle ne sera pas dédupliquée.

Ce cas de figure doit s&#39;aborder de cette manière :

* Créer une activité **Union** pour unifier chaque flux entrant.
* Créer une activité **Déduplication** positionnée après l&#39;activité **Union**.

![Deux requêtes jointes par une union, suivies d&#39;une activité Déduplication et d&#39;une mise à jour de liste](assets/dedup-best-practice.png)

## Configuration {#configuration}

Pour paramétrer une déduplication, vous devez renseigner son libellé, la méthode et les critères de déduplication et les options relatives au résultat.

1. Cliquez sur le lien **[!UICONTROL Editer la configuration...]** pour définir le mode de déduplication.

   ![Fenêtre d&#39;activité Déduplication avec le lien Modifier la configuration dans les paramètres de déduplication](assets/s_user_segmentation_dedup_param.png)

1. Sélectionnez le type de cible pour cette activité (par défaut, la déduplication est liée aux destinataires) et le critère à utiliser, c’est-à-dire le champ pour lequel des valeurs identiques permettent d’identifier les doublons.

   >[!NOTE]
   >
   >Si vous utilisez des données externes comme entrée, provenant par exemple d’un fichier externe, veillez à sélectionner l’option **[!UICONTROL Schéma temporaire]**.
   >
   >L&#39;option **[!UICONTROL Autre]** permet, à l&#39;étape suivante, de sélectionner le ou les critères à utiliser :

   ![Étape de la dimension de ciblage avec e-mail, SMS, téléphone, fax, adresse postale et autres options](assets/s_user_segmentation_dedup_param2.png)

1. L&#39;option **[!UICONTROL Autre]** permet, à l&#39;étape suivante, de sélectionner le ou les critères à utiliser en cas de valeurs identiques :

   ![Étape d&#39;identification des doublons avec la fenêtre Sélectionner une expression et le champ Date de naissance sélectionnés](assets/s_user_segmentation_dedup_param3.png)

1. Sélectionnez dans la liste déroulante la méthode de déduplication à utiliser et indiquez le nombre de doublons à conserver.

   ![Étape de la méthode de déduplication avec doublons à conserver et liste Méthode affichant quatre méthodes](assets/s_user_segmentation_dedup_param4.png)

   Les méthodes disponibles sont les suivantes :

   * **[!UICONTROL Choisir pour moi]** : sélectionne au hasard parmi les doublons l&#39;enregistrement à conserver.
   * **[!UICONTROL Par ordonnancement de valeurs]** : permet de définir un ordre de priorité des valeurs pour un ou plusieurs champs. Pour définir les valeurs, sélectionnez un champ ou créez une expression puis ajoutez la ou les valeurs dans le tableau correspondant. Cliquez sur le bouton **[!UICONTROL Ajouter]** situé au-dessus de la liste des valeurs pour définir un nouveau champ.

     ![En suivant une méthode de liste de valeurs avec l&#39;anglais et le français dans la liste de priorités et les options Autres valeurs](assets/s_user_segmentation_dedup_param5.png)

   * **[!UICONTROL Valeur non vide]** : permet de conserver en priorité les enregistrements pour lesquels la valeur de l&#39;expression sélectionnée n&#39;est pas vide.

     ![Méthode de valeur non vide avec le champ Expression et le champ Numéro de compte sélectionnés](assets/s_user_segmentation_dedup_param6.png)

   * **[!UICONTROL A partir d&#39;une expression]** : permet de conserver les enregistrements dont la valeur de l&#39;expression renseignée est la plus petite (ou la plus grande).

     ![Utilisation d&#39;une méthode d&#39;expression avec Status comme expression et conservation des enregistrements avec la plus grande valeur sélectionnée](assets/s_user_segmentation_dedup_param7.png)

   >[!NOTE]
   >
   >La fonctionnalité **[!UICONTROL Fusion]**, accessible via le lien **[!UICONTROL Paramètres avancés]**, vous permet de configurer un ensemble de règles afin de fusionner un champ ou un groupe de champs en un seul enregistrement de données obtenu. Pour plus d’informations à ce sujet, voir [Fusion de champs en un seul enregistrement](#merging-fields-into-single-record).

1. Cliquez sur **[!UICONTROL Terminer]** pour valider la méthode de déduplication sélectionnée.

   La section centrale de la fenêtre résume le paramétrage défini.

   Dans la section inférieure de la fenêtre d’édition de l’activité, vous pouvez modifier le libellé de la transition sortante de l’objet graphique et saisir un code segment qui sera associé au résultat de l’activité. Ce code peut être utilisé ultérieurement comme critère de ciblage.

   ![Activité Déduplication avec libellé de résultat Cible, code segment PRO et Générer le complémentaire coché](assets/s_user_segmentation_dedup_param8.png)

1. Cochez l’option **[!UICONTROL Générer le complémentaire]** si vous souhaitez exploiter la population restante. Le complémentaire est constitué de tous les doublons. Une autre transition sera alors ajoutée à l’activité, comme suit :

   ![Trois requêtes de profil alimentant la déduplication, avec des sorties Duplicate et Target envoyées à deux activités de mise à jour de liste](assets/s_user_segmentation_dedup_param9.png)

## Exemple : identifier des doublons avant une diffusion {#example--identify-the-duplicates-before-a-delivery}

Dans l&#39;exemple suivant, la déduplication porte sur l&#39;union de trois requêtes.

Le workflow a pour but de définir la cible d&#39;une diffusion en excluant les doublons afin d&#39;éviter d&#39;envoyer cette dernière plusieurs fois à un même destinataire.

Les doublons identifiés seront également intégrés à une liste constituée exclusivement de doublons qui pourra être réutilisée en cas de besoin ultérieur.

![Workflow avec une union de trois requêtes de profil, une déduplication, une diffusion et une mise à jour de liste sur la transition du complément](assets/deduplication_example.png)

1. Placez et reliez les différentes activités nécessaires au déroulement du workflow comme indiqué dans l&#39;illustration ci-dessus.

   L’activité d’union est utilisée ici pour « unifier » les trois requêtes en une seule transition. Ainsi, la déduplication ne s’effectuera pas individuellement pour chaque requête mais sur l’ensemble. Pour plus d’informations, consultez la section [Meilleures pratiques](#best-practices).

1. Ouvrez l&#39;activité de déduplication puis cliquez sur le lien **[!UICONTROL Editer la configuration...]** afin de pouvoir définir le mode de déduplication.
1. Dans la fenêtre qui s&#39;ouvre, sélectionnez **[!UICONTROL Schéma de la base]**.
1. Sélectionnez **Destinataires** en tant que dimensions de ciblage et de filtrage.
1. Sélectionnez le champ d’identification des doublons **[!UICONTROL E-mail]** afin de n’envoyer la diffusion qu’une seule fois par adresse mail, puis cliquez sur **[!UICONTROL Suivant]**.

   Si vous souhaitez baser l&#39;identification des doublons sur un champ précis, sélectionnez **[!UICONTROL Autre]** afin d&#39;accéder à la liste des champs disponibles.

1. Choisissez de ne conserver qu&#39;une seule entrée lorsque la même adresse e-mail est identifiée pour plusieurs destinataires.
1. Sélectionnez le mode de déduplication **[!UICONTROL Choisir pour moi]** afin que l&#39;enregistrement conservé en cas de doublons identifiés soit choisi au hasard, puis cliquez sur **[!UICONTROL Terminer]**.

Lors de l’exécution du workflow, toutes les personnes destinataires identifiées comme étant des doublons sont exclues du résultat (et donc de la diffusion) et ajoutées à la liste des doublons. Cette liste peut être réutilisée plutôt que de devoir identifier à nouveau les doublons.

## Fusion de champs en un seul enregistrement de données {#merging-fields-into-single-record}

La fonctionnalité **[!UICONTROL Fusion]** permet de configurer un ensemble de règles pour que la déduplication définisse un champ ou un groupe de champs à fusionner dans un seul enregistrement de données obtenu.

Par exemple, avec un ensemble d’enregistrements en double, vous pouvez choisir de conserver le numéro de téléphone le plus ancien ou le nom le plus récent.

Un cas pratique utilisant cette fonctionnalité est disponible dans [Utiliser la fonctionnalité de fusion de l&#39;activité Déduplication](deduplication-merge.md).

Pour ce faire, procédez comme suit :

1. Dans l’étape de sélection de la **[!UICONTROL méthode de déduplication]**, cliquez sur le lien **[!UICONTROL Paramètres avancés]**.

   ![Étape de la méthode de déduplication avec le lien Paramètres avancés mis en surbrillance](assets/dedup1.png)

1. Sélectionnez l&#39;option **[!UICONTROL Fusionner les enregistrements]** pour activer la fonctionnalité.

   Si vous souhaitez regrouper plusieurs champs de données dans chaque condition de fusion, activez l&#39;option **[!UICONTROL Utiliser plusieurs critères de fusion des enregistrements]**.

   ![Paramètres avancés avec option Fusionner des enregistrements et Utiliser plusieurs critères de fusion d&#39;enregistrements cochée](assets/dedup2.png)

1. Après avoir activé la fonctionnalité, un onglet **[!UICONTROL Fusion]** est ajouté à l&#39;activité **[!UICONTROL Déduplication]**. Il vous permet de définir des groupes de champs à fusionner et leurs règles associées.

   Pour plus d’informations à ce sujet, consultez le cas d’utilisation dédié disponible dans la section [Utiliser la fonctionnalité de fusion de l’activité Déduplication](deduplication-merge.md).

## Paramètres d&#39;entrée {#input-parameters}

* tableName
* schéma

Chacun des événements entrants doit spécifier une cible définie par ces paramètres.

## Paramètres de sortie {#output-parameters}

* tableName
* schéma
* recCount

Ce triplet de valeurs identifie la cible résultant de la déduplication. **[!UICONTROL tableName]** est le nom de la table qui enregistre les identifiants de la cible, **[!UICONTROL schema]** est le schéma de la population (habituellement nms:recipient) et **[!UICONTROL recCount]** est le nombre d’éléments dans la table.

La transition associée au complément possède les mêmes paramètres.
