---
product: campaign
title: Partage
description: En savoir plus sur l'activité de workflow de partage
feature: Workflows, Targeting Activity
version: Campaign v8, Campaign Classic v7
exl-id: bf4935dd-87dc-4c5c-becf-8c4df61805fd
TQID: 'https://experienceleague.adobe.com/7o7AJlawbIiB5vlhG8BQPo-abI6XD6ufMYw-CF1m0QM'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2377'
ht-degree: 82%
---
# Partage{#split}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des sous-ensembles, limiter le nombre d&#39;enregistrements des sous-ensembles par échantillonnage aléatoire, regroupement de données ou, avec le module complémentaire Marketing distribué, distribution de données, et générer un complémentaire afin que vous puissiez utiliser la population restante.

>[!ENDSHADEBOX]

Une activité de type **Partage** permet de partager une cible en plusieurs sous-ensembles. La cible est construite avec tous les résultats reçus : toutes les activités antérieures doivent donc être terminées pour que cette activité soit exécutée.

Cette activité ne fait pas l&#39;union des populations entrantes. Si plusieurs transitions arrivent sur une activité de partage, il est recommandé d’insérer une activité **[!UICONTROL Union]** avant.

>[!NOTE]
>
>Les opérations de partage ne peuvent pas être effectuées pour les tables qui ont des sources différentes. Pour ce faire, vous devez ajouter une activité **Enrichissement** avant l’activité **Partage**.

* Pour un exemple d&#39;utilisation de l&#39;activité de partage, consultez la section [Création de sous-ensembles à l&#39;aide de l&#39;activité Partage](targeting-workflows.md#create-subsets-using-the-split-activity).
* Un exemple illustrant comment utiliser l&#39;activité Partage pour segmenter la cible en différentes populations à l&#39;aide de conditions de filtrage est décrit dans le [workflow de diffusion cross-canal](cross-channel-delivery-workflow.md).
* Un exemple montrant comment utiliser une variable d&#39;instance dans une activité Partage est disponible dans [les scripts et modèles JavaScript](javascript-scripts-and-templates.md).

Pour paramétrer cette activité, vous devez définir le contenu et le libellé des sous-ensembles souhaités dans l&#39;onglet **[!UICONTROL Sous-ensembles]**, puis choisir la dimension de ciblage dans l&#39;onglet **[!UICONTROL Général]**.

## Création de sous-ensembles {#create-subsets}

Pour créer un sous-ensemble :

1. Cliquez sur le libellé dans le champ correspondant et sélectionnez le filtre à appliquer.
1. Pour filtrer la population entrante, sélectionnez l&#39;option **[!UICONTROL Ajouter une condition de filtrage]** et cliquez sur le lien **[!UICONTROL Editer...]**.

   Sélectionnez le type de filtre à appliquer aux données pour qu&#39;elles soient incluses dans cet ensemble.

   Le mode de fonctionnement est le même que pour une activité de type **Requête**.

   >[!NOTE]
   >
   >Vous pouvez filtrer les données contenues dans deux bases externes (FDA) maximum.

1. Définissez éventuellement un nombre maximum d&#39;enregistrements à extraire de la cible pour créer le sous-ensemble. Pour cela, cochez l’option **[!UICONTROL Limiter les enregistrements sélectionnés]** et cliquez sur le lien **[!UICONTROL Éditer...]**.

   Un assistant vous permet de choisir le mode de sélection des enregistrements de ce sous-ensemble. [En savoir plus](#limit-the-number-of-subset-records).

   ![Onglet Sous-ensembles avec Sous-ensemble 1, Limiter les enregistrements sélectionnés et le lien Modifier qui ouvre l&#39;assistant de limitation](assets/s_user_segmentation_partage4.png)

1. Si vous le souhaitez, **ajoutez d&#39;autres sous-ensembles** en utilisant le bouton **[!UICONTROL Ajouter]**.

   ![Onglet Sous-ensembles avec le bouton Ajouter et les onglets Sous-ensemble 1, Sous-ensemble 2 et Sous-ensemble 3 en bas](assets/s_user_segmentation_partage_add.png)

   >[!NOTE]
   >
   >Si l’option **[!UICONTROL Permettre le recouvrement des populations de sortie]** n’est pas cochée, les sous-ensembles sont créés dans l’ordre des onglets. Utilisez les flèches dans la section supérieure droite de cette fenêtre pour les déplacer. Par exemple, si le premier sous-ensemble récupère 70 % de la population initiale, le sous-ensemble ajouté suivant n’appliquera ses critères de sélection qu’aux 30 % restants, etc.

   Pour chaque sous-ensemble créé, une transition sortante sera ajoutée à l&#39;activité de partage.

   ![Diviser l&#39;activité avec une transition sortante par sous-ensemble : sous-ensemble 1, sous-ensemble 2 et sous-ensemble 3](assets/s_user_segmentation_partage_add2.png)

   Vous pouvez choisir de ne générer qu&#39;une seule transition sortante (et identifier les ensembles par exemple au travers du code segment) : pour cela, sélectionnez l&#39;option **[!UICONTROL Générer tous les sous-ensembles dans la même table]** dans l&#39;onglet **[!UICONTROL Général]**.

   S’il est renseigné, le code segment de chaque sous-ensemble est automatiquement stocké dans une colonne additionnelle. Cette colonne sera accessible dans les champs de personnalisation au niveau de la diffusion.

## Limiter le nombre d&#39;enregistrements des sous-ensembles {#limit-the-number-of-subset-records}

Si vous ne souhaitez pas utiliser l&#39;ensemble de la population d&#39;un sous-ensemble, vous avez la possibilité d&#39;en limiter le nombre d&#39;enregistrements.

1. Dans la fenêtre d&#39;édition du sous-ensemble, cochez l&#39;option **[!UICONTROL Limiter les enregistrements sélectionnés]** et cliquez sur le lien **[!UICONTROL Editer...]**.
1. Sélectionnez le type de limitation de votre choix :

   * **[!UICONTROL Activer le tirage aléatoire]** : cette option applique un tirage aléatoire aux enregistrements. Le tirage aléatoire appliqué dépend du moteur de base de données.
   * **[!UICONTROL Conserver les premiers suite à un tri]** : cette option permet de définir une limitation suivant un ou plusieurs ordres de tri. Si vous choisissez le champ **[!UICONTROL Age]** comme critère de tri, et que vous définissez ensuite une limite de 100, seuls les 100 destinataires les moins âgés seront conservés.
   * **[!UICONTROL Conserver les premiers suite à un tri (critères, aléatoire)]** : cette option regroupe les deux options précédentes. Elle permet de définir une limitation suivant un ou plusieurs ordres de tri puis d’appliquer une sélection aléatoire sur les premiers enregistrements dans le cas où certains enregistrements ont des valeurs égales pour les critères choisis.

     Par exemple, si vous choisissez le champ **[!UICONTROL Age]** comme critère de tri, et que vous définissez ensuite une limite de 100, mais que les 2000 destinataires les plus jeunes en base ont tous 18 ans, alors 100 destinataires seront sélectionnés aléatoirement parmi ces 2000.

   ![Type d&#39;étape de l&#39;assistant de limitation : échantillonnage aléatoire, premiers enregistrements après tri ou premiers enregistrements après tri (critères, aléatoire)](assets/s_user_segmentation_partage_wz1.png)

1. Si vous choisissez de définir des critères de tri, une étape supplémentaire vous permet de définir les colonnes et l&#39;ordre de tri.

   ![Étape de l&#39;assistant de tri avec ciblage et filtrage des dimensions et tri des colonnes Date de création et Société, décroissant](assets/s_user_segmentation_partage_wz1.1.png)

1. Choisissez ensuite la méthode de limitation des données.

   ![Étape de l&#39;assistant Limites avec Taille (en %) sélectionnée et définie sur 10,00, plus les autres options de limitation des données](assets/s_user_segmentation_partage_wz2.png)

   Vous avez le choix entre les différentes méthodes suivantes :

   * **[!UICONTROL Taille (en %)]** : un pourcentage d’enregistrements. Par exemple, le paramétrage ci-dessus extraira 10 % de la population totale.

     Le pourcentage porte sur la population initiale, non sur le résultat de l&#39;activité.

   * **[!UICONTROL Taille (en % du segment)]** : un pourcentage d&#39;enregistrements portant uniquement sur le sous-ensemble et non sur la population initiale.
   * **[!UICONTROL Taille maximale]** : un nombre maximum d&#39;enregistrements.
   * **[!UICONTROL Par groupement de données]** : vous pouvez effectuer une limitation du nombre d&#39;enregistrements en fonction des valeurs d&#39;un champ précis de la population entrante. [En savoir plus](#limit-the-number-of-subset-records-by-data-grouping).
   * **[!UICONTROL Par groupement de données (%)]** : vous pouvez effectuer une limitation du nombre d&#39;enregistrements en fonction des valeurs d&#39;un champ précis de la population entrante, sous la forme d&#39;un pourcentage. [En savoir plus](#limit-the-number-of-subset-records-by-data-grouping).
   * **[!UICONTROL Par répartition de données]** : si vos champs de groupement comportent un trop grand nombre de valeurs ou que vous souhaitez éviter de ressaisir les valeurs à chaque nouvelle activité de partage, Adobe Campaign vous offre la possibilité d&#39;effectuer une limitation **[!UICONTROL Par répartition de données]** (module optionnel Distributed Marketing). [En savoir plus](#limit-the-number-of-subset-records-per-data-distribution).

1. Cliquez sur le bouton **[!UICONTROL Terminer]** pour approuver les critères de sélection des enregistrements. Le paramétrage défini est alors affiché dans la fenêtre centrale de l’éditeur.

## Limiter le nombre d&#39;enregistrements des sous-ensembles par groupement de données {#limit-the-number-of-subset-records-by-data-grouping}

Il est possible de limiter le nombre d’enregistrements par groupement de données. Cette limitation peut être effectuée à l’aide d’une valeur fixe ou d’un pourcentage.

Par exemple, si vous choisissez le champ **[!UICONTROL Langue]** comme champ de groupement, vous pourrez définir une limite d&#39;enregistrements pour chaque langue.

1. Lors de la sélection des valeurs de limitation de données, sélectionnez **[!UICONTROL Par groupement de données]** ou **[!UICONTROL Par groupement de données (en %)]** et cliquez sur **[!UICONTROL Suivant]**.

   ![Étape de l&#39;assistant Limites avec l&#39;option Par regroupement de données sélectionnée et une invite pour cliquer sur Suivant afin de saisir les informations supplémentaires](assets/s_user_segmentation_partage_wz3.png)

1. Sélectionnez ensuite le ou les champs de groupement (par exemple, le champ **[!UICONTROL Langue]**) et cliquez sur le bouton **[!UICONTROL Suivant]**.

   ![Étape de l&#39;assistant de regroupement des données répertoriant le champ Langue comme expression de regroupement](assets/s_user_segmentation_partage_wz4.png)

1. Définissez enfin les valeurs de limitation des groupements de données (à l&#39;aide de valeurs fixes ou de pourcentages selon la méthode de groupement sélectionnée auparavant). Pour définir la même limite pour toutes les valeurs, par exemple si vous souhaitez limiter à 10 le nombre d&#39;enregistrements pour chaque langue, sélectionnez l&#39;option **[!UICONTROL Tous les groupements de données ont la même taille]**. Pour définir une limite différente pour chaque valeur, sélectionnez l&#39;option **[!UICONTROL Limitations par valeur de groupement]**. Vous pourrez choisir une limite différente pour l&#39;anglais, le français, etc.

   ![Étape de regroupement des données avec Tous les regroupements de données ont la même taille sélectionnée et une valeur de 8](assets/s_user_segmentation_partage_wz5.png)

1. Cliquez sur **[!UICONTROL Terminer]** pour valider la limitation et revenir à l&#39;édition de l&#39;activité de partage.

## Limiter le nombre d&#39;enregistrements des sous-ensembles par répartition de données {#limit-the-number-of-subset-records-per-data-distribution}

Si vos champs de groupement contiennent un trop grand nombre de valeurs ou si vous souhaitez éviter de réinitialiser les valeurs pour chaque nouvelle activité de partage, Adobe Campaign vous permet de créer une limite par répartition de données. Lors de la sélection de la section [valeurs de limitation des données](#create-subsets), choisissez l&#39;option **[!UICONTROL Par répartition de données]** et sélectionnez un modèle dans le menu déroulant. La création d&#39;un modèle de répartition de données est illustrée ci-dessous.

Pour obtenir un exemple de l&#39;activité **[!UICONTROL Validation en local]** avec un modèle de distribution, consultez la section [Utiliser l&#39;activité Validation en local](local-approval-activity.md).

![Étape de l’assistant Limites avec l’option Par répartition de données sélectionnée et la répartition du modèle appliquée aux destinataires](assets/s_user_segmentation_partage_wz6.png)

>[!CAUTION]
>
>Cette fonctionnalité n&#39;est disponible qu&#39;avec le [composant additionnel Marketing distribué](../distributed-marketing/about-distributed-marketing.md). Veuillez vérifier votre contrat de licence.

Le modèle de répartition de données permet de limiter le nombre d’enregistrements à partir d’une liste de valeurs de groupement. Pour créer un modèle de répartition des données, les étapes sont les suivantes :

1. Pour créer le modèle de répartition de données, positionnez-vous sur le noeud **[!UICONTROL Ressources > Gestion de campagne > Répartition de données]**, et cliquez sur le bouton **[!UICONTROL Nouveau]**.

   ![Arborescence de l&#39;Explorateur avec le nœud Distribution de données sous Gestion des ressources et des campagnes, et le bouton Nouveau](assets/local_validation_data_distribution_1.png)

1. L&#39;onglet **[!UICONTROL Général]** permet de renseigner le libellé ainsi que le contexte d&#39;exécution de la répartition (dimension de ciblage, champ de répartition).

   ![Onglet Général de la distribution de données avec dimension de ciblage, champ de distribution, type de distribution et stockage des validations](assets/local_validation_data_distribution_2.png)

   Les champs à renseigner sont les suivants :

   * **[!UICONTROL Libellé]** : libellé du modèle de répartition.
   * **[!UICONTROL Dimension de ciblage]** : renseignez la dimension de ciblage sur laquelle la répartition de données sera appliquée, par exemple **[!UICONTROL Destinataire]**. Ce schéma doit toujours être compatible avec les données utilisées dans le workflow de ciblage.
   * **[!UICONTROL Champ de répartition]** : choisissez un champ depuis la dimension de ciblage. Par exemple, si vous sélectionnez le champ **[!UICONTROL Domaine de l&#39;email]**, la liste de destinataires sera répartie par domaine.
   * **[!UICONTROL Type de répartition]** : sélectionnez la manière dont sera exprimée la valeur de limitation de la cible dans l&#39;onglet **[!UICONTROL Distribution]** : **[!UICONTROL Pourcentage]** ou **[!UICONTROL Fixe]**.
   * **[!UICONTROL Stockage des validations]** : si vous utilisez une activité [Validation en local](local-approval.md) dans votre workflow de ciblage, indiquez le schéma dans lequel seront stockés les résultats de validation. Vous devez spécifier un schéma de stockage pour chaque schéma de ciblage. Si vous utilisez le schéma de ciblage **[!UICONTROL Destinataires]**, saisissez le schéma de stockage par défaut **[!UICONTROL Validation en local d&#39;un destinataire]**.

     Il n&#39;est pas nécessaire de renseigner le champ **[!UICONTROL Stockage des validations]** dans le cas d&#39;une simple limitation par groupement de données, sans validation en local.

1. Si vous utilisez une activité [Validation en local](local-approval.md), renseignez ensuite les **[!UICONTROL Paramètres avancés]** du modèle de distribution :

   ![Paramètres avancés avec les paramètres Approuver les messages ciblés, Libellé de diffusion, Champ de regroupement et Interface web](assets/local_validation_data_distribution_3.png)

   Les champs à renseigner sont les suivants :

   * **[!UICONTROL Approuver les messages ciblés]** : cochez cette option si vous souhaitez que toutes les personnes destinataires soient présélectionnées dans la liste de destinataires à valider. Si cette option n’est pas cochée, aucune personne destinataire n’est présélectionnée.

     >[!NOTE]
     >
     >Cette option est cochée par défaut.

     ![Liste de notification d&#39;approbation des destinataires à approuver, chacun avec une case cochée en rouge](assets/local_validation_notification.png)

   * **[!UICONTROL Libellé de la diffusion]** : permet de définir une expression pour afficher le libellé de la diffusion dans la notification de retour. L’expression par défaut renseigne le libellé standard de la diffusion (compute string). Vous pouvez modifier cette expression.

     ![Notification de retour de diffusion avec la ligne de diffusion, qui affiche le libellé de la diffusion, surligné en rouge](assets/local_validation_notification_3.png)

   * **[!UICONTROL Champ de groupement]** : ce champ permet de définir le groupement utilisé pour l&#39;affichage des destinataires dans les notifications de validation et de retour.

     ![Liste de validation dans laquelle les destinataires sont regroupés sous les en-têtes Masculin et Féminin surlignés en rouge](assets/local_validation_notification_4.png)

   * **[!UICONTROL Interface web]** : permet d’associer une application web à la liste des destinataires. Dans la notification de validation et de retour, chaque personne destinataire sera cliquable et associée à l’application web sélectionnée. Le champ **[!UICONTROL Paramètres]** (par exemple, **[!UICONTROL recipientId]**) permet de renseigner le paramètre additionnel qui sera utilisé dans l&#39;URL de l&#39;application web.

1. L&#39;onglet **[!UICONTROL Répartition]** permet de définir la liste des valeurs de répartition.

   ![Onglet Répartition répertoriant les valeurs des champs de distribution avec leur pourcentage, libellé et groupe ou opérateur](assets/local_validation_data_distribution_4.png)

   * **[!UICONTROL Valeur]** : saisissez les valeurs de répartition.
   * **[!UICONTROL Pourcentage/Fixe]** : renseignez la limite d&#39;enregistrements (fixe ou en pourcentage) associée à chaque valeur.

     Cette colonne est définie par le champ **[!UICONTROL Type de répartition]** de l&#39;onglet **[!UICONTROL Général]**.

   * **[!UICONTROL Libellé]** : saisissez le libellé associé à chaque valeur.
   * **[!UICONTROL Groupe ou opérateur]** : si vous utilisez une activité [Validation en local](local-approval.md), sélectionnez l&#39;opérateur ou le groupe d&#39;opérateurs affecté à chaque valeur de distribution.

     Il n&#39;est pas nécessaire de renseigner le champ **[!UICONTROL Groupe ou opérateur]** dans le cas d&#39;une simple limitation par groupement de données, sans validation en local.

     >[!CAUTION]
     >
     >Vérifiez que les opérateurs disposent de l&#39;autorisation nécessaire.

## Paramètres de filtrage {#filtering-parameters}

Cliquez sur l’onglet **[!UICONTROL Général]** pour saisir le libellé de l’activité. Sélectionnez la cible et les dimensions de filtre pour ce partage. Si nécessaire, vous pouvez modifier ces dimensions pour un sous-ensemble donné.

![Onglet Général de l&#39;activité Partage avec les dimensions de ciblage et de filtrage et l&#39;option Générer le complémentaire cochée](assets/s_user_segmentation_partage_general.png)

Cochez l’option **[!UICONTROL Générer le complément]** si vous souhaitez exploiter la population restante. Le complément est la cible entrante, moins l’union des sous-ensembles. Une seconde transition sortante sera alors ajoutée à l’activité, comme suit :

![Partager l&#39;activité avec les transitions sortantes Sous-ensemble 1, Sous-ensemble 2, Sous-ensemble 3 et une transition complémentaire supplémentaire](assets/s_user_segmentation_partage_compl.png)

Pour que cette option fonctionne correctement, les données en entrée doivent posséder une clé primaire.

Par exemple si les données sont lues directement depuis une base de données externe telle que Netezza (qui ne supporte pas la notion d&#39;index) via une activité de **[!UICONTROL Chargement (SGBD)]**, le complémentaire généré par l&#39;activité de **[!UICONTROL Partage]** sera incorrect.

Pour éviter cela, vous pouvez placer une activité d&#39;**[!UICONTROL Enrichissement]** juste avant l&#39;activité de **[!UICONTROL Partage]**. Dans l&#39;activité d&#39;**[!UICONTROL Enrichissement]**, cochez l&#39;option **[!UICONTROL Conserver toutes les données additionnelles de l&#39;ensemble principal]** et indiquez en données additionnelles les colonnes que vous souhaitez utiliser pour configurer les filtres de l&#39;activité de **[!UICONTROL Partage]**. Les données de la transition entrante de l&#39;activité de **[!UICONTROL Partage]** sont alors stockées dans une table temporaire en local sur le serveur Adobe Campaign et le complémentaire peut être généré correctement.

L’option **[!UICONTROL Permettre le recouvrement des populations de sortie]** permet de gérer les populations qui appartiennent à plusieurs sous-ensembles :

* Lorsque la case est décochée, l’activité de partage assure qu’une personne destinataire ne sera pas présente dans plusieurs transitions en sortie, même si elle vérifie les critères de plusieurs sous-ensembles. Il sera dans la cible du premier onglet dont les critères sont vérifiés.
* Lorsque la case est cochée, les destinataires peuvent être trouvés dans plusieurs sous-ensembles s’ils répondent aux critères de filtrage. Adobe Campaign recommande d’utiliser des critères exclusifs.

## Paramètres d&#39;entrée {#input-parameters}

* tableName
* schéma

Chacun des événements entrants doit spécifier une cible définie par ces paramètres.

## Paramètres de sortie {#output-parameters}

* tableName
* schéma
* recCount

Ce triplet de valeurs identifie la cible résultant de l&#39;exclusion. **[!UICONTROL tableName]** est le nom de la table qui enregistre les identifiants de la cible, **[!UICONTROL schema]** est le schéma de la population (généralement nms:recipient) et **[!UICONTROL recCount]** est le nombre d’éléments dans la table.

La transition associée au complément possède les mêmes paramètres.
