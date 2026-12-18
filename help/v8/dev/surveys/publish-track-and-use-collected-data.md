---
product: campaign
title: Publier, suivre et utiliser les données collectées
description: Découvrez comment publier, suivre et utiliser les données collectées dans un questionnaire
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 3cf3c486-6640-4d67-95cf-50d5767deb60
TQID: 'https://experienceleague.adobe.com/5faTMQayKA-bxeGrKlNlk7fxZUV2-TO-eVCSe3iRrgA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1220'
ht-degree: 69%
---
# Publier, suivre et utiliser les données collectées{#publish-track-and-use-collected-data}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser le tableau de bord de l&#39;enquête, suivre les réponses dans les logs et les rapports et exporter les réponses afin de pouvoir les traiter ultérieurement et récupérer les données collectées dans un workflow de ciblage.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Les questionnaires ne sont pas disponibles pour les [déploiements de Campaign FFDA](../../architecture/enterprise-deployment.md).



Une fois le formulaire créé, configuré et publié, vous pouvez partager le lien avec votre audience et suivre les réponses.

>[!NOTE]
>
>Le cycle de vie d&#39;un questionnaire dans Adobe Campaign ainsi que ses modes de publication et de diffusion sont similaires à ceux des formulaires web : ils sont présentés dans la section [Prise en main des formulaires web](../web/about-web-forms.md).

## Tableau de bord du questionnaire {#survey-dashboard}

Pour chaque questionnaire, le tableau de bord vous permet de visualiser rapidement le statut, la description, l’URL publique et le planning de disponibilité. Il vous permet également de visualiser les rapports disponibles. [En savoir plus](#reports-on-surveys).

L&#39;URL publique du questionnaire est affichée dans le tableau de bord :

![Tableau de bord de l&#39;enquête indiquant le statut En ligne et une flèche pointant vers l&#39;URL publique utilisée pour accéder à l&#39;enquête](assets/survey_public_url.png)

## Suivre les réponses {#response-tracking}

Vous pouvez suivre les réponses au questionnaire dans les logs et dans les rapports.

### Les logs de questionnaires {#survey-logs}

Pour chaque questionnaire diffusé, vous pouvez suivre les réponses dans l’onglet **[!UICONTROL Logs]**. Cet onglet affiche la liste des utilisateurs et utilisatrices ayant répondu au questionnaire et leur origine :

![Onglet Réponses du questionnaire répertoriant la date, le destinataire et l&#39;origine de chaque réponse](assets/s_ncs_admin_survey_logs.png)

Double-cliquez sur une ligne pour afficher le formulaire du questionnaire tel qu’il a été renseigné par le participant ou la participante. Vous pouvez consulter toutes les pages du questionnaire et accéder à l’intégralité des réponses. Celles-ci peuvent être exportées dans un fichier externe. Voir à ce sujet la section [Exporter les réponses](#exporting-answers).

L&#39;origine est une information indiquée dans l&#39;URL du questionnaire en y ajoutant les caractères suivants :

```text
?origin=xxx
```

tant que le questionnaire est en cours d’édition, son URL contient le paramètre **[!UICONTROL __uuid]**, qui indique qu’il est en phase de test et qu’il n’est pas encore en ligne. Lorsque vous accédez au questionnaire via cette URL, les enregistrements créés ne sont pas pris en compte dans le tracking (rapports). L&#39;origine est alors forcée à la valeur **[!UICONTROL Adobe Campaign]**.

Pour plus d&#39;informations sur les paramètres d&#39;URL, consultez [Paramètres d&#39;URL de formulaire](../web/defining-web-forms-properties.md#form-url-parameters).

### Les rapports sur les questionnaires {#reports-on-surveys}

L’onglet Tableau de bord vous permet d’accéder aux rapports du questionnaire. Cliquez sur le nom d’un rapport pour l’afficher.

![Vue Rapports du tableau de bord de l&#39;enquête avec répartition des réponses, rapports Général, Documentation et Analyse des microsites](assets/s_ncs_admin_survey_report_doc.png)

La structure du questionnaire est synthétisée dans le rapport **[!UICONTROL Documentation]**.

Deux autres rapports sur les questionnaires Web sont également disponibles par défaut dans l&#39;onglet **[!UICONTROL Rapports]** des questionnaires : **[!UICONTROL Général]** et **[!UICONTROL Répartition des réponses]**.

* Général

  Ce rapport regroupe des informations générales sur le questionnaire : l&#39;évolution du nombre de réponses dans le temps, la répartition par origines et par langues.

  Exemple de rapport général :

  ![Rapport général avec date de début, nombre de réponses et diagramme de réponses dans le temps](assets/s_ncs_admin_survey_report_0.png)

* Répartition des réponses

  Ce rapport permet de consulter la répartition des réponses pour chaque question. Cette répartition n&#39;est disponible que pour les réponses fournies à des champs stockés dans des conteneurs de type **[!UICONTROL Question]**. Elle n&#39;est valable que pour les contrôles de sélection (pas de répartition sur les champs de type texte, par exemple).

  ![Rapport sur la répartition des réponses avec le nombre et le pourcentage de chaque réponse à une question](assets/s_ncs_admin_survey_report_2.png)

## Exporter les réponses {#exporting-answers}

Les réponses à un questionnaire peuvent être exportées dans un fichier externe afin d’être traitées ultérieurement. Vous avez le choix entre les deux méthodes suivantes :

1. Exporter les données d&#39;un rapport

   Pour exporter les données d&#39;un rapport, cliquez sur le bouton **[!UICONTROL Exporter]** et sélectionnez le format d&#39;export.

   Pour plus d&#39;informations sur l&#39;exportation des données de rapport, voir [Exporter un rapport](../../reporting/actions-on-reports.md#exporting-a-report).

1. Exporter les réponses

   Pour exporter les réponses, cliquez sur l&#39;onglet **[!UICONTROL Réponses]** du questionnaire et cliquez avec le bouton droit de la souris. Choisissez **[!UICONTROL Exporter...]**.

   ![Onglet Réponses avec toutes les réponses sélectionnées et le menu contextuel affichant l&#39;option Exporter](assets/s_ncs_admin_survey_logs_export_menu.png)

   Indiquez ensuite les informations à exporter et le fichier d’enregistrement.

   Vous pouvez configurer le contenu et le format du fichier de sortie dans l’assistant d’export.

   Ainsi, vous pouvez :

   * ajouter des colonnes supplémentaires dans le fichier de sortie et ainsi récupérer les informations stockées en base relatives au destinataire,
   * appliquer un formatage sur les données exportées,
   * sélectionner le format d&#39;encodage des informations dans le fichier.

   Si le questionnaire que vous souhaitez exporter contient plusieurs champs **[!UICONTROL Texte multi-lignes]** ou **[!UICONTROL Texte HTML]**, il doit être exporté au format **[!UICONTROL XML]**. Pour ce faire, sélectionnez ce format dans la liste déroulante du champ **[!UICONTROL Format de sortie]**, comme illustré ci-dessous :

   ![Assistant Exporter la liste avec le menu déroulant Format de sortie ouvert et XML sélectionné](assets/s_ncs_admin_survey_logs_export_xml.png)

   Cliquez sur **[!UICONTROL Démarrer]** pour lancer l&#39;export.

   >[!NOTE]
   >
   >Les exports de données et les étapes de leur configuration sont détaillés dans [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentation Campaign v8).

## Utiliser les données collectées {#using-the-collected-data}

Les informations collectées au travers des questionnaires en ligne peuvent être récupérées dans le cadre d&#39;un workflow de ciblage. Pour cela, utilisez la boîte **[!UICONTROL Réponses à un questionnaire]**.

Dans l’exemple suivant, nous allons proposer une offre web spécifique aux cinq destinataires ayant au moins deux enfants et ayant réalisé le meilleur score à un questionnaire en ligne. Les réponses à cette enquête sont les suivantes :

![Onglet Réponses d&#39;un questionnaire répertoriant chaque répondant avec le score, le nombre d&#39;enfants et le type de contact](assets/s_ncs_admin_survey_responses_wf_box_4.png)

Dans le workflow de ciblage, la boîte **[!UICONTROL Réponses à un questionnaire]** sera paramétrée comme suit :

![Zone Réponses à un questionnaire dans un workflow de ciblage, avec le questionnaire sélectionné et le lien pour sélectionner les colonnes à extraire](assets/s_ncs_admin_survey_responses_wf_box_1.png)

Sélectionnez le questionnaire concerné puis les données à extraire dans la section centrale de la fenêtre. Ici, il est nécessaire d’extraire au moins la colonne du score, car elle sera utilisée dans la boîte de partage afin de ne récupérer que les cinq meilleurs scores parmi les réponses fournies.

Indiquez les conditions de filtrage des réponses en cliquant sur le lien **[!UICONTROL Editer la requête...]**.

![Zone des réponses à l&#39;enquête avec une requête filtrant les réponses sur le nombre d&#39;enfants et un score supérieur à 50](assets/s_ncs_admin_survey_responses_wf_box_2.png)

Démarrez le workflow de ciblage. La requête récupère 8 destinataires.

![Menu contextuel de la transition des résultats du workflow avec l&#39;option Afficher la cible mise en surbrillance](assets/s_ncs_admin_survey_responses_wf_box_5.png)

Cliquez avec le bouton droit de la souris sur la transition sortante de la boîte de collecte pour les visualiser.

![Afficher la fenêtre de population répertoriant les 8 destinataires renvoyés par la requête de réponses à l&#39;enquête avec leurs scores](assets/s_ncs_admin_survey_responses_wf_box_6.png)

Positionnez ensuite dans le workflow une boîte de partage afin de ne récupérer que les 5 destinataires ayant obtenu le meilleur score.

Editez la boîte de partage pour la paramétrer :

* Sélectionnez d&#39;abord le schéma adéquat dans l&#39;onglet **[!UICONTROL Général]** avant de paramétrer le sous-ensemble :

  ![Onglet Général de la case à cocher avec Utiliser uniquement les données additionnelles sélectionnée, après la case Réponses à l&#39;enquête](assets/s_ncs_admin_survey_responses_wf_box_6b.png)

* Dans l&#39;onglet **[!UICONTROL Sous-ensembles]**, sélectionnez l&#39;option **[!UICONTROL Limiter les enregistrements sélectionnés]** puis cliquez sur le lien **[!UICONTROL Editer...]**.

  ![Onglet Sous-ensembles de la zone de partage avec l&#39;option Limiter les enregistrements sélectionnés et le lien Modifier](assets/s_ncs_admin_survey_responses_wf_box_7.png)

* Sélectionnez l&#39;option **[!UICONTROL Conserver les premiers suite à un tri]** et indiquez la colonne de tri. Cochez l&#39;option **[!UICONTROL Tri descendant]**.

  Assistant de limitation du nombre d&#39;enregistrements ![avec Conserver uniquement les premiers enregistrements après le tri et un tri décroissant sur Score](assets/s_ncs_admin_survey_responses_wf_box_8.png)

* Cliquez sur le bouton **[!UICONTROL Suivant]** et limitez le nombre d&#39;enregistrements à 5.

  ![Étape Limites du nombre d’enregistrements avec la taille maximale définie sur 5 et le bouton Terminer](assets/s_ncs_admin_survey_responses_wf_box_9.png)

* Cliquez sur **[!UICONTROL Terminer]** puis redémarrez le workflow pour valider le ciblage.

## Normaliser les données {#standardizing-data}

Il est possible de configurer des processus de normalisation dans Adobe Campaign pour les données collectées à l’aide d’alias. Il est alors possible de normaliser les données stockées en base : pour cela, vous devez définir des alias au niveau des énumérations dans lesquelles les informations pertinentes sont stockées. Découvrez comment **utiliser les énumérations** dans la [documentation d’Adobe Campaign v8 (console)](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/config/settings/enumerations){target=_blank}.