---
title: Sources de données de personnalisation
description: Découvrez les sources pouvant être utilisées pour la personnalisation.
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 711256e2-ab77-404a-b052-6793a85da193
TQID: 'https://experienceleague.adobe.com/r-UxRa9G2ekC1yUYJnJB9WBRJckcdqE4JfHaf5Ia9vE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '691'
ht-degree: 87%
---
# Sources de données de personnalisation{#personalization-data}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les données de personnalisation de la base de données Campaign, d&#39;un fichier externe et d&#39;une source FDA, et optimiser la personnalisation afin d&#39;améliorer les performances de l&#39;analyse de diffusion lors du traitement de gros volumes de données.

>[!ENDSHADEBOX]

Les données de personnalisation peuvent être récupérées à partir de différents types de sources : source de données de la base de données Campaign, de fichier externe ou de base de données externe.

## Source de données de la base de données Campaign

Dans le cas le plus courant, les données de personnalisation sont stockées dans la base de données. Par exemple, les « champs de personnalisation des destinataires » sont tous les champs définis dans le tableau des destinataires, les champs standard (généralement : nom, prénom, adresse, ville, date de naissance, etc.) ou des champs personnalisés.

![Champs de personnalisation Campaign d’un e-mail](assets/perso-campaign-datasource.png)


## Source de données de fichier externe

Vous pouvez utiliser un fichier externe contenant tous les champs définis dans les colonnes. Ce fichier est utilisé comme entrée lors de la définition de la diffusion d’un message. Vous pouvez choisir d’insérer ou non ces profils dans la base de données.

Pour sélectionner le fichier à utiliser comme source de données, accédez au lien « Vers » dans la fenêtre de création du message et sélectionnez l’option **Défini dans un fichier externe**. Une fois le fichier téléchargé, accédez aux données du ou de la destinataire dans les options de personnalisation, à partir de l’entrée **Champs du fichier**.

![Données de personnalisation d’un fichier](assets/perso-from-file.png)


## Source de données FDA

Les données de personnalisation peuvent être récupérées à partir d’un tableau externe via [Federated Data Access](../connect/fda.md).  Si vous souhaitez effectuer une personnalisation dans vos diffusions en utilisant les données de la base externe, collectez les données à utiliser dans un workflow afin de les rendre disponibles dans un tableau temporaire.

Pour ce faire, ajoutez une activité **Requête** dans le workflow de ciblage et utilisez le lien **Ajouter des données...** pour sélectionner la base externe. Le processus détaillé est disponible dans [Ajouter des données](../../automation/workflow/query.md#adding-data).

Utilisez ensuite les données du tableau temporaire pour personnaliser votre diffusion. Une fois l’activité de requête paramétrée, accédez aux données externes dans les options de personnalisation, à partir de l’entrée **Extension de la cible**.

![Données de personnalisation d’une base de données externe](assets/perso-external-db.png)

Lors de l’utilisation de données externes accessibles dans FDA, il est recommandé de pré-traiter la personnalisation des messages dans un workflow dédié à l’aide de l’option **Préparer les données de personnalisation avec un workflow**, comme indiqué ci-dessous.

### Optimiser la personnalisation {#optimize-personalization}

Vous pouvez optimiser la personnalisation à l&#39;aide d&#39;une option dédiée : **[!UICONTROL Préparer les données de personnalisation avec un workflow]**, disponible dans l&#39;onglet **[!UICONTROL Analyse]** des propriétés d&#39;une diffusion.

Cette option permet, lors de l&#39;analyse de la diffusion, de créer automatiquement et d&#39;exécuter un workflow qui stocke dans une table temporaire toutes les données liées à la cible, notamment les données issues des tables liées en FDA.

Si vous cochez cette option, les performances de l’analyse des diffusions peuvent être améliorées lorsque de nombreuses données sont en cours de traitement, en particulier si les données de personnalisation proviennent d’une table externe par le biais de FDA. [En savoir plus](../connect/fda.md).

Pour utiliser cette option, procédez comme suit :

1. Créez une campagne.
1. Sous l’onglet **[!UICONTROL Ciblages et workflows]** de votre campagne, ajoutez une activité **Requête** à votre workflow.
1. Ajoutez ue activité **[!UICONTROL Diffusion E-mail]** dans le workflow et ouvrez-la.
1. Accédez à l&#39;onglet **[!UICONTROL Analyse]** des **[!UICONTROL Propriétés de la diffusion]** et sélectionnez l&#39;option **[!UICONTROL Préparer les données de personnalisation avec un workflow]**.
1. Configurez la diffusion et démarrez le workflow afin de lancer l&#39;analyse.

Une fois l&#39;analyse terminée, les données de personnalisation sont stockées dans une table temporaire via un workflow technique temporaire créé à la volée lors de l&#39;analyse.

Ce workflow n’est pas visible dans l’interface d’Adobe Campaign. Il s’agit uniquement d’un moyen technique permettant de stocker et de traiter rapidement les données de personnalisation.

Une fois l’analyse terminée, accédez aux **[!UICONTROL Propriétés]** du workflow et sélectionnez l’onglet **[!UICONTROL Variables]**. Celui-ci contient le nom de la table temporaire que vous pouvez utiliser pour effectuer un appel SQL afin d’afficher les identifiants qu’elle contient.

## Données de personnalisation dans un workflow

Lorsqu’une diffusion est créée dans le cadre d’un workflow, vous pouvez utiliser les données du tableau de workflow temporaire. Les données stockées dans la table de travail temporaire du workflow sont disponibles pour les tâches de personnalisation. Vous pouvez utiliser les données dans les champs de personnalisation.

Ces données sont rassemblées dans le menu **[!UICONTROL Extension de la cible]**. Pour plus d&#39;informations, consultez la section [Exploiter les données de la cible](../../automation/workflow/use-workflow-data.md#target-data).
