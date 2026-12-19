---
product: campaign
title: Utiliser des cubes pour créer des rapports sur mes données
description: Découvrez comment utiliser les cubes pour créer des rapports.
feature: Reporting
role: User, Developer
level: Beginner
exl-id: 7dbc66ab-a468-40ff-9db2-b33e4fd27754
TQID: 'https://experienceleague.adobe.com/fVo8tGw-kPgGgB7djOQr8tv5MoRvrPr-MF2bzYYKDgI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1350'
ht-degree: 68%
---
# Utilisation des cubes pour explorer les données{#use-cubes-to-create-reports}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des rapports basés sur un cube, créer une population cible à partir de cellules de rapport et insérer un tableau croisé dynamique afin de pouvoir identifier et sélectionner des données de la base de données.

>[!ENDSHADEBOX]

Utilisez des cubes pour créer des rapports, ainsi que pour identifier et sélectionner des données dans la base de données. Vous pouvez ainsi :

* Créer des rapports basés sur des cubes. [En savoir plus](#explore-the-data-in-a-report).
* Collecter des données de la base et les regrouper dans des listes, par exemple pour identifier et construire les cibles des diffusions. [En savoir plus](#build-a-target-population).
* Insérer un tableau croisé dynamique dans un rapport, au sein duquel vous référencez un cube existant. [En savoir plus](#insert-a-pivot-table-into-a-report).

## Exploration des données dans un rapport {#explore-the-data-in-a-report}

### Étape 1 : création dʼun rapport basé sur un cube {#step-1---create-a-report-based-on-a-cube}

Une fois le [cube paramétré](cube-indicators.md), il peut être utilisé comme modèle pour créer un rapport.

Pour créer un rapport basé sur un cube existant, procédez comme suit :

1. Cliquez sur le bouton **[!UICONTROL Créer]** de l’onglet **[!UICONTROL Rapports]** et sélectionnez le cube que vous venez de créer.

   ![Création d&#39;une page de rapport avec le nouveau modèle de cube Profil client sélectionné et le bouton Créer](assets/new-report-based-on-cube.png)

1. Cliquez sur le bouton **[!UICONTROL Créer]** pour valider : vous accédez alors à la page de configuration et de visualisation du rapport.

   Par défaut, les deux premières dimensions disponibles sont proposées en ligne et en colonne mais aucune valeur n’est affichée dans le tableau. Pour générer le tableau, cliquez sur l’icône principale :

   ![Nouveau rapport Profil client avec les axes Âge et Date de création et l&#39;icône pour afficher le tableau croisé dynamique](assets/cube-report-config.png)

1. Vous pouvez changer les axes de la dimension, les supprimer, ajouter de nouvelles mesures, etc. Pour ce faire, utilisez les icônes appropriées.

   ![Dimension Date de création glissée de l&#39;axe gauche vers l&#39;axe supérieur en regard de l&#39;Âge dans le rapport Nouveau profil client](assets/cube-switch-axis.png)

   Ces opérations sont décrites ci-dessous.

### Étape 2 : sélection des lignes et colonnes {#step-2---select-lines-and-columns}

L&#39;affichage par défaut propose alors les deux premières dimensions du cube (dans notre exemple : l&#39;âge et la ville).

Les boutons **[!UICONTROL Ajouter]** situés sur chacun des axes permettent d&#39;ajouter d&#39;autres dimensions.

![Bouton Ajouter sur l&#39;axe des lignes du rapport Nouveau profil client pour ajouter une dimension](assets/cube-switch.png)

1. Sélectionnez les dimensions à afficher dans les lignes et colonnes du tableau. Pour ce faire, faites glisser et déposez les dimensions disponibles.
1. Sélectionnez la dimension à ajouter dans le tableau, parmi celles disponibles :
   ![Ajoutez une dimension à la boîte de dialogue de colonne répertoriant la ville, le pays, la date du dernier achat et le montant des achats](assets/cube-select-dimension.png)

1. Sélectionnez ensuite les paramètres de cette dimension.

   ![Paramètres Dimension pour la ville : libellé, développer pendant le chargement, trier les données, ordre et nombre de lignes affichées](assets/cube-dimension-param.png)

   Les paramètres disponibles varient selon le type de données de la dimension sélectionnée.

   Par exemple, pour les dates, plusieurs niveaux peuvent être disponibles. Pour plus dʼinformations, consultez la section [Affichage des mesures](customize-cubes.md#display-measures).

   À titre d’exemple, les options suivantes sont disponibles :

   ![Paramètres de dimension de date par niveau, année et mois, y compris le format Long ou Court](assets/cube-config.png)

   Vous pouvez, au choix :

   * Déplier les données au chargement : les valeurs seront alors affichées par défaut à chaque mise à jour du rapport (valeur par défaut : non).
   * Afficher le total en fin de ligne : pour les données affichées en colonne, une options supplémentaire est proposée afin d&#39;afficher le total en fin de ligne : une colonne supplémentaire est alors ajoutée dans le tableau (valeur par défaut : oui).
   * Appliquer un tri : les valeurs de la colonne peuvent être triées par valeur, par libellé, ou selon une mesure (valeur par défaut : par valeur).
   * Afficher les valeurs dans l&#39;ordre ascendant (a-z, 0-9) ou descendant (z-a, 9-0).
   * Modifier le nombre de colonnes à afficher au chargement (par défaut : 200).

1. Cliquez sur **[!UICONTROL Ok]** pour confirmer l&#39;insertion : la dimension est alors ajoutée parmi les dimensions existantes.

   Le bandeau jaune situé au-dessus du tableau indique que vous avez effectué des modifications : cliquez sur le bouton **[!UICONTROL Enregistrer]** si vous souhaitez les sauvegarder.

   ![Ville ajoutée à l&#39;axe des lignes, avec la bannière jaune vous invitant à enregistrer les modifications du rapport](assets/cube-in-report.png)

### Étape 3 : configuration des mesures à afficher {#step-3---configure-the-measures-to-display}

Une fois les lignes et les colonnes définies, sélectionnez les mesures à afficher. Par défaut, une seule mesure s’affiche.

Pour ajouter et configurer des mesures, procédez comme suit :

1. Cliquez sur le bouton **[!UICONTROL Mesures]**.

   ![Bouton Mesures ouvrant la boîte de dialogue Configurer les mesures avec les options Libellé, Formatage et Unité](assets/cube-measure-button.png)

1. Avec le bouton **[!UICONTROL Utiliser une mesure]**, sélectionnez l&#39;une des mesures existantes.

   ![Ajouter une mesure existante à la boîte de dialogue du tableau croisé dynamique répertoriant le français, l&#39;allemand, les hommes et les femmes](assets/cube-add-measure.png)

   Choisissez les informations à afficher et les options de mise en forme. La liste des options disponibles varie selon le type de mesure sélectionné.

   ![Configurer la boîte de dialogue des mesures avec les options de formatage Nombre et Pourcentage et Modifier le bouton de mesure dynamique](assets/cube-measure-options.png)

   Une configuration globale des mesures est également possible à partir de l’icône **[!UICONTROL Modifier la configuration du tableau croisé dynamique]** située dans l’en-tête.

   ![Modifier l&#39;icône de configuration du tableau croisé dynamique dans la barre d&#39;outils du rapport](assets/cube-pivot-table-config.png)

   Vous pouvez notamment choisir d&#39;afficher ou non les libellés des mesures. [En savoir plus](customize-cubes.md#configuring-the-display).

1. Vous pouvez créer des mesures basées sur des mesures existantes. Pour ce faire, cliquez sur **[!UICONTROL Créer une mesure]** et configurez-la.

   ![Création d&#39;une boîte de dialogue de mesure dynamique avec la Combinaison du type de mesure, de l&#39;opérateur et de deux mesures](assets/cube-create-new-measure.png)

   Les types de mesures possibles sont les suivantes :

   * Combinaison de mesures : ce type de mesure permet de construire la nouvelle mesure à partir de mesures existantes.

     Entre ces mesures, les opérateurs disponibles sont : somme, différence, multiplication et taux.

   * Proportion : ce type de mesure vous permet de calculer le nombre d’enregistrements mesurés pour une dimension donnée. Vous pouvez calculer la proportionnalité par rapport à une dimension ou une sous-dimension.
   * Variation : cette mesure permet de calculer la variation des valeurs d&#39;un niveau.
   * Écart type : ce type de mesure vous permet de calculer les écarts dans chaque groupe de cellules par rapport à la moyenne des valeurs. Par exemple, vous pouvez comparer le volume des achats pour tous les segments existants.

   Sitôt créée, la mesure est ajoutée dans le rapport.

   ![Tableau croisé dynamique montrant la nouvelle mesure allemande et anglaise en regard de Hommes et Femmes, par entreprise](assets/cube-display-new-measure.png)

   Celle-ci peut toujours être configurée et modifiée ultérieurement. Pour ce faire, cliquez sur le bouton **[!UICONTROL Mesures]**, puis accédez à l’onglet de la mesure à modifier.

   Cliquez ensuite sur le bouton **[!UICONTROL Modifier la mesure dynamique]** pour accéder au menu des paramètres.

## Construction dʼune population cible {#build-a-target-population}

Les rapports construits à partir des cubes permettent de collecter des données dans le tableau et de les sauvegarder dans une liste.

Pour regrouper une population dans une liste, procédez comme suit :

1. Cliquez sur les cellules contenant les populations à collecter pour les sélectionner, puis cliquez sur l&#39;icône **[!UICONTROL Ajouter au panier]**.

   ![Icône Ajouter au panier dans la barre d’outils du tableau croisé dynamique CLIENTS avec les cellules sélectionnées](assets/cube-add-to-cart.png)

   Effectuez cette opération autant de fois que nécessaire pour collecter différents profils.

1. Cliquez sur le bouton **[!UICONTROL Afficher le panier]** pour en visualiser le contenu avant de réaliser l&#39;export.

   ![Afficher le bouton Panier ouvrant la boîte de dialogue Détails du panier avec les articles du panier et le bouton Exporter](assets/cube-show-cart.png)

1. Utilisez le bouton **[!UICONTROL Exporter]** pour regrouper les éléments du panier dans une liste.

   Saisissez le nom de la liste, puis sélectionnez le type d’export à réaliser.

   ![Boîte de dialogue Exporter le panier 1/2 avec exportation vers une nouvelle liste, un nouveau libellé, un nouveau dossier et un nouveau type d&#39;exportation, et bouton Démarrer](assets/cube-export-report.png)

   Cliquez sur **[!UICONTROL Démarrer]** pour lancer l&#39;export.

1. Une fois l&#39;export terminé, un message vous en confirme la bonne exécution, ainsi que le nombre d&#39;enregistrements traités.

   ![Boîte de dialogue Exporter le panier 2/2 confirmant l’exportation terminée avec le nombre d’enregistrements et les boutons Fermer](assets/cube-export-confirm.png)

   Vous pouvez choisir de conserver le contenu du panier ou de le vider.

   La nouvelle liste est accessible à partir de l’onglet **[!UICONTROL Profils et cibles]**.

   ![Page de listes sous Profils et cibles affichant la nouvelle liste de destinataires GOLD](assets/cube-list-available.png)

## Insertion dʼun tableau croisé dynamique dans un rapport {#insert-a-pivot-table-into-a-report}

Pour créer un tableau et explorer les données d’un cube, procédez comme suit :

1. Créez un nouveau rapport, avec une seule page, et insérez un tableau croisé dynamique.

   ![Éditeur de rapports avec une activité Page et l&#39;option Tableau croisé dynamique du menu de la barre d&#39;outils](assets/cube-insert-in-report.png)

1. Dans l&#39;onglet **[!UICONTROL Données]** de la page, sélectionnez un cube afin d&#39;exploiter les dimensions qu&#39;il contient et afficher les mesures calculées.

   ![Onglet Données du tableau croisé dynamique avec le nouveau cube Profil client sélectionné dans le champ Cube](assets/cube-selected-in-report.png)

   Vous pourrez ainsi construire le rapport à afficher. Pour plus d’informations, consultez la section [Étape 2 - Sélectionner les lignes et les colonnes](#step-2---select-lines-and-columns).
