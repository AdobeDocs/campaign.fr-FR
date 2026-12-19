---
title: Utiliser les données d'un workflow
description: Découvrez comment utiliser les données d'un workflow
feature: Workflows, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 5014c2ed-2a74-4122-b7b9-d3703db7ab12
TQID: 'https://experienceleague.adobe.com/MeXrY93e-BFOK0OdPAXrnv8baT15WZWwYhXMdFjf1vw'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '950'
ht-degree: 75%
---
# Utiliser les données d&#39;un workflow{#how-to-use-workflow-data}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment afficher et analyser la table de travail temporaire du workflow, utiliser les champs targetData dans une diffusion et mettre à jour les listes et la base de données afin de personnaliser les messages avec les données de workflow.

>[!ENDSHADEBOX]

Vous pouvez utiliser des activités de workflow pour effectuer plusieurs tâches. Vous trouverez ci-dessous des exemples d&#39;utilisation pour mettre à jour la base de données en créant des listes, gérer les abonnements, envoyer des messages par le biais d&#39;un workflow ou enrichir vos diffusions et leurs audiences.

Un ensemble de cas d&#39;utilisation de workflow est disponible dans [Cas d&#39;utilisation de workflow](workflow-use-cases.md).

## Cycle de vie des données {#data-life-cycle}

### Table de travail temporaire du workflow {#work-table}

Dans un workflow, les données véhiculées d&#39;une activité à l&#39;autre sont stockées dans une table de travail temporaire.

Ces données peuvent être affichées et analysées à partir du bouton droit de la souris sur la transition visée.

![Workflow avec menu contextuel sur une transition affichant les options Afficher la cible et Analyser la cible.](assets/wf-right-click-analyze.png)

Sélectionnez pour cela le menu correspondant :

* **[!UICONTROL Afficher la cible...]**

  Ce menu affiche les données disponibles sur la population cible.

  ![Afficher la fenêtre de population, onglet Données, répertoriant les enregistrements de la cible avec leurs champs.](assets/wf-right-click-display.png)

  Vous pouvez accéder à la structure de la table de travail dans l&#39;onglet **[!UICONTROL Schéma]**.

  ![Afficher la fenêtre de population, onglet Schéma, affichant la structure de la table de travail temporaire:enrich et de ses champs.](assets/wf-right-click-schema.png)

  Voir à ce sujet la section [Tables de travail et schémas des workflows](monitor-workflow-execution.md#worktables-and-workflow-schema).

* **[!UICONTROL Analyser la cible...]**

  Ce menu donne accès à l’assistant d’analyse descriptive, qui permet de générer des statistiques et des rapports sur les données de la transition.

  Découvrez comment utiliser l&#39;assistant d&#39;analyse descriptive dans [cette section](../../v8/reporting/about-descriptive-analysis.md).

Les données de la cible sont purgées au fur et à mesure de l’exécution du workflow. Seule la dernière table de travail est accessible. Vous pouvez paramétrer le workflow pour que toutes les tables de travail restent accessibles. Pour cela, cochez l&#39;option **[!UICONTROL Conserver le résultat des populations intermédiaires entre deux exécutions]** dans les propriétés du workflow.

![Propriétés du workflow avec l&#39;option Conserver le résultat des populations intermédiaires entre deux exécutions activée.](assets/wf-purge-data-option.png)

>[!CAUTION]
>
>Ne cochez **jamais** cette option dans un workflow de **production**. Elle sert à analyser les résultats et est conçue uniquement à des fins de test. Elle ne doit donc être utilisée que dans les environnements de développement ou d’évaluation.


### Utiliser les données de la cible {#target-data}

Les données stockées dans la table de travail temporaire du workflow sont disponibles pour les tâches de personnalisation. Vous pouvez utiliser les données dans les [champs de personnalisation](../../v8/send/personalization-fields.md).

Vous pouvez par exemple utiliser les données collectées à travers une liste dans une diffusion. Pour ce faire, utilisez la syntaxe suivante :

```
%= targetData.FIELD %
```

Les éléments de personnalisation de type **[!UICONTROL Extension de la cible]** (targetData) ne sont pas disponibles pour les workflows de ciblage. Ainsi, la cible de la diffusion doit être construite dans le workflow et spécifiée dans la transition entrante de la diffusion.

Dans l&#39;exemple suivant, vous allez collecter une liste d&#39;informations sur des clients, qui sera utilisée dans un e-mail personnalisé. Les étapes sont les suivantes :

1. Créez un workflow afin de collecter les informations, les réconcilier avec celles de la base puis lancer une diffusion.

   ![Workflow avec activités Chargement (fichier), Enrichissement et Diffusion connectées en séquence.](assets/wf-targetdata-sample-1.png)

1. Dans notre exemple, le contenu du fichier est le suivant :

   ```
   Music,First name,Last name,Account,CD/DVD,Card
   Pop,David,BLAIR,4323,CD,0
   Rock,Daniel,ARCARI,3222,DVD,1
   Disco,Uma,ALTON,0488,DVD,0
   Jazz,Paul,BOLES,6475,CD,1
   Jazz,David,BOUKHARI,0841,DVD,1
   [...]
   ```

   Pour charger le fichier, configurez l&#39;activité **[!UICONTROL Chargement (fichier)]** comme indiqué ci-dessous :

   ![Activité Chargement (fichier) avec un exemple de fichier CSV, un aperçu de ses colonnes et Chargez un fichier à partir de l’ordinateur local.](assets/wf-targetdata-sample-2.png)

1. Paramétrez l&#39;activité **[!UICONTROL Enrichissement]** afin de réconcilier les données collectées avec celles de la base de données Adobe Campaign. Ici, la clé de réconciliation est le numéro de compte :

   ![Activité Enrichissement, onglet Réconciliation, avec l&#39;expression source Compte correspondant au @account de destination.](assets/wf-targetdata-sample-3.png)

1. Configurez ensuite la **[!UICONTROL Diffusion]** : elle est créée depuis un modèle et les destinataires sont ceux spécifiés par la transition entrante.

   ![Activité de diffusion créée à partir d&#39;un modèle, avec des destinataires spécifiés par les événements entrants et l&#39;action de préparation.](assets/wf-targetdata-sample-4.png)

   >[!CAUTION]
   >
   >Seules les données contenues dans la transition peuvent être utilisées pour personnaliser la diffusion. Les champs de personnalisation de type **targetData** ne sont disponibles que pour la population entrante de l’activité **[!UICONTROL Diffusion]**.

1. Dans le modèle de diffusion, utilisez les champs collectés dans le workflow.

   Pour cela, insérez des champs de personnalisation de type **[!UICONTROL Extension de la cible]**.

   ![Menu de personnalisation de l’éditeur de diffusion avec l’extension Target ouverte, répertoriant des champs tels que Musique, Compte et Carte.](assets/wf-targetdata-sample-5.png)

   Ici, nous allons insérer le genre musical favori du client, ainsi que le type de support privilégié (CD ou DVD), tels qu&#39;ils sont indiqués dans le fichier collecté via le workflow.

   En complément, nous ajouterons une promotion réservée aux porteurs de la carte de fidélité, soit ceux pour lesquels la valeur &#39;Carte&#39; est égale à 1.

   ![Diffuser du contenu avec un script qui ajoute 10 % de réduction lorsque targetData.Card est égal à 1 et personnalisation targetData.Music.](assets/wf-targetdata-sample-6.png)

   Les données de type **[!UICONTROL Extension de la cible]** (targetData) sont insérées dans les diffusions selon les mêmes caractéristiques que tous les champs de personnalisation. Elles peuvent également être utilisées dans l’objet, les libellés du lien ou les liens eux-mêmes.


## mettre à jour la base de données. {#update-the-database}

Toutes les données collectées peuvent être utilisées pour mettre à jour la base de données ou dans des diffusions. Vous pouvez, par exemple, enrichir les possibilités de personnalisation du contenu des messages (inclure le nombre de contrats dans le message, indiquer le panier moyen pour l’année écoulée, etc.) ou cibler précisément une population (envoyer un message aux personnes co-titulaires d’un contrat, cibler les 1 000 meilleures personnes abonnées aux services en ligne, etc.). Ces données peuvent également être exportées ou archivées sous forme de liste.

### Mettre à jour les listes  {#list-updates}

Les données de la base Adobe Campaign et les listes existantes peuvent être mises à jour via deux activités dédiées :

* L&#39;activité **[!UICONTROL Mise à jour de liste]** permet de stocker les tables de travail dans une liste de données.

  Vous pouvez sélectionner une liste existante ou en créer-une. Dans ce cas, le nom et éventuellement le dossier d’enregistrement sont calculés.

  ![Activité de mise à jour de liste avec une liste spécifiée explicitement, enregistrée dans la base de données des dimensions de ciblage avec sa propre table.](assets/s_user_create_list.png)

  Pour plus d&#39;informations, consultez la section [Mise à jour de liste](list-update.md).

* L&#39;activité **[!UICONTROL Mise à jour de données]** permet de mettre à jour en masse les champs de la base de données.

  Pour plus d’informations, consultez la section [Mise à jour de données](update-data.md).

### Gérer les abonnements {#subscription-management}

Pour comprendre comment abonner et désabonner des destinataires à un service d&#39;information via un workflow, consultez la section [Services d’abonnement](subscription-services.md).
