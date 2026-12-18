---
product: campaign
title: Carte thermique des workflows Campaign
description: Surveillez vos workflows avec la Carte thermique des workflows
feature: Workflows, Heatmap
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: aeb35076-2f0d-456d-8562-be69e7e902eb
TQID: 'https://experienceleague.adobe.com/7-PYfeX9J1RnXdjB4eTOBjZT2GMaYz6t3oi8o-ABoV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ee25c34b-ea50-427b-9369-ba0a160f7d70
    internal-label: HeatMap
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 82%
---
# Carte thermique des workflows {#workflow-heatmap}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment personnaliser et interpréter la Carte thermique des workflows en tant qu’administrateur de Campaign afin de pouvoir surveiller la charge de l’instance, planifier les workflows en conséquence et trouver les workflows les plus longs susceptibles de ralentir l’activité.

>[!ENDSHADEBOX]

La Carte thermique des workflows Campaign est une représentation graphique avec code-couleur de tous les workflows en cours d’exécution. Elle est disponible uniquement pour les **administrateurs de Campaign**.

## Prise en main de la Carte thermique des workflows {#about-the-workflow-heatmap}

En donnant un aperçu rapide du nombre de workflows simultanés, la carte thermique des workflows permet aux administrateurs de la plateforme Adobe Campaign de surveiller la charge de l&#39;instance et de planifier les workflows en conséquence.

Elle permet plus précisément aux administrateurs de la plateforme d’effectuer les opérations suivantes :

* afficher et analyser les workflows simultanés ;
* filtrer les workflows par durée pour déterminer ceux risquant de rencontrer des problèmes ;
* filtrer les activités par durée pour déterminer celles risquant de rencontrer des problèmes ;
* trouver facilement des workflows distincts et toutes les activités associées (avec leur durée) ;
* filtrer par type de workflow : [workflows techniques](technical-workflows.md) ou [workflows de campagne](campaign-workflows.md) ;
* rechercher un workflow spécifique à analyser.

>[!NOTE]
>
>Outre la **carte thermique des workflows**, vous pouvez créer un workflow qui vous permettra de surveiller le statut d’un ensemble de workflows et d’envoyer des messages récurrents aux superviseurs. Pour plus de détails, reportez-vous à la [section dédiée](workflow-supervision.md).

L’utilisation de la carte thermique des workflows demande une bonne maîtrise des concepts suivants : [Workflows](about-workflows.md), [Activités](activities.md) et [Bonnes pratiques relatives aux workflows](workflow-best-practices.md).

## Personnalisation de la Carte thermique des workflows {#using-the-heatmap}

>[!NOTE]
>
>Si aucune donnée n’est affichée dans la Carte thermique des workflows, cliquez sur le bouton **[!UICONTROL Charger les données]**.

1. Accédez à **[!UICONTROL Su]**, puis cliquez sur le lien **[!UICONTROL Carte thermique des workflows]** pour afficher la page **[!UICONTROL Carte thermique des workflows Campaign]**.

   ![Onglet Surveillance avec le lien Carte thermique des workflows sélectionné, ouverture de la grille Carte thermique des workflows Campaign.](assets/wkf_monitoring_path.png)

1. Cliquez sur le calendrier pour sélectionner un jour.

   Par défaut, la page affiche l’activité des workflows pour le jour en cours. Vous pouvez le modifier et sélectionner n’importe quel jour dans le passé.

   >[!NOTE]
   > 
   >Par défaut, le fuseau horaire de carte thermique du workflow est celui défini pour l’administrateur actuel ou l’administratrice actuelle. Vous pouvez vouloir le changer si, par exemple, vous ne vous trouvez pas dans la même zone géographique que les utilisateurs et utilisatrices marketing avec lesquels vous travaillez.

1. Cliquez sur le bouton **[!UICONTROL Filtres]**.

   ![Page Carte thermique des workflows Campaign avec le bouton Filtres en surbrillance en regard de l&#39;aide et Charger les données.](assets/wkf_monitoring_filters.png)

1. Utilisez le curseur pour définir la durée minimale de 0 seconde à 1 heure. Vous pouvez ainsi rechercher uniquement des workflows exécutés pendant plus d’un certain nombre de secondes ou de minutes.

   ![Panneau Filtres de carte thermique avec le curseur de durée minimale défini sur 30 minutes, au-dessus des champs Workflows et Type de workflow.](assets/wkf_monitoring_filters_duration.png)

1. Vous pouvez également sélectionner un workflow spécifique dans la liste déroulante **[!UICONTROL Workflows]**.

   ![Liste déroulante des workflows dans les filtres de carte thermique affichant tous les workflows, le nettoyage de la base de données, les prévisions et autres.](assets/wkf_monitoring_filters_workflows.png)

   >[!NOTE]
   >
   >Le filtre **[!UICONTROL Durée min]** est appliqué. Si vous ne parvenez pas à trouver un workflow spécifique, réinitialisez la durée minimale à 0 afin que tous les workflows soient affichés dans la liste.

1. Vous pouvez également appliquer un filtre selon le **[!UICONTROL Type de workflow]** :

   * **[!UICONTROL Technique]** : seuls les [workflows techniques intégrés](technical-workflows.md) et les [workflows de gestion de données](targeting-workflows.md#data-management) s’affichent.
   * **[!UICONTROL Marketing]** : seuls les workflows associés à une campagne marketing, appelés [workflows de campagne](campaign-workflows.md), s&#39;affichent.

1. Pour rechercher un workflow spécifique par nom, vous pouvez également utiliser le champ **[!UICONTROL Filtre de nom de workflow]**.

1. Si vous avez édité certains workflows entre temps, cliquez sur le bouton **[!UICONTROL Recharger les données]** pour actualiser les données affichées dans la grille.

## Interprétation de la Carte thermique des workflows {#reading-the-heatmap}

La Carte thermique des workflows Campaign est une grille qui se lit naturellement en commençant en haut à gauche pour terminer en bas à droite. Il est possible de trouver les &quot;zones chaudes&quot; avec un code-couleur allant du vert au rouge.

* Les cellules d&#39;un rouge plus foncé correspondent aux périodes pendant lesquelles un grand nombre de workflows s&#39;exécutent simultanément.
* Les cellules grises correspondent aux périodes pendant lesquelles aucun workflow ne s&#39;exécute.

Pour découvrir comment le code-couleur est appliqué et comment parcourir la carte thermique, cliquez sur le bouton **[!UICONTROL Aide]**.

![Le panneau d&#39;aide Carte thermique répertorie les commandes de clavier et la légende de couleur, du vert pour 1 workflow au rouge pour 50.](assets/wkf_monitoring_legend.png)

Chaque ligne représente une heure de la journée et chaque cellule, 5 minutes de cette heure.

La grille affiche tous les workflows exécutés à la même heure pour chacune de ces périodes de 5 minutes.

Dans l’exemple ci-dessous, entre 8 h et 8 h 05, trois workflows sont en cours d’exécution (quelle que soit leur durée individuelle) :

![Grille de carte thermique avec la ligne 08h, la cellule de colonne 00m mise en surbrillance, affichant trois workflows exécutés entre 8h et 8h05.](assets/wkf_monitoring_ex_8am.png)

1. Cliquez sur une cellule en couleur pour afficher les détails de tous les workflows simultanés exécutés pendant cette période.

   ![Carte thermique avec la cellule 08h sélectionnée et un tableau répertoriant les trois workflows simultanés avec l’activité et la durée.](assets/wkf_monitoring_details.png)

   Toutes les activités de chaque workflow sont répertoriées, avec leur durée.

1. Cliquez sur l&#39;identifiant ou le nom d&#39;un workflow pour l&#39;ouvrir directement.
1. Pour revenir à la vue **[!UICONTROL Carte thermique des workflows Campaign]**, cliquez sur le bouton **[!UICONTROL Accueil]**.

## Cas pratiques : utiliser la Carte thermique pour prendre des mesures {#use-cases--using-the-heatmap-to-take-actions}

La Carte thermique des workflows Campaign peut s&#39;avérer utile dans deux principaux scénarios.

### Réduction du nombre de workflows simultanés {#reducing-the-number-of-concurrent-workflows}

En tant qu&#39;administrateur de Campaign, la carte thermique des workflows peut vous aider à analyser la charge de l&#39;instance et à planifier les workflows existants ou nouveaux aux moments appropriés.

1. Dans la vue **[!UICONTROL Carte thermique des workflows Campaign]**, cliquez sur le bouton **[!UICONTROL Filtres]**.
1. Définissez la durée sur quelques secondes ou minutes.
1. Excluez les workflows les plus courts n&#39;étant pas significatifs en augmentant le filtre de durée.

   ![Les filtres de carte thermique avec le curseur de durée minimale défini sur 3 minutes (189 secondes) pour exclure les workflows les plus courts.](assets/wkf_monitoring_short_duration.png)

1. Examinez les résultats pour analyser la charge de l&#39;instance, puis prenez les mesures adéquates :

   * Si vous rencontrez des problèmes de performances et si une ou plusieurs cellules rouges sont affichées dans la grille, pensez à modifier les heures de début de plusieurs workflows. Demandez aux utilisateurs et utilisatrices marketing de déplacer manuellement les workflows des périodes occupées (« chaudes ») vers des créneaux horaires plus disponibles. Cela devrait maintenir un niveau d’activité stable tout au long de la journée.
   * Pour éviter les pics et la surcharge de l’instance, examinez la carte thermique avant de planifier de nouveaux workflows et choisissez le meilleur horaire. Tenez compte des intervalles de temps correspondant aux cellules grises ou vertes de la grille pour démarrer de nouveaux workflows.

### Recherche des workflows de longue exécution ayant un impact sur les performances {#finding-long-running-workflows-that-impact-performance}

En tant qu&#39;administrateur de Campaign, la carte thermique des workflows vous permet de trouver les workflows les plus longs pouvant ralentir l&#39;activité.

1. Dans la vue **[!UICONTROL Carte thermique des workflows Campaign]**, cliquez sur le bouton **[!UICONTROL Filtres]**.
1. Définissez la durée sur 1 heure.

   ![Filtres de carte thermique avec le curseur de durée minimale défini sur une durée maximale d&#39;une heure (3 600 secondes).](assets/wkf_monitoring_long_duration.png)

1. Incluez d&#39;autres résultats en diminuant le filtre **[!UICONTROL Durée min.]**.
1. Examinez les résultats pour trouver les workflows les plus longs, susceptibles d&#39;avoir un impact plus important sur les ressources du serveur et de la base de données (CPU, RAM, réseau, IOPS, etc.).
1. Prenez les mesures adéquates :

   * Conseillez aux utilisateurs marketing de scinder les workflows les plus longs afin de réduire la durée de traitement.
   * Effectuez une analyse plus approfondie de workflows et d&#39;activités spécifiques (JavaScript, import, export, etc.) pour isoler les problèmes et les résoudre plus facilement.

## Utilisation de la Carte thermique pour une meilleure planification des workflows {#example--using-the-heatmap-to-improve-workflow-planning}

L&#39;exemple ci-dessous montre comment rendre la planification plus efficace et améliorer les performances grâce à l&#39;utilisation de la Carte thermique des workflows d&#39;Adobe Campaign.

Dans ce cas, de nombreux utilisateurs et utilisatrices se plaignent des performances des workflows. Vous devez rechercher ce qui ralentit l’activité et comment résoudre le problème.

1. Accédez à **[!UICONTROL Suivi]**, puis cliquez sur le lien **[!UICONTROL Workflows]** pour afficher la page **[!UICONTROL Carte thermique des workflows Campaign]**.
1. Définissez le filtre **[!UICONTROL Durée min.]** sur 5 minutes.
1. Définissez le filtre **[!UICONTROL Type de workflow]** sur **[!UICONTROL Marketing]**.
1. Dans la grille de la carte thermique, notez les points suivants :

   ![Grille de carte thermique sans filtre de durée, avec un pic de 50 workflows sur la ligne des 10 heures et quelques cellules après 14 heures.](assets/wkf_monitoring_without.png)

   * 50 workflows de campagne de longue durée (plus de 5 minutes) sont exécutés à 10h00.
   * La plupart d&#39;entre eux ont un statut en attente (par défaut, la limite de la simultanéité est définie sur 20).
   * Les workflows en attente doivent être redémarrés manuellement tous les jours.
   * Les performances sont faibles.

1. Au lieu d&#39;avoir 50 workflows commençant à 10h00, répartissez les heures de début de manière uniforme sur le reste de la journée.
1. Retournez dans la page **[!UICONTROL Carte thermique des workflows Campaign]**, puis cliquez sur le bouton **[!UICONTROL Recharger les données]**.
1. Notez maintenant les points suivants :

   ![Grille de carte thermique avec le filtre de durée appliqué, affichant une distribution différente avec le pic réduit à 18 workflows.](assets/wkf_monitoring_with.png)

   * Seuls 18 workflows de campagne de longue durée s&#39;exécutent toujours à 10h00.
   * Aucun workflow n&#39;est en attente (la limite de la simultanéité est toujours définie sur 20).
   * Les heures de début des workflows sont uniformément réparties tout au long de la journée.
   * Aucun utilisateur ne se plaint de problèmes de performances.
