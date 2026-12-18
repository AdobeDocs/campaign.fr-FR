---
product: campaign
title: 'Cas pratique : affichage d''un rapport sur les réponses à un questionnaire en ligne'
description: 'Cas pratique : affichage d''un rapport sur les réponses à un questionnaire en ligne'
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '717'
ht-degree: 63%
---
# Cas d’utilisation : affichage d’un rapport sur les réponses à un questionnaire en ligne{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un workflow qui collecte les réponses aux questionnaires dans une liste, crée un cube à partir de la liste et crée un rapport avec un tableau croisé dynamique afin que vous puissiez afficher la répartition des réponses.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Les questionnaires ne sont pas disponibles pour les [déploiements de Campaign FFDA](../../architecture/enterprise-deployment.md).



Les réponses à des questionnaires Adobe Campaign peuvent être collectées et analysées dans des rapports dédiés.

Dans l&#39;exemple suivant, nous allons collecter les réponses à un questionnaire en ligne et les afficher dans un tableau croisé dynamique.

Les étapes sont les suivantes :

1. Créer un workflow pour récupérer les réponses au questionnaire et les stocker dans une liste.
1. Créer un cube utilisant les données de la liste.
1. Créer un rapport avec un tableau croisé dynamique et consulter la répartition des réponses.

Avant de démarrer ce cas pratique, vous devez disposer d&#39;un questionnaire et d&#39;un jeu de réponses à analyser.

>[!NOTE]
>
>Ce cas d’utilisation ne peut être mis en œuvre que si vous avez acquis l’option **Survey Manager**. Veuillez vérifier votre accord de licence.

## Etape 1 - Créer le workflow de collecte et stockage des données {#step-1---creating-the-data-collection-and-storage-workflow}

Pour collecter les réponses du questionnaire, les étapes sont les suivantes :

1. Créez un workflow et positionnez une activité **[!UICONTROL Réponses à un questionnaire]**. Pour plus d&#39;informations sur l&#39;utilisation de cette activité, consultez la section [Utiliser les données collectées](publish-track-and-use-collected-data.md#using-the-collected-data).
1. Editez l&#39;activité et sélectionnez le questionnaire dont vous souhaitez analyser les réponses.
1. Activez l&#39;option **[!UICONTROL Sélectionner toutes les données des réponses]** afin de collecter toutes les informations.

   ![Activité Réponses à un questionnaire dans le workflow Questionnaire en ligne avec un questionnaire sélectionné et Select toutes les données de réponse activées.](assets/reporting_usecase_1_01.png)

1. Select les colonnes à extraire (dans ce cas, sélectionnez tous les champs archivés). Les réponses sont contenues dans ces champs.

   ![Boîte de dialogue des colonnes supplémentaires Select pour choisir les champs archivés à ajouter aux colonnes de sortie.](assets/reporting_usecase_1_02.png)

1. Une fois la boîte de collecte des réponses paramétrée, positionnez une activité de type **[!UICONTROL Mise à jour de liste]** pour sauvegarder ces données.

   ![Workflow avec une activité Réponses à un questionnaire liée par une transition de résultat à une activité Mise à jour de liste.](assets/reporting_usecase_1_04.png)

   Dans cette activité, indiquez la liste à mettre à jour et désélectionnez l’option **[!UICONTROL Purger puis réutiliser la liste si elle existe (sinon la compléter)]** : les réponses seront ajoutées à la table existante. Cette option permettra de référencer la liste dans un cube. Le schéma lié à la liste ne sera pas généré à nouveau à chaque mise à jour, ce qui permet de garantir l’intégrité du cube qui utilise cette liste.

   ![La boîte de dialogue de mise à jour de la liste s&#39;affiche avec l&#39;option Purger et réutiliser la liste si elle existe désélectionnée afin que les réponses soient ajoutées à la liste.](assets/reporting_usecase_1_03.png)

1. Démarrez le workflow pour en valider la configuration.

   ![Diagramme de workflow Questionnaire en ligne avec réponses à un questionnaire connectées à la mise à jour de la liste, prêt à démarrer.](assets/reporting_usecase_1_05.png)

   La liste spécifiée est alors créée et contient le schéma des réponses au questionnaire.

1. Ajoutez un planificateur afin d&#39;automatiser une collecte quotidienne des réponses et la mise à jour de la liste.

   Les activités **[!UICONTROL Mise à jour de liste]** et **[!UICONTROL Planificateur]** sont présentées dans la section.

## Etape 2 - Créer le cube, ses mesures et ses indicateurs {#step-2---creating-the-cube--its-measures-and-its-indicators}

Vous pouvez ensuite créer le cube et paramétrer ses mesures : elles seront utilisées lors de la création des indicateurs. Ces indicateurs seront affichés dans le rapport. Pour plus d&#39;informations sur la création et la configuration des cubes, consultez la section [Prise en main des cubes](../../reporting/gs-cubes.md).

Dans cet exemple, le cube est basé sur les données de la liste alimentée par le workflow créé à l&#39;étape précédente.

![La boîte de dialogue Cube répond à un questionnaire en ligne avec Utiliser une liste sélectionnée et la liste REP WEB comme liste de faits.](assets/reporting_usecase_2_01.png)

Définissez les dimensions et mesures à afficher dans le rapport. Ici, nous voulons afficher la date du contrat et le pays du participant ou de la participante.

![Onglet Dimensions du cube avec le pays et le service, et onglet Mesures avec le contrat de 2016 et 2017 ayant répondu.](assets/reporting_usecase_2_02.png)

L&#39;onglet **[!UICONTROL Prévisualisation]** permet de contrôler le rendu du rapport.

## Étape 3 - Créer le rapport et paramétrer la disposition des données dans le tableau {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

Vous pouvez ensuite créer un rapport basé sur ce cube et en exploiter les données et les informations.

![Création d&#39;une page de rapport avec le modèle de cube Réponses à un questionnaire en ligne sélectionné et le bouton Créer.](assets/reporting_usecase_3_01.png)

Adaptez les informations à afficher selon vos besoins.

![Tableau des rapports d&#39;enquête en ligne sur le nombre de contrats en 2016 et 2017 par pays, avec la dimension Pays dans les lignes.](assets/reporting_usecase_3_02.png)
