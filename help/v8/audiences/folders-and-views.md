---
title: Les dossiers et les vues
description: Découvrez comment gérer les dossiers et les vues dans l'explorateur Campaign
feature: Audiences, Profiles, Application Settings
role: User
level: Beginner, Intermediate
exl-id: 762dcacc-4aeb-4990-af01-7f793bd69170
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/JeoAcZo-o2JlrbFAHdwYfOS4Ij-HjZW3x9171G9g5fc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '863'
ht-degree: 73%
---
# Gérer les dossiers et les vues {#folders-and-views}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment appliquer les bonnes pratiques aux dossiers, créer un dossier et transformer un dossier en vue afin d&#39;afficher les données physiquement stockées dans d&#39;autres dossiers du même type.

>[!ENDSHADEBOX]

Les dossiers Campaign sont des nœuds dans l&#39;arborescence de l&#39;explorateur. Selon leur type, ils contiennent certains types de données.

Une vue est un dossier spécifique qui ne contient aucune donnée, mais affiche des données physiquement stockées dans d&#39;autres dossiers du même type. Par exemple, si vous convertissez un dossier diffusion en vue, ce dossier affiche toutes les diffusions. Ces données peuvent ensuite être filtrées.


>[!NOTE]
>
>Pour distinguer les vues des dossiers standard, leur nom s&#39;affiche en bleu clair et non en noir.

Notez que vous pouvez attribuer des autorisations aux dossiers pour restreindre l&#39;accès à certaines données. [En savoir plus](#restrict-access-to-a-folder)

## Bonnes pratiques relatives à l&#39;utilisation des dossiers{#best-practices-folders}

* **Utilisez des dossiers intégrés** pour faciliter l&#39;utilisation, la maintenance et le dépannage de l&#39;application pour toutes les personnes impliquées dans le projet. Évitez de créer des structures de dossiers personnalisées pour les destinataires, les listes, les diffusions, etc. Utilisez plutôt les dossiers standard comme **Administration**, **Profils et cibles**, **Gestion de campagne**.

* **Créez des sous-dossiers** pour, par exemple, enregistrer vos workflows techniques sous le dossier intégré : **[!UICONTROL Administration > Exploitation > Workflows techniques]**, et créez des sous-dossiers par type de workflow.

* **Définissez et appliquez une convention de nommage**, par exemple, vous pouvez nommer les workflows par ordre alphabétique afin qu&#39;ils apparaissent triés dans l&#39;ordre d&#39;exécution, par exemple :

  A1 - import des destinataires, débute à 10h00 ;
  A2 - import de billets, commence à 11:00.

## Créer un dossier{#create-a-folder}

Pour créer un dossier, cliquez avec le bouton droit de la souris sur un dossier existant et utilisez le menu contextuel.

Pour créer le même type de dossier que celui que vous avez sélectionné, choisissez la première option du menu contextuel. Par exemple, dans un dossier Destinataires, sélectionnez **[!UICONTROL Créer un dossier « Destinataires »]**.

![Menu contextuel du dossier Destinataires avec l&#39;option Créer un dossier « Destinataires » mise en surbrillance](assets/create-recipient-folder.png)

Vous pouvez faire un glisser-déposer du nouveau dossier pour organiser l&#39;arborescence de l&#39;explorateur Campaign selon vos besoins.

Pour créer un autre type de dossier, cliquez avec le bouton droit de la souris sur un dossier existant et sélectionnez **[!UICONTROL Ajouter un nouveau dossier]**. Vous pouvez créer tous les types de dossiers, selon les données à stocker.

![Ajout d&#39;un nouveau menu Dossier affichant le sous-menu Base de données avec le type de dossier Listes sélectionné](assets/add-new-folder.png)

>[!CAUTION]
>
>Ces modifications s&#39;appliquent à tous les utilisateurs de Campaign.

## Transformer un dossier en vue{#turn-a-folder-to-a-view}

Une vue est un dossier spécifique qui ne contient aucune donnée, mais affiche des données physiquement stockées dans d&#39;autres dossiers du même type.

Vous pouvez transformer n&#39;importe quel dossier en vue, mais le dossier doit être vide. Toutes les données stockées dans le dossier sont supprimées lorsque vous convertissez le dossier en vue.

>[!IMPORTANT]
>
>Les dossiers prêts à l’emploi ne doivent pas être transformés en vue.


>[!CAUTION]
>
>Une vue affiche les données et permet d&#39;y accéder, même si les données ne sont pas physiquement stockées dans le dossier de vue. Pour avoir accès au contenu, l&#39;opérateur doit disposer des autorisations adéquates dans les dossiers sources, au moins un accès en lecture.
>
>Pour donner accès à une vue sans donner accès à son dossier d&#39;origine, ne donnez pas de droit en lecture sur le nœud parent du dossier source.

Dans l&#39;exemple ci-dessous, nous allons créer un dossier afin de n&#39;afficher que les diffusions US, en fonction de leur nom interne.

1. Créez un dossier de **[!UICONTROL diffusions]** et nommez-le **Diffusions US**.
1. Cliquez avec le bouton droit sur ce dossier et choisissez **[!UICONTROL Propriétés...]**.
1. Dans l’onglet **[!UICONTROL Restriction]**, sélectionnez **[!UICONTROL Ce dossier est une vue]**. Toutes les diffusions de la base de données y seront alors affichées.

   ![Propriétés du dossier des diffusions américaines avec l&#39;option Ce dossier est une vue sélectionnée dans l&#39;onglet Restriction](assets/this-folder-is-a-view.png)

1. Définissez les critères de filtrage à partir du requêteur, dans la section centrale de la fenêtre : seules les diffusions correspondant au filtre sont affichées dans le dossier.

   ![Conditions de filtrage de l&#39;onglet Restriction définissant la vue comme nom interne commençant par US](assets/filter-view.png)

   >[!NOTE]
   >
   >Découvrez comment concevoir des requêtes dans [Filtres avancés](create-filters.md#advanced-filters)


>[!CAUTION]
>
>Lors de la gestion des événements de [messagerie transactionnelle](../send/transactional.md), les dossiers **[!UICONTROL Événements temps réel]** ou **[!UICONTROL Événements batch]** ne doivent pas être définis comme des vues sur les instances d&#39;exécution, car cela pourrait entraîner des problèmes d&#39;autorisation.

## Organiser vos dossiers{#organize-your-folders}

Par défaut, un nouveau dossier est ajouté en haut de la hiérarchie.

Parcourez l&#39;onglet **Sous-dossiers** des propriétés du dossier pour organiser ses sous-dossiers.

Vous pouvez déplacer les dossiers avec les flèches à droite ou sélectionner l&#39;option **[!UICONTROL Trier les sous-dossiers par ordre alphabétique]** pour les trier automatiquement.

![Onglet Sous-dossiers des propriétés du dossier avec la flèche Déplacer vers le bas et l&#39;option de tri alphabétique](assets/sort-folders.png)


## Filtrer les données dans un dossier{#filter-data-in-a-folder}

Pour filtrer les données stockées dans un dossier, accédez aux propriétés du dossier et sélectionnez l&#39;onglet Restriction .

Par exemple, le dossier ci-dessous contiendra uniquement des contacts avec une adresse e-mail et dont l&#39;origine n&#39;est pas marquée comme « Externe » ou est vide.

![L&#39;onglet Restriction des propriétés du dossier Diffusions américaines, filtré sur le nom interne commence par US](assets/add-a-filter-to-a-folder.png)


## Limiter l&#39;accès à un dossier{#restrict-access-to-a-folder}

Utilisez les autorisations sur les dossiers pour organiser et contrôler l’accès aux données de Campaign. En savoir plus sur les autorisations sur les dossiers dans [Accorder et restreindre les autorisations sur les dossiers Campaign](../start/folder-permissions.md).
