---
product: campaign
title: Saut (départ et arrivée)
description: Saut (départ et arrivée)
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: b96ebf8c-9846-44c3-bd9b-9d617e389b1c
TQID: 'https://experienceleague.adobe.com/-EMtfOTZ2xklfuPoQ9ORXe8YVOFTxYF197vrw3zT4D4'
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
source-wordcount: '188'
ht-degree: 63%
---
# Saut (départ et arrivée){#jump-start-point-and-end-point}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment appairer les sauts de point de départ et de point d&#39;arrivée et les identifier par numéro afin d&#39;améliorer la lisibilité d&#39;un diagramme complexe, en particulier d&#39;un diagramme avec des transitions croisées.

>[!ENDSHADEBOX]

Les objets graphiques de type **[!UICONTROL Saut]** sont utilisés pour améliorer la lisibilité d&#39;un diagramme complexe, notamment dans le cas où des transitions se croisent.

Les sauts sont des transitions sans flèches.

Ils vont d’une activité à l’autre, comme dans l’exemple suivant :

![Workflow où les sauts de point de départ remplacent les longues transitions vers deux sauts de point d&#39;arrivée alimentant une union et une déduplication.](assets/s_user_segmentation_jump_sample.png)

Pour chaque saut de type &quot;départ&quot;, un saut de type &quot;arrivée&quot; doit être positionné.

Vous pouvez insérer plusieurs points de départ et d’arrivée dans un même workflow. Ils sont identifiés par un numéro qui doit être saisi dans les paramètres :

![Activité Saut (point de départ) avec le champ Libellé et le champ Numéro de saut définis sur 1.](assets/s_user_segmentation_jump_in.png)

Afin d&#39;améliorer la lisibilité du diagramme, vous pouvez changer l&#39;image associée aux sauts afin d&#39;afficher le chiffre correspondant. Pour plus dʼinformations, consultez la section [Modification des images dʼactivité](change-activity-images.md).
