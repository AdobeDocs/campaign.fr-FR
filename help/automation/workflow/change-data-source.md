---
title: Modifier la source de données
description: En savoir plus sur l’activité Modifier la source de données
feature: Workflows, Data Management, Federated Data Access
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ca7eca9d-9112-4ea1-9a0c-a24cf6a978e6
TQID: 'https://experienceleague.adobe.com/jpyolWAkavJVJeUJzIP9-vHt17Z20oGKZ6sG99ahQE0'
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
  - id: ee3dfd63-9a21-4961-9f24-ea3385284a21
    internal-label: Federated Data Access
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '439'
ht-degree: 78%
---
# Modifier la source de données {#change-data-source}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment déplacer la table de travail vers la base de données locale par défaut de Campaign et revenir à la base de données cloud afin de pouvoir gérer les données de différentes sources de données avec plus de flexibilité.

>[!ENDSHADEBOX]

L&#39;activité **[!UICONTROL Modifier la source de données]** permet de modifier la source de données d&#39;une [table de travail d&#39;un workflow](use-workflow-data.md#work-table). Cette activité offre davantage de flexibilité permettant de gérer les données entre les différentes sources de données, telles que Federated Data Access (FDA), la base de données cloud de Campaign (FFDA) et la base de données locale de Campaign.

La **[!UICONTROL table de travail]** du workflow est utilisée pour gérer et partager des données avec les activités du workflow.

Par défaut, la **[!UICONTROL table de travail]** est créée dans la même base de données que la source des données sur lesquelles vous devez effectuer une requête.
Par exemple, lors de l’interrogation de la table des **[!UICONTROL Destinataires]** stockée dans la base de données cloud, le workflow crée une **[!UICONTROL table de travail]** dans la même base de données cloud.

Utilisez une activité **[!UICONTROL Modifier la source de données]** pour utiliser une autre source de données pour votre **[!UICONTROL table de travail]**.

Notez que lorsque vous utilisez l&#39;activité **[!UICONTROL Modifier la source de données]**, vous devez revenir à la base de données cloud pour continuer l&#39;exécution des workflows.

>[!IMPORTANT]
>
>Veuillez noter que les activités **[!UICONTROL Changer la dimension]** et **[!UICONTROL Modifier la source de données]** ne doivent pas être ajoutées sur une même ligne. Si vous devez utiliser les deux activités consécutivement, veillez à inclure une activité **[!UICONTROL Enrichissement]** entre les deux. Cela garantit une bonne exécution et évite les erreurs et conflits potentiels.

>[!NOTE]
>
>L’activité **Modifier la source de données** peut traiter un maximum d’un million d’enregistrements par exécution. Contactez votre représentant ou représentante Adobe si vous avez besoin d’augmenter cette limite.

Pour utiliser l&#39;activité **[!UICONTROL Modifier la source de données]**, vous devez effectuer les opérations suivantes :

1. Créez un workflow.

1. Interrogez vos destinataires ciblés avec une activité **[!UICONTROL Requête]**.

   Pour plus d&#39;informations sur l&#39;activité **[!UICONTROL Requête]**, consultez cette [page](query.md#creating-a-query).

1. Ajoutez une activité **[!UICONTROL Modifier la source de données]**.

   ![Workflow avec démarrage et requête, et activité Modifier la Source de données mise en surbrillance dans la palette](assets/change-data-source.png)

1. Modifiez votre activité **[!UICONTROL Modifier la source de données]** pour sélectionner **[!UICONTROL Source de données par défaut]**.

   La table de travail, qui contient le résultat de votre requête, est ensuite déplacée vers la base de données locale par défaut de Campaign.

   ![Activité Modifier le Source de données avec l’option Source de données par défaut sélectionnée](assets/change-data-source_2.png)

1. Ajoutez un **[!UICONTROL code JavaScript]** pour effectuer des opérations unitaires sur la table de travail.

   Pour plus d&#39;informations sur l&#39;activité **[!UICONTROL Code JavaScript]**, reportez-vous aux sections [Code JavaScript et Code JavaScript avancé](sql-code-and-javascript-code.md#javascript-code).

1. Ajoutez une autre activité **[!UICONTROL Modifier la source de données]** pour revenir à la base de données cloud.

1. Modifiez cette activité et sélectionnez **[!UICONTROL Compte externe FDA actif]** puis le compte externe **[!UICONTROL Base de données externe]** correspondant.

   ![Activité Modifier le Source de données avec le compte externe FDA actif sélectionné et Snowflake mise en surbrillance dans la liste](assets/change-data-source_3.png)

1. Vous pouvez maintenant démarrer votre workflow.
