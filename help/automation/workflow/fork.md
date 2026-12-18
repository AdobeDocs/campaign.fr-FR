---
product: campaign
title: Branchement
description: En savoir plus sur l'activité de workflow Branchement
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 7b94776c-2478-4e12-82a6-c94be12e7e22
TQID: 'https://experienceleague.adobe.com/QdPwfYOVGD1YUdYSyTNHzvbTcg6WRwEprcYGjTXU-ls'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 87%
---
# Branchement{#fork}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer l’activité Branchement, associer ses transitions sortantes à l’aide d’une jointure AND et segmenter le résultat d’une requête afin de pouvoir exécuter plusieurs activités indépendamment au sein du même workflow.

>[!ENDSHADEBOX]

Vous pouvez utiliser l’activité **[!UICONTROL Branchement]** pour créer plusieurs transitions sortantes et exécuter plusieurs activités indépendamment au sein d’un même workflow.

>[!IMPORTANT]
>
>Les transitions sortantes que vous ajoutez après une activité **[!UICONTROL Branchement]** ne s’exécutent pas simultanément. Ce comportement peut avoir un impact sur les performances du workflow. Utilisez l’activité **[!UICONTROL Branchement]** si vous devez exécuter plusieurs activités indépendamment. Vous pouvez éventuellement relier les activités sortantes avant la partie suivante du workflow.

Pour configurer une activité **[!UICONTROL Branchement]** et ses activités associées, procédez comme suit :

1. Ouvrez l’activité **[!UICONTROL Branchement]** et définissez le nom et le libellé des transitions sortantes.

   ![Activité Branchement avec quatre transitions et la fenêtre Transition utilisée pour modifier le nom et le libellé de la transition 4.](assets/s_user_segmentation_fork.png)

1. Ouvrez chaque transition sortante et configurez-la.
1. Si vous le souhaitez, ajoutez une activité AND-join pour relier les transitions sortantes. [En savoir plus](and-join.md).

   La partie suivante du workflow s’exécute uniquement à la fin des transitions sortantes reliées.

## Exemple : segmentation

Dans cet exemple, différents e-mails sont envoyés à différents groupes de population. Une activité **[!UICONTROL Branchement]** est utilisée après une requête pour effectuer deux actions en parallèle :

* Enregistrer le résultat de la requête
* Segmenter le résultat pour envoyer plusieurs diffusions

  ![L’activité branchement suit l’intersection de deux requêtes et précède une activité de mise à jour de liste et de partage.](assets/wkf_fork_example.png)

Le workflow comprend les activités suivantes :

1. Activité **[!UICONTROL Requête]**

   Deux groupes de population sont sélectionnés : femmes et Parisiennes.

1. Activité **[!UICONTROL Intersection]**

   L’intersection des résultats de la requête, c’est-à-dire les femmes parisiennes, est sélectionnée.

1. Activité **[!UICONTROL Branchement]**

   La population calculée est enregistrée et, en parallèle, segmentée en deux groupes :

   1. Parisiennes de 18 à 40 ans
   1. Parisiennes de plus de 40 ans

1. Activité **[!UICONTROL Diffusion]**

   Un e-mail différent est envoyé à chaque groupe de population.

## Cas d’utilisation : envoyer un e-mail d’anniversaire

Un e-mail récurrent est envoyé à une liste de destinataires le jour de leur anniversaire. Une activité **[!UICONTROL Branchement]** est utilisée pour inclure les destinataires nés un 29 février sur une année bissextile. [En savoir plus](send-a-birthday-email.md) sur ce cas d’utilisation.

![L’activité branchement suit une activité de test et précède deux activités de requête.](assets/birthday-workflow_usecase_1.png)

## Cas d’utilisation : automatiser le contenu avec un workflow


Vous pouvez ensuite configurer chaque transition sortante, puis les associer à l&#39;aide d&#39;une activité [Rendez-vous](and-join.md), si nécessaire. Ainsi, le reste du workflow ne s&#39;exécutera qu&#39;une fois les transitions sortantes de l&#39;activité **[!UICONTROL Branchement]** terminées.

## Rubriques connexes

* [Activité AND-join](and-join.md)
* [Cas d’utilisation : e-mail d’anniversaire](send-a-birthday-email.md)
