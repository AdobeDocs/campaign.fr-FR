---
product: campaign
title: Enrichir les données
description: En savoir plus sur l’activité de workflow d’enrichissement
feature: Workflows, Enrichment Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3b3fa15f-b16e-42c8-a2e6-03350aee1903
TQID: 'https://experienceleague.adobe.com/QsJGsTwSeUjWCeXl8rWzlxFHdVl2HN29HA28matqZbs'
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
  - id: a643fca8-db7d-5178-8513-7b8f51dfd239
    internal-label: Enrichment Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1177'
ht-degree: 68%
---
# Enrichir les données{#enriching-data}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment cibler des destinataires, ajouter leur score de concurrence le plus élevé à l’aide de l’activité Enrichissement et les diviser par score afin de pouvoir envoyer des diffusions personnalisées en fonction de leurs scores les plus élevés.

>[!ENDSHADEBOX]

## À propos de l&#39;enrichissement des données {#about-enriching-data}

Ce cas d’utilisation décrit les utilisations possibles de l’activité **[!UICONTROL Enrichissement]** dans un workflow de ciblage. Pour plus d’informations sur l’utilisation de l’activité **[!UICONTROL Enrichissement]**, voir la section : [Enrichissement](enrichment.md).

Un cas d’utilisation sur la manière d’enrichir une diffusion e-mail avec des dates personnalisées est également disponible dans [Enrichissement des e-mails avec des champs de date personnalisés](email-enrichment-with-custom-date-fields.md).

Un jeu concours est proposé, par le biais d&#39;une application web, aux contacts de la base marketing. Les résultats du jeu concours sont récupérés dans la table **[!UICONTROL Résultats jeux]**. Cette table est liée à la table des contacts (**[!UICONTROL Destinataires]**). La table **[!UICONTROL Résultats jeux]** comporte les champs suivants :

* Nom du jeu (@game)
* Numéro de l&#39;essai (@trial)
* Score (@score)

![Tableau des destinataires lié 1-n au tableau Résultats jeux avec les champs Nom jeu, Numéro de série et Score.](assets/uc1_enrich_1.png)

Un contact présent dans la table des **[!UICONTROL Destinataires]** peut être associé à plusieurs lignes dans la table **[!UICONTROL Résultats de compétition]**. La relation entre ces deux tables est de type 1-n. Voici un exemple des logs de résultats pour une personne destinataire :

![Onglet Concours d&#39;un destinataire répertoriant trois lignes de résultats du concours avec le nom du concours, le numéro d&#39;essai et le score.](assets/uc1_enrich_2.png)

Ce cas pratique a pour but d’envoyer des diffusions personnalisées aux personnes ayant participé à la dernière compétition en fonction de leurs scores les plus élevés. La personne qui a obtenu le meilleur score se voit offrir le 1er prix, celle qui a obtenu le second score reçoit un lot de consolation, et toutes les autres reçoivent un message leur proposant de retenter leur chance la prochaine fois.

Pour réaliser ce cas d&#39;utilisation, nous avons créé le workflow de ciblage suivant :

![Workflow de ciblage : deux requêtes alimentent une Intersection, puis un Enrichissement et un Partage, ce qui entraîne trois activités de diffusion.](assets/uc1_enrich_3.png)

Les étapes principales de création du workflow sont les suivantes :

1. Deux activités de type **[!UICONTROL Requête]** et une **[!UICONTROL Intersection]** sont ajoutées afin de cibler les nouveaux abonnés qui ont participé au dernier jeu concours.
1. L’activité **[!UICONTROL Enrichissement]** permet d’ajouter des données stockées dans le tableau **[!UICONTROL Résultats jeux]**. Le champ **[!UICONTROL Score]** sur lequel la personnalisation de la diffusion sera effectuée est ajouté à la table de travail du workflow.
1. L’activité de type **[!UICONTROL Partage]**, permet de créer des sous-ensembles de destinataires selon le score qu’ils ont obtenu.
1. Pour chacun des sous-ensembles, une activité de **[!UICONTROL Diffusion]** est ajoutée.

## Etape 1 : Ciblage {#step-1--targeting}

La première requête permet de cibler les destinataires qui ont été ajoutés dans la base de données au cours des six derniers mois.

![Activité Requête Abonnés récents avec la date de création du filtre (@created) à ou après moisAuparavant(-6).](assets/uc1_enrich_4.png)

La seconde requête permet de cibler les destinataires ayant participé au dernier jeu.

![Le filtrage de l&#39;activité Requête sur les résultats de la compétition existe, par exemple Nom de la compétition égal au lien le plus faible.](assets/uc1_enrich_5.png)

Une activité de type **[!UICONTROL Intersection]** est ensuite ajoutée pour cibler les destinataires qui ont été ajoutés dans la base de données au cours des six derniers mois et qui ont participé au dernier jeu.

## Etape 2 : Enrichissement {#step-2--enrichment}

Dans cet exemple, vous allez découvrir comment personnaliser les diffusions en fonction du champ **[!UICONTROL Score]**, stocké dans le tableau **[!UICONTROL Résultats jeux]**. Ce tableau a une relation de type 1-n avec la tableau des destinataires. L’activité **[!UICONTROL Enrichissement]** permet d’ajouter à la table de travail du workflow des données provenant d’une table associée à la dimension de filtrage.

1. Dans l’écran d’édition de l’activité d’enrichissement, sélectionnez **[!UICONTROL Ajouter des données]**, puis **[!UICONTROL Données liées]** à la dimension de filtrage, et cliquez sur **[!UICONTROL Suivant]**.

   ![Boîte de dialogue Données additionnelles avec l&#39;option Données liées à la dimension de filtrage sélectionnée et Suivant mise en surbrillance.](assets/uc1_enrich_6.png)

1. Choisissez ensuite l&#39;option **[!UICONTROL Données liées à la dimension de filtrage]**, sélectionnez la table **[!UICONTROL Résultats jeux]**, et cliquez sur **[!UICONTROL Suivant]**.

   ![Sélectionnez les champs à ajouter à l&#39;écran avec le lien Résultats jeux sélectionné sous Données liées à la dimension de filtrage.](assets/uc1_enrich_7.png)

1. Saisissez un identifiant et un libellé, et choisissez l’option **[!UICONTROL Limiter le nombre de lignes]**, dans le champ **[!UICONTROL Données collectées]**. Dans le champ **[!UICONTROL Lignes à récupérer]**, choisissez la valeur « 1 ». Pour chaque destinataire, l’activité d’enrichissement ajoutera, à la table de travail du workflow, une seule ligne provenant de la table **[!UICONTROL Résultats jeux]**. Cliquez sur **[!UICONTROL Suivant]**.

   ![Écran des paramètres généraux avec l&#39;option Données collectées définie sur Limiter le nombre de lignes et l&#39;option Lignes à récupérer définie sur 1.](assets/uc1_enrich_8.png)

1. Dans notre exemple, nous souhaitons récupérer le meilleur score du destinataire, mais uniquement sur le dernier jeu. Pour cela, ajoutez un filtre sur le champ **[!UICONTROL Nom du jeu]** pour exclure toutes les lignes correspondant aux jeux précédents. Cliquez sur **[!UICONTROL Suivant]**.

   ![Écran de filtrage avec la condition Nom de la concurrence (@game) égal au lien le plus faible.](assets/uc1_enrich_9.png)

1. Dans l’écran **[!UICONTROL Tri]**, cliquez sur le bouton **[!UICONTROL Ajouter]**, sélectionnez le champ **[!UICONTROL Score]** et cochez la case dans la colonne **[!UICONTROL Descendant]** afin de classer les éléments des champs **[!UICONTROL Score]** par ordre décroissant. Pour chaque destinataire, l’activité d’enrichissement ajoute une ligne correspondant au score le plus élevé du dernier jeu. Cliquez sur **[!UICONTROL Suivant]**.

   ![Trier l&#39;écran où le champ Score est ajouté avec l&#39;option Descendant cochée pour conserver le score le plus élevé.](assets/uc1_enrich_10.png)

1. Dans l’écran **[!UICONTROL Données à ajouter]**, double-cliquez sur le champ **[!UICONTROL Score]**. Pour chaque destinataire, l’activité d’enrichissement ajoutera uniquement le champ **[!UICONTROL Score]**. Cliquez sur **[!UICONTROL Terminer]**.

   ![Données à ajouter à l’écran avec uniquement le champ Score (@score) dans les colonnes Sortie et Terminer en surbrillance.](assets/uc1_enrich_11.png)

Cliquez avec le bouton droit de la souris sur la transition entrante de l’activité d’enrichissement, et sélectionnez **[!UICONTROL Afficher la cible]**. La table de travail contient les données suivantes :

![Afficher la fenêtre de population ouverte avec Afficher la cible, répertoriant la clé primaire et la dimension de ciblage, sans score.](assets/uc1_enrich_13.png)

Le schéma associé est le suivant :

![Onglet Schéma de la population entrante présentant Intersection avec clé de Principal et dimension de ciblage uniquement.](assets/uc1_enrich_15.png)

Renouvelez cette opération sur la transition sortante de l’activité d’enrichissement. Nous pouvons constater que les données liées aux scores des destinataires ont été ajoutées. Le score le plus élevé de chaque destinataire a été récupéré.

![Afficher la fenêtre de population après l&#39;enrichissement répertoriant une colonne de score avec le score le plus élevé de chaque destinataire.](assets/uc1_enrich_12.png)

Le schéma correspondant a également été enrichi.

![Onglet Schéma de la population enrichie affichant les résultats de la compétition avec le champ Score ajouté.](assets/uc1_enrich_14.png)

## Etape 3 : Partage et diffusions {#step-3--split-and-delivery}

Afin de répartir les destinataires en fonction de leur score, une activité de **[!UICONTROL Partage]** est ajoutée à la suite de l&#39;enrichissement.

![Partagez l’activité avec trois transitions sortantes vers les activités de diffusion de la 1ère place, 2e place, puis réessayez.](assets/uc1_enrich_18.png)

1. Un premier sous-ensemble (**Gagnant ou gagnante**) a été défini pour inclure la personne destinataire ayant le score le plus élevé. Pour cela, définissez une limitation du nombre d’enregistrements, appliquez un tri descendant sur le score, et limitez le nombre d’enregistrements à 1.

   ![Partage du sous-ensemble gagnant limité à un enregistrement, classé par score (données supplémentaires/résultats du concours) décroissant.](assets/uc1_enrich_16.png)

1. Le deuxième sous-ensemble (**Deuxième place**), inclut la personne destinataire ayant obtenu le second meilleur score. La configuration est la même que celle du premier sous-ensemble.

   ![Fractionner le sous-ensemble Deuxième place configurée comme gagnante : classée par score décroissant, limitée à 1.](assets/uc1_enrich_17.png)

1. Le troisième sous-ensemble (**Perdants**) contient tous les autres destinataires. Dans l&#39;onglet **[!UICONTROL Général]**, cochez la case **[!UICONTROL Générer le complémentaire]** pour cibler tous les destinataires qui n&#39;ont pas obtenu les deux meilleurs scores.

   ![Fractionner l&#39;onglet Général avec l&#39;option Générer le complémentaire activée et le complémentaire étiqueté Perdants.](assets/uc1_enrich_19.png)

1. Pour chaque sous-ensemble, ajoutez une activité de type **[!UICONTROL Diffusion]**. Utilisez un modèle de diffusion différent pour chaque sous-ensemble.

   ![Activité de diffusion 1ère place créée à partir du modèle 1ère place de diffusion (DM41).](assets/uc1_enrich_20.png)
