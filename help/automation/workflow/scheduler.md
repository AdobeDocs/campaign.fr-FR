---
product: campaign
title: Planificateur
description: En savoir plus sur l’activité de workflow de planificateur
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ed70d2d3-251e-4ee8-84d4-73ad03e8dd35
TQID: 'https://experienceleague.adobe.com/QFp1owJ-ko4nfjjyAyc0pBWsWpMzSmjULhLziXQzWR0'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '516'
ht-degree: 68%
---
# Planificateur {#scheduler}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment appliquer les bonnes pratiques du planificateur, telles que la limitation de la fréquence pour éviter une dégradation des performances du système et une congestion de la base de données, et configurez la fréquence d&#39;activation et la période de validité de l&#39;activité Planificateur.

>[!ENDSHADEBOX]

Le **Planificateur** est une tâche persistante qui active sa transition aux moments spécifiés par son planning.

L&#39;activité **[!UICONTROL Planificateur]** est à considérer comme un départ planifié. Les règles de positionnement de l&#39;activité dans le diagramme sont les mêmes que pour l&#39;activité **[!UICONTROL Début]**. L&#39;activité ne doit jamais comporter de transition entrante.

## Bonnes pratiques {#best-practices}

**Redémarrer le workflow après avoir modifié la programmation du planificateur** : lorsque vous modifiez l’heure planifiée de l’activité **[!UICONTROL Planificateur]**, il est important de redémarrer le workflow. Cette opération est nécessaire pour que le workflow s’exécute aux heures mises à jour. Sans redémarrage, le workflow continuera à s’exécuter selon l’ancien planning.

**Limiter la fréquence du planificateur** : évitez de planifier des workflows pour qu’ils s’exécutent plus fréquemment que toutes les 15 minutes. Les exécuter plus souvent peut dégrader les performances du système et entraîner une congestion des bases de données.

**Utiliser un planificateur par branche** : chaque branche de votre workflow ne doit comporter qu’une seule activité **[!UICONTROL Planificateur]**. Pour plus d’informations sur les bonnes pratiques relatives à l’utilisation des activités dans les workflows, consultez la page [Bonnes pratiques relatives aux workflows](workflow-best-practices.md#using-activities).

**Empêcher les exécutions simultanées de workflows** : si un workflow est déclenché par un planificateur, gardez à l’esprit que plusieurs instances du workflow peuvent s’exécuter en même temps. Par exemple, si un planificateur déclenche le workflow toutes les heures, mais que l’exécution du workflow dure plus d’une heure, vous pourriez vous retrouver avec des exécutions qui se chevauchent.Pour éviter cela, pensez à configurer des vérifications pour empêcher plusieurs exécutions simultanées. [Découvrez comment empêcher l’exécution simultanée de plusieurs workflows](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions).

**Prendre en compte les transitions retardées** : les transitions déclenchées par le planificateur peuvent être retardées si le workflow exécute des tâches de longue durée (comme les imports) ou si le module wfserver a été temporairement arrêté. Pour atténuer ce problème, limitez les heures d’activation du planificateur afin de vous assurer que les tâches s’exécutent dans une période définie.

## Paramétrage de l’activité Planificateur {#configuring-scheduler-activity}

Le planificateur définit le planning d&#39;activation de la transition. Pour le paramétrer, double-cliquez sur l&#39;objet graphique, puis cliquez sur **[!UICONTROL Changer…]**

![Boîte de dialogue de l’activité Planificateur avec le bouton Modifier utilisé pour définir la fréquence d’exécution](assets/s_user_segmentation_scheduler.png)

Un assistant permet de définir la fréquence et la période de validité de l&#39;activité. Les étapes de configuration sont les suivantes :

1. Sélectionnez la fréquence d&#39;activation et cliquez sur **[!UICONTROL Suivant]**.

   ![Assistant de modification de planning, type de fréquence Select : plusieurs fois par jour, quotidien, hebdomadaire, mensuel, une fois](assets/s_user_segmentation_scheduler2.png)

1. Indiquez les heures et jours d’activation. Les paramètres de cette étape dépendent de la fréquence sélectionnée à l’étape précédente. Si vous choisissez de lancer l’activité plusieurs fois par jour, les options de configuration seront les suivantes :

   ![Assistant de modification de planning, plusieurs fois par jour : sélection des heures pour les heures sélectionnées et sélection des jours avec les jours de la semaine](assets/s_user_segmentation_scheduler3.png)

1. Définissez la période de validité du planning ou indiquez le nombre de fois où il sera exécuté.

   ![Assistant de modification de planification, Période de validité : validité permanente, dates de début et de fin de validité ou Nombre maximal d&#39;itérations](assets/s_user_segmentation_scheduler4.png)

1. Vérifiez le paramétrage et cliquez sur le bouton **[!UICONTROL Terminer]** pour l&#39;enregistrer.

   ![Assistant de modification de planning, Résumé : description du planning et liste des heures de lancement suivantes, avec le bouton Terminer](assets/s_user_segmentation_scheduler5.png)
