---
title: Utilisation de Campaign et de bases de données externes (FDA)
description: Découvrez comment utiliser Campaign et des bases de données externes
feature: Federated Data Access
role: Admin
level: Beginner
exl-id: 0259b3bd-9dc2-44f9-a426-c4af46b00a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lM7a0NhOPSZsHW4X60S3-TTlnnuTMb1Ip30uRpBctEQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: ee3dfd63-9a21-4961-9f24-ea3385284a21
    internal-label: Federated Data Access
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 89%
---
# Federated Data Access (FDA){#gs-fda}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment connecter Campaign à des bases de données externes avec le connecteur FDA, appliquer les bonnes pratiques et les limites et utiliser des données externes dans les workflows sans affecter vos données de base de données cloud Campaign.

>[!ENDSHADEBOX]

Utilisez le connecteur FDA (Federated Data Access) pour connecter Campaign à une ou plusieurs **bases de données externes** et traiter les informations stockées dans celles-ci sans affecter vos données provenant des bases cloud de Campaign. Vous pouvez ensuite accéder à des données externes sans modifier la structure des données Adobe Campaign.

>[!NOTE]
>
>* Les bases de données compatibles avec FDA (Federated Data Access) sont répertoriées dans la [Matrice de compatibilité](../start/compatibility-matrix.md).
>
>* Dans le contexte d’un [Déploiement Enterprise (FFDA)](../../v8/architecture/enterprise-deployment.md), un compte externe spécifique est disponible pour gérer la communication entre la base de données locale Campaign et la base de données cloud Snowflake. Ce compte externe est configuré pour vous par Adobe et **ne doit pas** être modifié.
>
>* En tant qu’utilisateur ou utilisatrice Managed Cloud Services, [contactez Adobe](../start/campaign-faq-comprehensive.md#support) pour connecter vos bases de données externes à Campaign.


## Bonnes pratiques et limites

L’option FDA est assujettie aux limitations du système de la base de données tierce que vous utilisez.

Gardez également à l’esprit les limites et bonnes pratiques suivantes :

* L&#39;option FDA est utilisée pour manipuler les données des bases de données externes en mode batch dans les workflows. Pour éviter les problèmes de performance, il n&#39;est pas recommandé d&#39;utiliser le module FDA dans le cadre d&#39;opérations unitaires, par exemple : personnalisation, interaction, messagerie en temps réel, etc.

* Évitez autant que possible les opérations nécessitant d’utiliser à la fois la base de données Adobe Campaign et la base de données externe. Pour ce faire, vous pouvez :

  * exporter les données de la base Adobe Campaign vers la base externe et effectuer les opérations uniquement depuis la base externe avant de réimporter les résultats dans Adobe Campaign.

  * collecter les données de la base externe dans Adobe Campaign et effectuer les opérations localement.

  Si vous souhaitez effectuer une personnalisation dans vos diffusions en utilisant les données de la base externe, collectez les données à utiliser dans un workflow afin de les rendre disponibles dans un tableau temporaire. Utilisez ensuite les données du tableau temporaire pour personnaliser votre diffusion. Pour ce faire, pré-traitez la personnalisation des messages dans un workflow dédié à l’aide de la fonction **[!UICONTROL Préparer les données de personnalisation avec un workflow]**, disponible dans l’onglet **[!UICONTROL Analyse]** des propriétés de la diffusion. Cette option permet, lors de l&#39;analyse de la diffusion, de créer et d&#39;exécuter automatiquement un workflow qui stocke toutes les données liées à la cible dans une table temporaire, notamment les données issues des tables liées dans une base de données externe.

  >[!CAUTION]
  >
  >Cette option améliore considérablement les performances lors de l’exécution de l’étape de personnalisation.


## Utiliser des données externes dans un workflow

Campaign est livré avec plusieurs activités de workflow que vous pouvez utiliser pour interagir avec les données de vos bases de données externes :

* **Filtre sur les données externes** - L’activité de **[!UICONTROL requête]** permet d’ajouter des données externes et de les utiliser dans les paramètres de filtrage définis.

* **Créer des sous-ensembles** - Utilisez l’activité **[!UICONTROL Partage]** pour construire des sous-ensembles. Vous pouvez utiliser des données externes pour définir les critères de filtrage à utiliser.

* **Charger la base de données externe** : vous pouvez utiliser les données externes dans l’activité **[!UICONTROL Chargement des données (RDBMS)]**.

* **Ajouter des informations et des liens** - L’activité **[!UICONTROL Enrichissement]** permet d’ajouter des données supplémentaires à la table de travail du workflow et de créer des liens vers une table externe. Dans ce contexte, elle peut utiliser des données provenant d&#39;une base de données externe.

Vous pouvez également définir directement une connexion à une base de données externe à partir de toutes les activités de workflow énumérées ci-dessus, pour une utilisation temporaire. Dans ce cas, elle sera stockée dans une base de données externe locale, à utiliser uniquement dans le workflow actuel.

>[!CAUTION]
>
>Ce type de configuration ne doit être utilisé que temporairement pour collecter des données. La configuration du compte externe doit être préférée pour toute autre utilisation.

Par exemple, dans l&#39;activité **[!UICONTROL Requête]**, vous pouvez définir une connexion temporaire à une base externe comme suit :

1. Ouvrez l&#39;activité et cliquez sur le lien **[!UICONTROL Ajouter des données...]**
1. Sélectionnez les options des **[!UICONTROL Données externes]**.
1. Choisissez l&#39;option **[!UICONTROL En définissant localement la source de données]**.
1. Sélectionnez le moteur de base de données cible dans la liste déroulante. Saisissez le nom du serveur et renseignez les paramètres d’authentification. Indiquez également le nom de la base externe.
1. Sélectionnez la table où sont stockées les données. Vous pouvez saisir le nom de la table directement dans le champ correspondant ou cliquer sur l’icône d’édition pour accéder à la liste des tables de la base de données.
1. Cliquez sur le bouton **[!UICONTROL Ajouter]** pour définir un ou plusieurs champs de réconciliation entre les données de la base de données externe et les données de la base de données d’Adobe Campaign. Les icônes **[!UICONTROL Modifier l’expression]** du **[!UICONTROL Champ distant]** et du **[!UICONTROL Champ local]** permettent d’accéder à la liste des champs de chacune des tables.
1. Au besoin, indiquez une condition de filtrage et le mode de tri des données.
1. Sélectionnez les données supplémentaires à collecter dans la base de données externe. Pour ce faire, double-cliquez sur le ou les champs à ajouter pour les afficher dans les **[!UICONTROL Colonnes de sortie]**.
1. Cliquez sur le bouton **[!UICONTROL Terminer]** pour valider ce paramétrage.
