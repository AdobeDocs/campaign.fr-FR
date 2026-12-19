---
product: campaign
title: Chargement (SGBD)
description: En savoir plus sur l’activité de workflow de chargement (SGBD)
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2d650573-f630-4aba-bd40-2db88ef1c346
TQID: 'https://experienceleague.adobe.com/3FkutZSFu-yv9yuqmqQoxVrGaEVJrVuErmEC95JbVTM'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '286'
ht-degree: 70%
---
# Chargement (SGBD){#data-loading-rdbms}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment sélectionner une source de données et une table, choisir les données à collecter et définir un filtre afin de pouvoir accéder directement à la base de données externe et collecter uniquement les données requises pour le ciblage.

>[!ENDSHADEBOX]

L&#39;activité **[!UICONTROL Chargement (SGBD)]** permet d&#39;accéder directement une base externe et de n&#39;en collecter que les données nécessaires au ciblage.

Pour améliorer les performances, il est recommandé de préférer l&#39;utilisation de l&#39;activité de requête (où peuvent être utilisées des données d&#39;une base externe). Voir à ce sujet la section [Accès à une base externe (FDA)](accessing-an-external-database-fda.md);

Le principe de fonctionnement est le suivant :

1. Sélectionnez la source de données dans la liste et saisissez le nom de la table contenant les données à extraire.

   ![Activité Chargement (SGBD) avec une source de données externe partagée sélectionnée et le nom de la table nmsrecipient.](assets/s_advuser_wf_sgbd_sample_1.png)

   Le nom de la table saisi dans le champ correspondant sert de modèle pour collecter des données dans la base de données externe. Le nom de la table qui sera effectivement traitée par le workflow peut être calculé ou transmis par la transition entrante de l’activité de chargement de données. Pour sélectionner la table à utiliser, cliquez sur le lien **[!UICONTROL Avancé…]** et sélectionnez l’option **[!UICONTROL Spécifié par la transition]** ou **[!UICONTROL Explicite]**.

   ![Paramètres avancés pour la sélection du nom de la table : identiques au modèle, spécifiés dans la transition, explicites.](assets/s_advuser_wf_sgbd_sample_5.png)

1. Cliquez sur le lien **[!UICONTROL Sélectionner les colonnes à extraire...]** afin de choisir les données qui doivent être collectées dans la base.

   ![Fenêtre Sélectionner des colonnes supplémentaires répertoriant les champs disponibles et les colonnes de sortie sélectionnées pour l&#39;extraction.](assets/s_advuser_wf_sgbd_sample_2.png)

1. Vous pouvez définir un filtre sur ces données. Pour ce faire, cliquez sur le lien **[!UICONTROL Modifier la requête…]**.

   Les données ainsi collectées peuvent être utilisées tout au long du cycle de vie du workflow.
