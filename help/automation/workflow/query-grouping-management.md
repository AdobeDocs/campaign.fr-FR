---
product: campaign
title: Exécuter des requêtes avec gestion des regroupements
description: Découvrez comment exécuter des requêtes avec gestion des regroupements.
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 6fc4ef67-5d75-4c8c-8bcc-41e3ed155ca2
TQID: 'https://experienceleague.adobe.com/-OBJg0XeJowHsyunWoCdl6K434cs-p08xMFRKJmz--4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '425'
ht-degree: 71%
---
# Requête avec gestion des regroupements {#querying-using-grouping-management}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ouvrir le requêteur générique, sélectionner les colonnes de sortie avec un nombre de clés primaires et appliquer Grouper par + Ayant afin de pouvoir regrouper les données et sélectionner ce qui a été groupé.

>[!ENDSHADEBOX]

Vous allez effectuer une requête pour retrouver les domaines d&#39;email ciblés plus de 30 fois au cours de diffusions précédentes.

* Quelle table doit-on sélectionner ?

  Table des personnes destinataires (nms:recipient).

* Quels sont les champs à sélectionner en colonne de sortie ?

  Domaine de l&#39;email et clé primaire (avec un comptage).

* Groupement des données ?

  En fonction du domaine d&#39;email avec un comptage des clés primaires supérieures à 30. Cette opération s’effectue avec l’option **[!UICONTROL Group by + Having]**. **[!UICONTROL Group by + Having]** sert à effectuer un groupement (&quot;group by&quot;) et une sélection de ce qui a été groupé (&quot;having&quot;).

Pour réaliser cet exemple, les étapes sont les suivantes :

1. Ouvrez le **[!UICONTROL Requêteur générique]** et choisissez la table Personnes destinataires (**nms:recipient**).

   ![Écran de type document du requêteur générique avec Destinataires (nms) sélectionnés.](assets/query_editor_02.png)

1. Dans la fenêtre **[!UICONTROL Données à extraire]**, sélectionnez les champs **[!UICONTROL Domaine de l’email]** et **[!UICONTROL Clé primaire]**. Faites un comptage du champ **[!UICONTROL Clé primaire]**.

1. Sélectionnez la zone **[!UICONTROL Gérer les groupements (GROUP BY + HAVING)]**.

   ![Données à extraire de l&#39;écran avec les colonnes Domaine de l&#39;e-mail et Nombre (clé primaire), gérer les regroupements (GROUP BY + HAVING) cochés.](assets/query_editor_nveau_29.png)

1. Dans la fenêtre **[!UICONTROL Tris]**, ordonnez les domaines d&#39;email en tri descendant. Pour cela, cochez **[!UICONTROL Oui]** dans la colonne **[!UICONTROL Tri descendant]**. Cliquez sur **[!UICONTROL Suivant]**.

   ![Écran de tri avec le domaine d&#39;e-mail trié affichant les colonnes de tri Trier et Descendant.](assets/query_editor_nveau_70.png)

1. Dans **[!UICONTROL Filtrage des données]**, sélectionnez **[!UICONTROL Critères de filtrage]**. Accédez à la fenêtre **[!UICONTROL Éléments de la cible]** et cliquez sur **[!UICONTROL Suivant]**.
1. Dans la fenêtre **[!UICONTROL Groupement des données]**, sélectionnez le **[!UICONTROL Domaine de l’email]** en cliquant sur **[!UICONTROL Ajouter]**.

   C&#39;est dans cette fenêtre que s&#39;opère le regroupement (GROUP BY) : cette fenêtre ne s&#39;affiche que si l&#39;option **[!UICONTROL Gérer les groupements (GROUP BY + HAVING)]** a été sélectionnée.

   ![Écran de regroupement des données répertoriant le domaine de l&#39;e-mail (@domain) comme colonne de groupe pour la clause GROUP BY.](assets/query_editor_blocklist_04.png)

1. Dans la fenêtre **[!UICONTROL Condition de groupement]**, indiquez un comptage de la clé primaire supérieur à 30. Ainsi, seuls les domaines d&#39;email ciblés plus de 30 fois seront retournés en résultat.

   Cette fenêtre s&#39;affiche si la case **[!UICONTROL Gérer les groupements (GROUP BY + HAVING)]** a été cochée au préalable : c&#39;est là que le résultat du groupement est filtré (HAVING).

   ![Écran de condition de regroupement avec count(clé primaire) supérieur à 30 pour la clause HAVING.](assets/query_editor_blocklist_05.png)

1. Dans la fenêtre **[!UICONTROL Formatage des données]**, cliquez sur **[!UICONTROL Suivant]** : aucun formatage n&#39;est nécessaire dans cet exemple.
1. Dans la fenêtre de prévisualisation des données, cliquez sur **[!UICONTROL Lancer la prévisualisation des données]** : ici, neuf domaines d&#39;emails différents ciblés plus de 30 fois sont retournés en résultat.

   ![Écran de prévisualisation des données renvoyant deux domaines d&#39;e-mail après le démarrage de la prévisualisation.](assets/query_editor_blocklist_06.png)
