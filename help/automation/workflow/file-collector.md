---
product: campaign
title: Collecteur de fichiers
description: En savoir plus sur l’activité de workflow de collecteur de fichiers
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 614becf7-4cbf-40f9-a1b1-06efa054bfd9
TQID: 'https://experienceleague.adobe.com/7fxaGcRPnb0Q3FqBkIA4da9ksKnGDDZ4ALVTGdGsKq0'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 88%
---
# Collecteur de fichiers{#file-collector}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer l&#39;activité Collecteur de fichiers, gérer les erreurs et traiter les fichiers de manière séquentielle dans une boucle afin de surveiller l&#39;arrivée des fichiers dans un répertoire et d&#39;activer une transition pour chaque fichier reçu.

>[!ENDSHADEBOX]

Le **Collecteur de fichiers** surveille l’arrivée d’un ou plusieurs fichiers dans un répertoire et active sa transition pour chacun des fichiers reçus. Pour chaque événement, une variable **[!UICONTROL filename]** contient le nom complet du fichier reçu. Les fichiers collectés sont déplacés vers un autre répertoire à des fins d’archivage et pour s’assurer qu’ils ne sont comptabilisés qu’une seule fois.

Par défaut, le collecteur de fichiers est une tâche persistante testant la présence de fichiers aux heures spécifiées par le planning.

Les fichiers doivent se trouver sur le serveur sur lequel s’exécute le module wfserver qui prend en charge ce workflow. Si plusieurs modules wfserver sont déployés sur une même instance, il faut spécifier soit l’affinité des activités utilisant ces fichiers, soit l’affinité globale du workflow.

## Propriétés {#properties}

Le premier onglet de l’activité du **[!UICONTROL Collecteur de fichiers]** vous permet de sélectionner le répertoire source et, si nécessaire, de filtrer les fichiers collectés. Les autres onglets sont présentés dans la section [Réception d’emails](inbound-emails.md) (onglets **[!UICONTROL Planning]** et **[!UICONTROL Expiration]**).

![Onglet Répertoire du collecteur de fichiers avec les options Répertoire, Filtrer et Arrêter dès qu&#39;un fichier a été traité](assets/file_collect_edit.png)

1. **Récupération des fichiers**

   * **[!UICONTROL Répertoire]**

     Répertoire contenant le ou les fichiers à télécharger. Ce répertoire doit être créé au préalable sur le serveur : s’il n’existe pas, une erreur est générée.

   * **[!UICONTROL Filtre]**

     Seuls les fichiers correspondant à ce filtre sont pris en compte. Les autres fichiers dans le répertoire sont ignorés. Si le filtre est vide, tous les fichiers dans le répertoire sont pris en compte. Exemples de filtre : **&#42;.zip**, **import-&#42;.txt**.

   * **[!UICONTROL Terminer dès qu&#39;un fichier est traité]**

     Si cette option est activée, la tâche se termine après la réception du premier fichier. Si plusieurs fichiers correspondant au filtre sont présents dans le répertoire, un seul sera pris en compte. Cette option garantit qu’un seul événement sera envoyé. Le fichier pris en compte est le premier de la liste par ordre alphabétique.

     Dans le cas d&#39;une activité non planifiée, si aucun fichier correspondant au filtre n&#39;est trouvé dans le répertoire spécifié et si l&#39;option **[!UICONTROL Traiter l&#39;absence de fichier]** n&#39;est pas activée, une erreur est générée.

   * **[!UICONTROL Planning d&#39;exécution]**

     Détermine la fréquence de vérification de la présence des fichiers via les paramétres de l&#39;onglet **[!UICONTROL Planning]**.

1. **Traitement des erreurs**

   Les deux options suivantes sont disponibles :

   * **[!UICONTROL Traiter l&#39;absence de fichier]**

     Cette option fait apparaître une transition particulière qui sera activée à chaque vérification de présence de fichier si aucun fichier correspondant au filtre n&#39;est trouvé dans le répertoire spécifié.

     Si la tâche n&#39;est pas planifiée, cette transition sera activée une seule fois.

   * **[!UICONTROL Traiter les erreurs]**

     Cette option fait apparaître une transition spéciale, à activer si une erreur est générée. Dans ce cas, le workflow ne passe pas au statut d’erreur et son exécution se poursuit.

     Les erreurs prises en compte sont les erreurs du système de fichiers (impossible de déplacer un fichier, impossible d&#39;accéder au répertoire, etc.).

     Cette option ne traite pas les erreurs liées au paramétrage de l&#39;activité, c&#39;est-à-dire des valeurs invalides.

1. **Historisation**

   Voir l’étape **[!UICONTROL Historisation des fichiers]** de la section [Téléchargement Web](web-download.md).

L&#39;ordre de traitement des fichiers ne peut être déterminé. Pour traiter séquentiellement un ensemble de fichier, il faut utiliser l&#39;option **[!UICONTROL Terminer dès qu&#39;un fichier est traité]** et faire une boucle. Dans ce cas, les fichiers seront traités par ordre alphabétique. L&#39;option **[!UICONTROL Traiter l&#39;absence de fichier]** permet de terminer l&#39;itération.

![Boucle du workflow de l&#39;import vers le collecteur de fichiers, avec une activité Alerte sur la transition Aucun fichier](assets/file_collect_loop.png)

## Paramètres de sortie {#output-parameters}

* Filename : Nom complet du fichier. Il s’agit du nom de fichier après son déplacement dans le répertoire d’historisation. Le chemin d’accès est donc différent, mais le nom est également différent si un autre fichier portant le même nom existe déjà dans le répertoire. L’extension est conservée.
