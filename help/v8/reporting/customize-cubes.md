---
product: campaign
title: Personnaliser vos cubes
description: Découvrez les bonnes pratiques relatives à l’implémentation des cubes dans Adobe Campaign.
feature: Reporting
role: Developer
level: Beginner
exl-id: 300aedd0-6b5d-4264-bd63-e26a41ab64db
TQID: 'https://experienceleague.adobe.com/-qDOwpBmI9ao2jCcHw4ex8Ft-qyIGnPggcQJuDdUAkQ'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1907'
ht-degree: 72%
---
# Personnaliser vos cubes{#cube-custom}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment regrouper des valeurs avec le compartimentage des données, utiliser des agrégats et définir et personnaliser des mesures dans vos cubes afin de simplifier l’affichage des données et de manipuler d’importants volumes de données.

>[!ENDSHADEBOX]

## Mise en classe des données {#data-binning}

Utilisez le compartimentage des données pour simplifier l’affichage des données en regroupant les valeurs selon des critères. Selon les informations dont vous disposez, vous pouvez définir des tranches d’âge, regrouper des domaines de messagerie, vous limiter à une énumération de valeurs, restreindre explicitement les données à afficher et regrouper toutes les autres données dans une ligne ou une colonne dédiée, etc.

Globalement, trois types de mise en classe sont possibles :

1. En utilisant des plages de valeurs définies manuellement. Par exemple, l’âge, le panier moyen, le nombre de diffusions ouvertes, etc. Pour plus d&#39;informations, consultez la section [Définir chaque classe](#defining-each-bin).
1. Dynamiquement, en fonction des valeurs d&#39;une énumération [&#128279;](../config/enumerations.md) : affichez uniquement les valeurs contenues dans l&#39;énumération, toutes les autres valeurs sont regroupées dans &#39;Autres&#39;. Pour plus d&#39;informations, consultez la section [Gérer dynamiquement les classes](#dynamically-managing-bins).
1. En utilisant des plages de valeurs, toutes les autres étant regroupées. Par exemple, les 18 à 25 ans, les 26 à 59 ans, et les autres. Pour plus d&#39;informations, consultez la section [Créer des plages de valeurs](#creating-value-ranges).

Pour activer la mise en classe, cochez l&#39;option correspondante lors de la création de la dimension.

Boîte de dialogue de création de Dimension ![avec l&#39;option Activer le compatimentage sélectionnée sous Configurer le compatimentage.](assets/cube-class.png)

Vous pouvez créer des classes manuellement ou les lier à une énumération [existante](../config/enumerations.md).

Pour générer automatiquement les classes, Adobe Campaign propose également un assistant : les valeurs peuvent être réparties en N groupes, ou regroupées selon les plus représentées dans la base.

### Définition de chaque classe {#define-each-bin}

Pour créer unitairement chaque classe, sélectionnez l&#39;option **[!UICONTROL Définir chaque classe]** et utilisez le tableau pour créer les différentes classes.

![Paramètres de mise en classe Dimension avec l&#39;option Définir chaque classe sélectionnée et une table de classes vide.](assets/cube-binning.png)

Cliquez sur le bouton **[!UICONTROL Ajouter]** pour créer une nouvelle classe et listez les valeurs qui seront regroupées dans la classe.

![Nouvelle boîte de dialogue bin avec une liste de valeurs, en français et en italien, et le bouton Ajouter pour répertorier d&#39;autres valeurs.](assets/cube-add-new-bin.png)

Dans l&#39;exemple ci-dessous, les langues seront réparties dans trois groupes : Anglais-Allemand-Néerlandais, Français-Italien-Espagnol et Autres.

![Dimension linguistique avec deux classes : français, italien, espagnol et anglais, allemand, néerlandais ; autres valeurs libellées Autres.](assets/cube-add-new-bin-2.png)

Vous pouvez utiliser un masque SQL pour regrouper plusieurs valeurs selon un filtre. Pour cela, cochez l&#39;option **[!UICONTROL Oui]** dans la colonne **[!UICONTROL Utiliser un masque SQL]** et saisissez le filtre SQL à appliquer dans la colonne **[!UICONTROL Valeur ou expression]**.

<!--In the example below, all email domains that start with **yahoo** (yahoo.fr, yahoo.com, yahoo.be, etc.), or with **ymail** (ymail.com, ymail.eu, etc.) will be grouped under the label **YAHOO!**, as well as addresses with the **rocketmail.com** domain.-->

### Gérer les compartiments de manière dynamique {#dynamically-manage-bins}

Les valeurs peuvent être gérées dynamiquement au moyen d’énumérations. Ainsi, seules les valeurs contenues dans l’énumération seront affichées. Lorsque les valeurs de l’énumération changent, le contenu du cube est adapté automatiquement.

Pour créer ce type de mise en classe des valeurs, les étapes sont les suivantes :

1. Créez une nouvelle dimension et activez la mise en classe.
1. Sélectionnez l&#39;option **[!UICONTROL Lier dynamiquement les valeurs à une énumération]** et sélectionnez l&#39;énumération correspondante.

   ![Liez dynamiquement les valeurs à une option d&#39;énumération sélectionnée, avec la liste des énumérations disponibles ouverte.](assets/cube-link-to-enum.png)

   Lorsque les valeurs de l&#39;énumération sont mises à jour, les classes sont automatiquement adaptées, sans aucune action côté utilisateur.

   En savoir plus sur les énumérations dans [Gérer les énumérations](../config/enumerations.md).

### Création de plages de valeurs {#create-value-ranges}

Vous pouvez regrouper les valeurs dans des plages selon l’intervalle souhaité.

Pour définir manuellement les plages, cliquez sur le bouton **[!UICONTROL Ajouter]** et choisissez l’option **[!UICONTROL Définir une plage]** :

Indiquez ensuite les limites inférieures et supérieures et cliquez sur **[!UICONTROL OK]** pour valider.

### Génération automatique de classes {#generate-bins-automatically}

Vous pouvez également générer automatiquement les classes. Pour cela, cliquez sur le lien **[!UICONTROL Générer les classes...]**.

Vous pouvez, au choix :

* **[!UICONTROL Récupérer les valeurs les plus utilisées]**

  Si vous générez 4 compartiments, les 4 valeurs les plus utilisées seront affichées, les autres seront comptabilisées et regroupées sous le libellé « Autres ».

* **[!UICONTROL Générer les compartiments sous forme de plages]**

  Pour le même échantillon, Adobe Campaign crée automatiquement 4 plages de valeurs de même taille pour afficher les valeurs de la base de données.

Dans ce cas, le filtre sélectionné au niveau du schéma des faits est ignoré.

### Énumérations {#enumerations}

Afin d’améliorer la pertinence et la lisibilité des rapports, Adobe Campaign vous permet de créer des énumérations spécifiques pour regrouper différentes valeurs dans une même classe. Ces énumérations, réservées à la mise en classe, sont référencées dans les cubes puis affichées dans les rapports.

Adobe Campaign propose ainsi une énumération sur les domaines qui permet d&#39;afficher la liste des domaines des emails de tous les contacts en base, regroupés par FAI, comme dans l&#39;exemple ci-dessous :

![Rapport Origine du client et domaine de l&#39;e-mail avec les domaines de l&#39;e-mail regroupés par FAI (AOL, Free, Gmail, Microsoft, Yahoo, Autres).](assets/nmx_report_sample.png)

Il est construit selon le modèle suivant :

![Énumération des domaines définie sur Réservée au moment de la mise en classe, avec ses valeurs (AOL, Free, Gmail, Microsoft, Yahoo) et ses alias de domaine.](assets/nmx_enum_domain.png)

Pour créer un rapport utilisant cette énumération, créez un Cube utilisant la dimension **[!UICONTROL Domaine de l&#39;email]**. Choisissez l&#39;option **[!UICONTROL Activer la mise en classe]** puis **[!UICONTROL Lier dynamiquement les valeurs à une énumération]**. Choisissez alors l&#39;énumération **Domaines(domain)** présentée ci-dessus. Toutes les valeurs pour lesquelles aucun alias n&#39;a été défini seront regroupées sous le libellé **Autres**.

Créez ensuite un rapport basé sur ce Cube pour afficher les valeurs.

Il suffira de modifier l&#39;énumération pour mettre à jour le rapport associé. Par exemple, créez la valeur **Adobe** et ajoutez l&#39;alias **adobe.com**, au niveau de l&#39;énumération : le rapport est automatiquement mis à jour avec la valeur Adobe.

![Ajout de l&#39;alias neolane.com à l&#39;énumération Domains, ce qui ajoute une ligne Neolane au rapport.](assets/nmx_add_alias.png)

L’énumération **[!UICONTROL Domaines]** est utilisée pour générer les rapports intégrés affichant la liste des domaines. Pour adapter le contenu de ces rapports, vous pouvez modifier cette liste.

Vous pouvez créer d&#39;autres énumérations réservées à la mise en classe et les utiliser dans d&#39;autres Cubes : toutes les valeurs d&#39;alias seront regroupées dans les classes définies dans le premier onglet de l&#39;énumération.

En savoir plus sur les énumérations dans les [paramètres de l&#39;interface de Campaign](../../v8/config/ui-settings.md).

## Agrégats en cubes {#calculate-and-use-aggregates}

Vous pouvez précalculer les données les plus volumineuses dans des agrégats.

Les agrégats sont utiles lorsque vous manipulez de grands volumes de données. Elles sont mises à jour automatiquement en fonction des paramètres définis dans la zone de workflow dédiée, afin d’intégrer dans les indicateurs les données collectées le plus récemment

Les agrégats sont définis au niveau du cube, dans l&#39;onglet correspondant.

![Onglet Agrégats d&#39;un cube dans l&#39;Explorateur, répertoriant les agrégats de cube avec le bouton Ajouter.](assets/cube-agregate.png)

>[!NOTE]
>
>Le workflow de mise à jour des calculs de l&#39;agrégat peut être paramétré dans l&#39;agrégat lui-même, mais l&#39;agrégat peut également être mis à jour au travers d&#39;un workflow externe dans lequel est référencé le cube correspondant.

Pour créer un nouvel agrégat, les étapes sont les suivantes :

1. Cliquez sur l&#39;onglet **[!UICONTROL Agrégats]** du cube puis sur le bouton **[!UICONTROL Ajouter]**.
1. Saisissez le libellé de l&#39;agrégat, puis ajoutez les dimensions à calculer.
1. Sélectionnez une dimension et un niveau. Répétez l’opération pour chaque dimension et chaque niveau.
1. Cliquez sur l&#39;onglet **[!UICONTROL Workflow]** pour créer le workflow d&#39;agrégation.

   * L&#39;activité **[!UICONTROL Planificateur]** permet de définir la fréquence de mise à jour des calculs. Le planificateur est présenté dans la section [Configuration de l&#39;activité Planificateur](../../automation/workflow/scheduler.md#configuring-scheduler-activity).
   * L&#39;activité **[!UICONTROL Mise à jour d&#39;agrégat]** permet de choisir le mode de mise à jour à appliquer : complète ou partielle.

     Par défaut, une mise à jour complète est exécutée lors de chaque calcul. Pour activer une mise à jour partielle, sélectionnez l’option correspondante et définissez les conditions de mise à jour.

## Définition des mesures {#define-measures}

Les types de mesures sont définis dans l’onglet **[!UICONTROL Mesures]** du cube. Vous pouvez calculer des sommes, des moyennes, des écarts, etc.

Il est possible de créer autant de mesures que nécessaire : vous choisirez ensuite celle que vous souhaitez afficher ou masquer dans le tableau. Pour plus d’informations, consultez [cette section](#displaying-measures).

Pour définir une nouvelle mesure, les étapes sont les suivantes :

1. Cliquez sur le bouton **[!UICONTROL Ajouter]** situé au-dessus de la liste des mesures et sélectionnez le type de mesure et la formule à calculer.

   ![Boîte de dialogue de création de la mesure avec la liste des opérateurs ouverte : Nombre, Somme, Minimum, Maximum, Moyenne et autres.](assets/cube-create-a-measure.png)

1. Au besoin, selon l&#39;opérateur sélectionné, choisissez l&#39;expression sur laquelle porte l&#39;opération.

   Le bouton **[!UICONTROL Sélection avancée]** permet de créer des formules de calcul complexes. Pour plus d&#39;informations, consultez la section [Requête](../../automation/workflow/query.md).

1. Le lien **[!UICONTROL Filtrer les données de la mesure...]** permet de restreindre le champ du calcul et de ne l&#39;appliquer qu&#39;à certaines données de la base.

   ![Conditions de filtrage d&#39;une mesure, avec la liste des opérateurs ouverte sur l&#39;expression BasketMusic.](assets/cube-create-measure-2.png)

1. Saisissez le libellé de la mesure et ajoutez une description, puis cliquez sur **[!UICONTROL Terminer]** pour créer la mesure.

## Personnaliser les mesures {#display-measures}

Vous pouvez paramétrer l&#39;affichage des mesures dans le tableau selon vos besoins. Vous pouvez ainsi choisir :

* la séquence d’affichage des mesures. [En savoir plus](#display-sequence)
* les informations à afficher/masquer dans le rapport. [En savoir plus](#configuring-the-display)
* les mesures à afficher : pourcentage, total, nombre de décimales, etc. [En savoir plus](#changing-the-type-of-measure-displayed)

### Ordre d&#39;affichage {#display-sequence}

Les mesures calculées dans le cube sont configurées à partir du bouton **[!UICONTROL Mesures]**.

Déplacez les lignes pour modifier l’ordre d’affichage. Dans l’exemple suivant, les données de la France sont déplacées en bas de la liste : elles seront alors affichées dans la dernière colonne.

![Configurez la fenêtre de mesures dans laquelle faire glisser la mesure française vers la fin déplace sa colonne en dernier dans le rapport.](assets/cube-in-report-settings.png)

### Configuration de l’affichage {#configuring-the-display}

La configuration des mesures, lignes et colonnes peut être réalisée individuellement pour chaque mesure ou de manière globale. Une icône spécifique vous permet d’accéder à la fenêtre de sélection du mode d’affichage.

* Cliquez sur l’icône **[!UICONTROL Modifier la configuration du tableau croisé dynamique]** pour accéder à la fenêtre de configuration.

  Vous pouvez choisir d&#39;afficher ou non les libellés des mesures ainsi que leur disposition (en ligne ou en colonne).

![Boîte de dialogue de configuration du tableau croisé dynamique avec les options Liste d&#39;orientation (en lignes, en colonnes), Libellés, Alignement et Légende.](assets/cube-pivot-table-config-details.png)

Les options de coloration permet d&#39;identifier visuellement les valeurs les plus importantes afin d&#39;optimiser la lisibilité des informations.

![Configuration du tableau croisé dynamique avec la section Coloration : Activer, Mesure utilisée, Limite inférieure, Limite supérieure et Échelle de couleur.](assets/cube-pivot-table-color.png)

### Modification du type de mesure affichée {#changing-the-type-of-measure-displayed}

Au niveau de chaque mesure, vous pouvez définir lʼunité et le formatage à appliquer.

![Configurez la fenêtre de mesures avec le libellé, le formatage, le nombre de décimales, l&#39;unité et l&#39;emplacement de l&#39;unité pour une mesure.](assets/cube-pivot-table-config-units.png)

## Partage du rapport {#share-a-report}

Une fois le rapport paramétré, vous pouvez choisir de le conserver et de le partager avec d&#39;autres opérateurs.

Pour cela, cliquez sur l&#39;icône **[!UICONTROL Afficher les propriétés du rapport]** et activez l&#39;option **[!UICONTROL Partager ce rapport]**.

![Boîte de dialogue Propriétés du rapport avec l&#39;option Partager le rapport définie sur Oui, plus les champs Catégorie et Pertinence.](assets/cube_share_option.png)

Indiquez la catégorie à laquelle appartient le rapport ainsi que sa pertinence. <!--For more on this, refer in [this page](../../reporting/using/configuring-access-to-the-report.md#report-display-context) to the **Display sequence** and **Defining the filtering options** sections.-->

Pour valider ces modifications, vous devez enregistrer le rapport.

## Création de filtres {#create-filters}

Vous pouvez créer des filtres afin de n&#39;afficher qu&#39;une partie des données.

Pour cela :

1. Cliquez sur l&#39;icône **[!UICONTROL Ajouter un filtre]**.

   ![Barre d&#39;outils de rapports avec l&#39;icône Ajouter un filtre mise en surbrillance au-dessus du tableau croisé dynamique Clients par entreprise.](assets/cube_add_filter.png)

1. Sélectionnez la dimension sur laquelle porte le filtrage.

1. Sélectionnez le type de filtre à appliquer et indiquez sa précision.

   ![Ajoutez une boîte de dialogue de filtrage avec des cases à cocher pour sélectionner les plages de valeurs à conserver, telles que les plages d&#39;âge.](assets/cube_ceate_filter.png)

1. Une fois créé, le filtre apparaît au-dessus du rapport.

   Cliquez sur le filtre pour l&#39;éditer. Cliquez sur la croix pour supprimer le filtre.

   Vous pouvez combiner autant de filtres que nécessaire : ils seront tous affichés dans cette zone.

   ![Zone de filtrage au-dessus du rapport affichant trois filtres combinés : Ville, Entreprise et Âge.](assets/cube_multiple_filters.png)

Chaque fois qu&#39;un filtre est modifié (ajouté, supprimé, modifié), le rapport doit être recalculé.

Un filtre peut également être créé à partir d&#39;une sélection. Pour cela, choisissez la ou les cellules, lignes et colonnes sources et cliquez sur l&#39;icône **[!UICONTROL Ajouter un filtre]**.

Pour sélectionner une ligne, une colonne ou une cellule, cliquez dessus avec le bouton gauche de la souris. Pour désélectionner, cliquez à nouveau.

![mes CLIENTS signalent avec la ligne LONDRES sélectionnée et le filtre sur l&#39;icône de sélection mis en surbrillance.](assets/cube_create_filter_from_selection.png)

Le filtre est automatiquement appliqué et ajouté dans la zone des filtres, au-dessus du rapport.

![Rapport filtré sur Londres, avec le filtre Ville = Londres affiché dans la zone de filtrage au-dessus du rapport.](assets/cube_create_filter_display.png)
