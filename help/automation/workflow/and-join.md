---
product: campaign
title: Rendez-vous
description: Rendez-vous
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: c70a106d-3518-4eac-9944-6f7c93d85bac
TQID: 'https://experienceleague.adobe.com/1ChXl3Rlm93ftFFaD7Z-PcoO7CwUcxRHm2JdCFzIOZs'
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
source-wordcount: '252'
ht-degree: 74%
---
# Rendez-vous{#and-join}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment une jointure AND déclenche sa transition sortante lorsque toutes les transitions entrantes sont activées et comment son ensemble principal est choisi, afin que vous puissiez confirmer que certaines activités sont terminées avant que le workflow ne se poursuive.

>[!ENDSHADEBOX]

Une jointure ne déclenche sa transition sortante qu’une fois toutes les transitions entrantes activées, lorsque toutes les activités précédentes sont donc terminées. Cela vous permet de vous assurer que certaines activités sont bien terminées avant de continuer l’exécution du workflow.

Par exemple, vous pouvez utiliser une activité Rendez-vous dans le cadre de la création de contenu et de l’automatisation de l’envoi de diffusions, afin de vous assurer qu’une diffusion n’est lancée qu’une fois les étapes d’interrogation de cible et de mise à jour du contenu terminées. Un cas pratique dédié est disponible dans

![Workflow dans lequel un branchement exécute une requête et une gestion de contenu en parallèle dans une jointure AND avant la diffusion.](assets/and-join-usage.png)

>[!NOTE]
>
>Notez que les transitions entrantes configurées avec des dimensions de ciblage différentes ne peuvent pas être jointes ensemble à l’aide d’une activité **[!UICONTROL Rendez-vous]**.

La population transmise en sortie de l&#39;activité est déterminée par le choix d&#39;un ensemble principal parmi les transitions entrantes dans l&#39;activité.

La transition sortante ne peut contenir que l’une des populations de la transition entrante. Si l’activité n’est pas configurée, la transition sortante sélectionnera l’une des populations entrantes de manière aléatoire.

>[!CAUTION]
>
>Dans le cas des activités de type **Rendez-vous**, les variables sont fusionnées. Toutefois, si une même variable est définie deux fois, il y a conflit et la valeur reste indéterminée. Pour plus d&#39;informations, consultez la section [Variables d&#39;événement](javascript-scripts-and-templates.md#event-variables).
