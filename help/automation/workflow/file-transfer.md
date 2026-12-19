---
product: campaign
title: Envoi de fichier
description: En savoir plus sur l’activité de workflow d’envoi de fichier
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 794de398-f35d-4c2b-af29-d6fd38eb9394
TQID: 'https://experienceleague.adobe.com/VeDBB3FCIUIkD-IEdPlUtjhX9CKFiQptIH-eys-iG2o'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 79%
---
# Envoi de fichier{#file-transfer}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment télécharger, télécharger, tester et répertorier les fichiers avec l’activité Transfert de fichier afin de pouvoir recevoir ou envoyer des fichiers sur un serveur à l’aide d’Azure Blob Storage, S3, FTP ou SFTP.

>[!ENDSHADEBOX]

L&#39;activité **Transfert de fichier** permet de recevoir ou d&#39;envoyer des fichiers, de tester la présence de fichiers ou de répertorier les fichiers sur un serveur. Le protocole utilisé est le suivant : stockage Blob Azure, S3 (Amazon Simple Storage Service), FTP ou SFTP.
Avec la connexion SFTP, S3, ou stockage Blob Azure, vous pouvez également importer des données de segments vers Adobe Campaign avec la plateforme de données clientes en temps réel d&#39;Adobe. Voir à ce propos cette [documentation](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=fr){target="_blank"}.

## Propriétés {#properties}

Utilisez la liste déroulante du champ **[!UICONTROL Action]** pour sélectionner l&#39;action de l&#39;activité.

![Liste déroulante Action de l&#39;activité Transfert de fichier : Téléchargement de fichier, Chargement de fichier, Test d&#39;existence de fichier, Listage de fichiers](assets/file_transfert_action.png)

Le paramétrage dépend de l&#39;action sélectionnée.

1. **Réception de fichier**

   Pour recevoir des fichiers stockés sur un serveur distant, sélectionnez l’option **[!UICONTROL Téléchargement de fichier]** dans le champ **[!UICONTROL Action]**. Vous devez indiquer son URL dans le champ correspondant.

   ![Activité Transfert de fichier avec Action définie sur Téléchargement de fichier et le champ URL de la section Serveur distant](assets/file_transfert_edit.png)

   Cochez **[!UICONTROL Utiliser un compte externe]** pour sélectionner un compte à partir du nœud de stockage Blob Azure, S3, FTP ou SFTP configuré dans le nœud **[!UICONTROL Administration > Plateforme > Comptes externes]** de l&#39;arborescence. Indiquez ensuite le répertoire sur le serveur contenant le ou les fichiers à télécharger.

   ![Section de serveur distant avec l&#39;option Utiliser un compte externe activée, un compte externe sélectionné et un dossier de serveur](assets/file_transfert_edit_external.png)

1. **Transfert de fichier**

   Pour envoyer un fichier à un serveur, sélectionnez **[!UICONTROL Chargement de fichier]** dans le champ **[!UICONTROL Action]**. Vous devez spécifier le serveur cible dans la section **[!UICONTROL Serveur distant]** de l’éditeur. Les paramètres sont les mêmes que pour les fichiers entrants. Voir ci-dessus.

   Le fichier source peut provenir de l’activité précédente. Dans ce cas, l’option **[!UICONTROL Utiliser le fichier généré par l’activité précédente]** doit être sélectionnée.

   ![Action de chargement de fichier avec Utiliser le fichier généré par l&#39;activité précédente vérifié et l&#39;URL du serveur distant](assets/file_transfert_edit_send.png)

   Cela peut également concerner un ou plusieurs autres fichiers. Pour les sélectionner, décochez l’option, puis cliquez sur **[!UICONTROL Insérer]**. Spécifiez le chemin d’accès du fichier à envoyer. Pour ajouter un autre fichier, cliquez à nouveau sur **[!UICONTROL Insérer]**. Désormais, les fichiers disposent chacun de leur propre onglet.

   Section ![Source avec l&#39;option d&#39;activité précédente désactivée, le bouton Ajouter et un onglet affichant le chemin d&#39;accès d&#39;un fichier à envoyer](assets/file_transfert_source.png)

   Utilisez les flèches pour modifier l’ordre des onglets. Il correspond à l’ordre d’envoi des fichiers au serveur.

   L’option **[!UICONTROL Garder un historique des fichiers envoyés]** vous permet de conserver une trace des fichiers envoyés. Cet historique est accessible à partir du répertoire.

1. **Test d&#39;existence de fichier**

   Pour tester l’existence d’un fichier, sélectionnez l’option **[!UICONTROL Test d’existence de fichier]** dans le champ **[!UICONTROL Action]**. La configuration du serveur distant est la même que pour le téléchargement de fichiers. Pour plus d’informations, consultez cette [section](#properties).

   ![Activité Transfert de fichier avec Action définie sur Test pour vérifier si le fichier existe, un compte externe et un dossier de serveur](assets/file_transfert_edit_test.png)

1. **Listage des fichiers**

   Pour lister les fichiers, sélectionnez l’option **[!UICONTROL Listage de fichiers]** dans le champ **[!UICONTROL Action]**. La configuration du serveur distant est la même que pour la réception de fichiers. Pour plus d&#39;informations, consultez cette [section](#properties).

   L’option **[!UICONTROL Lister tous les fichiers]**, disponible lors de la sélection de l’action **[!UICONTROL Listage de fichiers]** permet de répertorier tous les fichiers présents sur le serveur dans la variable d’événement **vars.filenames**. Les noms des fichiers y sont séparés par les caractères `\n`.

Pour toutes les actions de transfert de fichiers, deux options peuvent être sélectionnées :

* L’option **[!UICONTROL Traiter l’absence de fichier]** ajoute une transition qui sera activée en cas d’absence de fichier dans le répertoire spécifié.
* L’option **[!UICONTROL Traiter les erreurs]** est présentée dans la section [Traiter les erreurs](monitor-workflow-execution.md#processing-errors).

Le lien **[!UICONTROL Paramètres avancés...]** permet d&#39;accéder aux options suivantes :

![Boîte de dialogue des paramètres avancés : supprimer les fichiers sources après le transfert, afficher les journaux de session, désactiver le mode passif](assets/file_transfert_advanced.png)

* **[!UICONTROL Effacer les fichiers source après leur transfert]**.

  Efface les fichiers sur le serveur distant. Si vous ne cochez pas cette option, veillez à surveiller manuellement la taille du contenu archivé dans le répertoire SFTP.

* **[!UICONTROL Utiliser SSL]**

  Permet d&#39;utiliser une connexion sécurisée via le protocole SSL lors des transferts de fichier.

* **[!UICONTROL Afficher les logs de la session]**

  Permet de récupérer les logs du stockage Blob Azure, S3, du transfert FTP ou SFTP et de les inclure dans les logs de workflow.

* **[!UICONTROL Désactiver le mode passif]**.

  Permet d&#39;indiquer le port de connexion à utiliser pour le transfert des données.

Le lien **[!UICONTROL Paramètres d’historisation des fichiers...]** permet d’accéder aux options présentées dans la section [Téléchargement Web](web-download.md) (étape **[!UICONTROL Historisation des fichiers]**).

## Paramètres d&#39;entrée {#input-parameters}

* filename

  Nom complet du fichier envoyé.

## Paramètres de sortie {#output-parameters}

* filename

  Nom complet du fichier reçu lorsque l&#39;option **[!UICONTROL Utiliser le fichier généré par l&#39;activité précédente]** est sélectionnée.
