---
product: campaign
title: Surveiller les workflows techniques
description: Surveiller les workflows techniques
feature: Workflows
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: 8524d916-8af7-4641-b047-9c348f1017fd
TQID: 'https://experienceleague.adobe.com/xGSqzmm1kxKvSViuqdN0a-AwIuDxnNjWBHwH1bwAXtU'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '571'
ht-degree: 87%
---
# Surveiller les workflows techniques {#monitoring-technical-workflows}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser le tableau de bord de surveillance des instances, vérifier les workflows techniques, configurer la supervision des workflows et planifier et automatiser la surveillance afin d&#39;améliorer l&#39;efficacité et de réduire les frais généraux des ressources.

>[!ENDSHADEBOX]

Les workflows techniques ont besoin d&#39;être surveillés, et des mesures doivent être prises en cas d&#39;échec.

## Tableau de bord de supervision de l’instance {#instance-monitoring-dashboard}

Le tableau de bord de surveillance de l’instance est accessible à partir de l’onglet **[!UICONTROL Supervision]**.

![Tableau de bord de surveillance des instances avec la liste des processus, les workflows et les diffusions ayant échoué et les liens des indicateurs système](assets/monitoring_technical_workflows1.png)

Dans Indicateurs système et fichiers core, vérifier qu’aucun indicateur n’est surligné en rouge. Si c’est le cas et que certains le sont :

* Vérifiez que les traitements nécessaire sont toujours en cours d&#39;exécution,
* Vérifiez qu&#39;aucun des traitement n&#39;est trop vieux,
* Vérifiez que les fichiers de log des différents traitements ne contiennent pas d&#39;erreurs graves ou récurrentes.

## Workflows techniques {#technical-workflows}

Les workflows techniques sont disponibles via **[!UICONTROL Administration]** > **[!UICONTROL Exploitation]** > **[!UICONTROL Workflows techniques]**.

Selon le workflow technique, suivez les étapes détaillées ci-après pour vérifier que tout fonctionne comme prévu.

Pour comprendre la fonction de chaque workflow technique, consultez cette [section](technical-workflows.md).

Pour le **[!UICONTROL Workflow de nettoyage de la base de données (« cleanup »)]** :

Consultez le journal des logs pour vérifier que le temps écoulé reste relativement constant et n’affecte pas d’autres workflows.

Pour le **[!UICONTROL Workflow de tracking (« tracking »)]** :

Vérifiez que le workflow de Tracking s&#39;exécute comme prévu (une fois par heure par défaut) et que le journal des logs n&#39;indique pas d&#39;erreurs récurrentes. Voir à ce propos cette [section](delivery.md).

Pour la **[!UICONTROL Mise à jour de la délivrabilité (« deliverabilityUpdate »)]** :

1. Vérifiez que le workflow **[!UICONTROL Mise à jour délivrabilité]** s’exécute et se termine correctement tous les jours.
1. Dans le journal des logs, vérifiez que les règles sont mises à jour régulièrement.

Pour le **[!UICONTROL Processus de campagne (&#39;operationMgt&#39;, &#39;deliveryMgt&#39;, ...)]** :

1. Examinez tous les workflows situés sous le dossier **[!UICONTROL Processus de campagne.]** Voir à ce propos [cette page](technical-workflows.md).
1. Vérifiez que les workflow s&#39;exécutent comme prévu et que le journal des logs n&#39;indique pas d&#39;erreurs récurrentes.

## Supervision de workflow {#workflow-supervision}

Le groupe **[!UICONTROL Superviseurs de workflow]** doit contenir des opérateurs devant être tenus informés des échecs et pouvant réagir à temps.

![Onglet Général des propriétés du workflow avec les superviseurs de workflow sélectionnés dans le champ Superviseur(s)](assets/monitoring_technical_workflows3.png)

En cas de problème, une alerte doit être générée et envoyée au bon groupe.

Vérifiez que chaque opérateur a une adresse email valide.

Tous les workflows devant être en état d’exécution pour que la plateforme soit opérationnelle (tels que les imports de données) doivent être déclarés comme des workflows de « Production » (case à cocher) et apparaître en gras.

## Liste de maintenance des workflows {#workflow-maintenance-list}

Tous les workflows techniques personnalisés doivent être documentés dans une feuille de travail contenant :

* Le nom et l&#39;emplacement du workflow.
* L&#39;objectif.
* La planification et les dépendances.
* L&#39;opérateur en charge de la surveillance.
* Des consignes sur les mesures à adopter en cas d&#39;erreur.

![Feuille de calcul de maintenance répertoriant chaque fréquence de workflow, début, durée, dossier, nom, degré de criticité et dépendances](assets/monitoring_technical_workflows4.png)

## Planification et automatisation de la surveillance {#planning-and-automation-of-monitoring}

La surveillance des workflows de planification améliore son efficacité. Certaines tâches doivent avoir lieu tous les jours, alors que d’autres sont nécessaires une fois par semaine ou une fois par mois.

Le fait de sauvegarder les workflows dans des dossiers nommés en fonction de leur récurrence et triés par planning d’exécution augmente l’efficacité de la surveillance.

L’automatisation de la surveillance permet d’économiser des ressources et garantit la planification des tâches à une fréquence appropriée.

Il est possible de construire un workflow de surveillance qui enverra un e-mail lorsque certaines tâches échouent ou lorsqu’une table critique devient trop volumineuse.

Il est possible de créer une vue permettant de surveiller tous les workflows d&#39;une même zone fonctionnelle ou d&#39;un même système.

Il est également possible d&#39;utiliser la fonctionnalité de traitement ou de rapport Adobe Campaign pour construire une documentation à la demande et toujours à jour.
