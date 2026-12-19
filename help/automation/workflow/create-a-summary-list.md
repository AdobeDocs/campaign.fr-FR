---
product: campaign
title: Créer une liste récapitulative
description: Créer une liste récapitulative
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 86dee66a-357a-4927-916e-51cde6c006d5
TQID: 'https://experienceleague.adobe.com/-pe9wOpEgZGYZg-mC5EBSQ6sH-pxsLC1HvUEnVxVBPM'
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
source-wordcount: '1374'
ht-degree: 76%
---
# Créer une liste récapitulative{#creating-a-summary-list}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment charger un fichier, enrichir les données par un lien vers une table de référence, mettre à jour la base de données après une réconciliation et créer une liste récapitulative afin de pouvoir créer une vue globale des données enrichies.

>[!ENDSHADEBOX]

Ce cas d’utilisation détaille la création d’un workflow permettant, à partir d’une collecte de fichiers et suite à plusieurs enrichissements, de créer une liste récapitulative. L’exemple est basé sur une liste de contacts ayant effectué des achats dans un magasin.

![Diagramme de workflow : collecteur de fichiers, chargement de données (fichier), enrichissement, mise à jour de données, enrichissement 2, mise à jour de liste et une attente.](assets/uc2_enrich_overview.png)

La structure de données suivante est utilisée :

![Structure des données : tables Achats et Contact liées, et une table Magasins distincte avec refStoreName et zipCodeRef.](assets/uc2_enrich_data.png)

Son objectif est le suivant :

* Utiliser les différentes options de l’activité d’enrichissement
* Mettre à jour des données en base suite à une réconciliation
* Créer une &quot;vue&quot; globale des données enrichies

Pour créer une liste récapitulative, vous devez procéder comme suit :

1. Collecter et charger un fichier &quot;Achats&quot; dans la table de travail du workflow
1. Enrichir les données importées en créant un lien vers une table de référence
1. Mettre à jour la table &quot;Achats&quot; avec les données enrichies
1. Enrichir les données &quot;Contacts&quot; avec un calcul d&#39;agrégat venant de la table &quot;Achats&quot;
1. Créer une liste récapitulative

## Étape 1 : Charger le fichier et réconcilier les données importées {#step-1--loading-the-file-and-reconciling-the-imported-data}

Les données à charger sont des données &quot;Achats&quot; de la forme suivante :

```
Product Name;Product price;Store
Computer;2000;London 3
Tablet;600;Cambridge
Computer;2000;London 5
Computer;2000;London 8
Tablet;600;Cambridge
Phone;500;London 5
```

Ces données sont contenues dans un fichier texte : &quot;Achats.txt&quot;.

1. Positionnez les activités **Collecteur de fichiers** et **Chargement(fichier)** dans le workflow.

   Le **Collecteur de fichiers** permet de collecter et d&#39;envoyer des fichiers sur le serveur Adobe Campaign.

   L&#39;activité **Chargement(fichier)** permet d&#39;alimenter la table de travail du workflow avec les données collectées. Pour plus d&#39;informations sur cette activité, consultez la section [Chargement (fichier)](data-loading-file.md).

1. Configurez l&#39;activité **Collecteur de fichiers** pour collecter des fichiers de type texte (&#42;.txt) du répertoire sélectionné.

   ![Activité du collecteur de fichiers : onglet Répertoire avec le filtre *.txt et l&#39;option Traiter l&#39;inexistence des fichiers cochée.](assets/uc2_enrich_collecteur.png)

   L’activité **Collecteur de fichiers** permet de gérer l’absence de fichier dans le répertoire source. Pour cela, cochez l’option **[!UICONTROL Traiter l’absence de fichier]**. Dans ce workflow, une activité **Attente** a été ajoutée pour essayer une autre collection de fichiers si elle est absente du répertoire au moment de la collecte.

1. Paramétrez l&#39;activité **Chargement (fichier)** en vous basant sur un fichier exemple ayant le même format que les données à importer.

   ![Activité de chargement (fichier) de données avec Purchases.txt comme exemple de fichier et un aperçu de productName, productPrice, storeName.](assets/uc2_enrich_chargement1.png)

   Cliquez sur le lien **[!UICONTROL Cliquez ici pour changer le format du fichier...]**, afin de renommer les colonnes avec les libellés et les noms internes de la table &quot;Achats&quot;.

   ![Fenêtre de format de fichier avec les colonnes productName, productPrice et storeName, le séparateur point-virgule et la première ligne comme en-tête.](assets/uc2_enrich_chargement2.png)

Une fois les données importées, l&#39;enrichissement est effectué en créant un lien vers une table de référence correspondant au schéma &quot;Magasins&quot;.

Positionnez l’activité d’enrichissement, puis configurez-la comme suit :

1. Sélectionnez l&#39;ensemble principal qui est constitué des données venant de l&#39;activité **Chargement (fichier)**.

   ![Activité d’enrichissement avec chargement de données (fichier) comme jeu de Principal, plus les liens Ajouter des données et Modifier des données supplémentaires.](assets/uc2_enrich_enrich1.png)

1. Cliquez sur **[!UICONTROL Ajouter des données]** puis sélectionnez l&#39;option **[!UICONTROL Un lien]**.

   ![Sélectionnez le type de données à ajouter à la fenêtre avec l&#39;option A link sélectionnée.](assets/uc2_enrich_enrich2.png)

1. Sélectionnez l&#39;option **[!UICONTROL Définir une collection]**.
1. Sélectionnez le schéma &quot;Magasins&quot; comme schéma cible.

   ![Définition du lien : définissez une collection sélectionnée comme type de lien, avec le schéma Magasins comme schéma cible.](assets/uc2_enrich_enrich3.png)

Pour plus d&#39;informations sur les différents types de liens, voir la section [Enrichir/Modifier des données](targeting-workflows.md#enrich-and-modify-data).

Dans la fenêtre suivante, vous devez créer une condition de jointure en sélectionnant le champ source (dans l&#39;ensemble principal) et le champ cible (appartenant au schéma &quot;Magasins&quot;) afin de créer une réconciliation entre les données.

![Conditions de jointure de la définition de lien correspondant au champ source storeName et au champ cible refStoreName.](assets/uc2_enrich_enrich4.png)

Suite à la création du lien, nous allons ajouter une colonne supplémentaire à la table de travail du workflow provenant du schéma &quot;Magasins&quot; : le champ &quot;ZipCode Reference&quot;.

1. Ouvrez l’activité d’enrichissement.
1. Cliquez sur **[!UICONTROL Editer les données additionnelles.]**
1. Ajoutez le champ &quot;Zip Code Reference&quot; dans les **[!UICONTROL Colonnes de sortie]**.

![Champ Référence du code postal à partir du lien Magasins ajouté aux colonnes Sortie de l’enrichissement.](assets/uc2_enrich_enrich5.png)

Les données de la table de travail du workflow après cet enrichissement sont les suivantes :

![Données de la table de travail après l&#39;enrichissement, avec la colonne Référence du code postal en regard de productName, productPrice et storeName.](assets/uc2_enrich_population1.png)

## Étape 2 : Écrire des données enrichies dans la table &#39;Achats&#39; {#step-2--writing-enriched-data-to-the--purchases--table}

Cette étape décrit comment écrire les données importées et enrichies dans la table « Achats ». Pour ce faire, nous devons utiliser une activité **Mettre à jour des données**.

Une réconciliation entre les données de la table de travail du workflow et la dimension de ciblage **Achats** doit être effectuée avant la mise à jour des données dans la table **Achats**.

1. Cliquez sur l’onglet **[!UICONTROL Réconciliation]** de l’activité d’enrichissement.
1. Sélectionnez la dimension de ciblage, dans notre cas le schéma &quot;Achats&quot;.
1. Sélectionnez une &quot;expression source&quot; pour les données de la table du workflow (ici le champ &quot;NomMag&quot;).
1. Sélectionnez une &quot;expression destination&quot; pour les données de la table &quot;Achats&quot; (ici le champ &quot;NomMag&quot;).
1. Cochez l’option **[!UICONTROL Conserver les données non réconciliées de la table de travail]**.

![Onglet Réconciliation avec la dimension de ciblage Achats et storeName correspondant à @storeName.](assets/uc2_enrich_reconciliation.png)

Dans l&#39;activité **Mise à jour de données**, la configuration suivante est nécessaire :

1. Sélectionnez l&#39;option **[!UICONTROL Ajouter ou mettre à jour]** dans le champ **[!UICONTROL Type d&#39;opération]** afin de ne pas créer de nouveaux enregistrements à chaque collecte du fichier.
1. Sélectionnez la valeur **[!UICONTROL En utilisant directement la dimension de ciblage]** pour l&#39;option **[!UICONTROL Identification des enregistrements]**.
1. Sélectionnez le schéma &quot;Achats&quot; comme **[!UICONTROL Type de document]**.
1. Indiquez la liste des champs à mettre à jour. La colonne **[!UICONTROL Destination]** permet de définir les champs du schéma « Achats ». La colonne **[!UICONTROL Expression]** permet de sélectionner les champs de la table de travail pour effectuer un mapping.
1. Cliquez sur l&#39;option **[!UICONTROL Générer une transition sortante.]**


## Étape 3 : Enrichissement des données &#39;Contacts&#39; {#step-3--enriching--contact--data-}

Le schéma « Contacts » est lié physiquement au schéma « Achats ». Il est donc possible d’utiliser une autre option de l’activité « Enrichissement » : l’ajout de données liées à la dimension de filtrage.

L&#39;objectif de ce deuxième enrichissement est de créer un agrégat sur le schéma des achats pour calculer le montant total des achats pour chaque contact identifié.

1. Positionnez une activité **Requête** permettant de récupérer l&#39;intégralité des **Contacts** stockés.
1. Positionnez une activité **Enrichissement** puis sélectionnez l&#39;ensemble principal résultant de la requête précédente.
1. Cliquez sur **[!UICONTROL Ajouter des données]**.
1. Cliquez sur l’option **[!UICONTROL Données liées à la dimension de ciblage]**.
1. Cliquez sur **[!UICONTROL Données liées à la dimension de filtrage]** dans la fenêtre **[!UICONTROL Choix des données à ajouter]**.
1. Sélectionnez le noeud **[!UICONTROL Achats]** puis cliquez sur **[!UICONTROL Suivant]**.

   ![Sélectionnez les champs pour ajouter une fenêtre avec les données liées à la dimension de filtrage sélectionnée et le nœud Achats mis en surbrillance.](assets/uc2_enrich_enrich9.png)

1. Modifiez le champ **[!UICONTROL Données collectées]** en sélectionnant l&#39;option **[!UICONTROL Agrégats]**.

   ![Paramètres généraux de la collecte Achats avec le champ Données collectées défini sur Agrégats.](assets/uc2_enrich_enrich10.png)

1. Cliquez sur **[!UICONTROL Suivant]**.
1. Ajoutez l&#39;expression suivante pour calculer la somme des achats pour chaque contact : &quot;Sum(@prixproduit)&quot;.

   ![Données à ajouter à la fenêtre avec l&#39;expression Somme (prix du produit) définie comme une colonne de sortie pour le total des achats.](assets/uc2_enrich_enrich6.png)

Pour préparer la liste récapitulative, il est nécessaire d&#39;ajouter des champs provenant du schéma &quot;Achats&quot; ainsi que du premier enrichissement : le champ &quot;ZipCode Reference&quot;.

1. Cliquez sur le lien **[!UICONTROL Modifier les données additionnelles…]** dans l’activité d’enrichissement.
1. Ajoutez les champs &quot;Achats / Nom Boutique&quot; et &quot;Achats / Zip Code Reference&quot;.

   ![Colonnes de sortie d&#39;Enrichissement 2 : lien Achats, Somme(productPrice), storeName et champ Référence du code postal.](assets/uc2_enrich_enrich7.png)

1. Cliquez sur l&#39;onglet **[!UICONTROL Propriétés]**.
1. Modifiez le deuxième lien pour ne créer qu&#39;une seule ligne.

## Étape 4 : Créer et alimenter une liste récapitulative {#step-4--creating-and-adding-to-a-summary-list}

La dernière étape consiste à écrire toutes les données enrichies dans une liste.

1. Ajoutez une activité **Mise à jour de liste** au workflow. Cette activité doit être liée à la transition sortante de la deuxième activité d’enrichissement.
1. Sélectionnez l&#39;option **[!UICONTROL Créer la liste si besoin (Nom calculé)]**.
1. Sélectionnez une valeur pour le nom calculé. Le libellé choisi pour la liste est la date actuelle : &lt;%= formatDate(new Date(), &quot;%2D/%2M/%2Y&quot;) %>.

Une fois le workflow exécuté, la liste contient :

* une liste des contacts,
* une colonne &quot;Somme des achats&quot;,
* une colonne &quot;Nom de boutique&quot;,
* une colonne &quot;Zip Code reference&quot; remplie pour les magasins connus dans le schéma de référence des magasins.

![Contenu de la liste finale avec contacts, Somme(productPrice), Nom de la boutique et Colonnes de code postal.](assets/uc2_enrich_listfinal.png)
