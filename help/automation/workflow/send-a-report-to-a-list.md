---
product: campaign
title: Envoi d’un rapport à une liste
description: Découvrez comment envoyer un rapport à une liste à l’aide d’un workflow
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 5bc576d0-cab7-4d26-a3a5-91982a00e356
TQID: 'https://experienceleague.adobe.com/d8vslZcVX8-e0GRGP4PVRB4opH11d-1B33nGO3uei3s'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 74%
---
# Envoi d’un rapport à une liste{#send-a-report-to-a-list}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une liste de destinataires, un modèle de diffusion et un workflow afin de pouvoir générer chaque mois le rapport Indicateurs de tracking au format PDF et l&#39;envoyer à une liste de destinataires.

>[!ENDSHADEBOX]

Ce cas pratique présente comment générer, chaque mois, le rapport d&#39;usine **[!UICONTROL Indicateurs de tracking]** au format PDF et l&#39;envoyer à une liste de destinataires.

![Workflow de rapport mensuel avec planificateur, code JavaScript et diffusion, et e-mail avec indicators.pdf joint.](assets/use_case_report_intro.png)

Les étapes principales de mise en oeuvre de ce cas pratique sont les suivantes :

* Créez une liste de destinataires pour ce rapport. [En savoir plus](#step-1--create-the-recipient-list).
* Créez un modèle de diffusion qui crée une diffusion à chaque exécution du workflow. [En savoir plus](#step-2--create-the-delivery-template).
* Créez un workflow qui génère le rapport au format PDF et l’envoie à la liste des destinataires. [En savoir plus](#step-3--create-the-workflow)).

## Étape 1 : créer la liste de destinataires {#step-1--create-the-recipient-list}

Pour créer la liste des destinataires ciblés, procédez comme suit :

1. Accédez à l’onglet **[!UICONTROL Profils et cibles]**, puis cliquez sur le lien **[!UICONTROL Listes]**.
1. Cliquez sur le bouton **[!UICONTROL Créer]**.
1. Sélectionnez **[!UICONTROL Nouvelle liste]** et créez une liste de destinataires à laquelle envoyer le rapport.

Pour plus d&#39;informations sur la création de listes, consultez la section [Créer des audiences de profil dans Campaign](../../v8/audiences/create-audiences.md).

## Étape 2 : créer le modèle de diffusion {#step-2--create-the-delivery-template}

Pour créer un modèle de diffusion, procédez comme suit :

1. Dans l’explorateur Adobe Campaign, accédez au nœud **[!UICONTROL Ressources > Modèles > Modèles de diffusion]** et dupliquez le modèle intégré **[!UICONTROL Diffuser par e-mail]**.

   Pour plus d&#39;informations sur la création d&#39;un modèle de diffusion, consultez la section [Utilisation de modèles de diffusion](../../v8/send/create-templates.md).

1. Renseignez les différents paramètres du modèle : le libellé, la cible (la liste de destinataires précédemment créée), l’objet et le contenu.

   Chaque fois que le workflow est exécuté, le rapport des **[!UICONTROL Indicateurs de tracking]** est mis à jour. Reportez-vous à l’[Étape 3 : créer le workflow](#step-3--creating-the-workflow) pour plus de détails.

1. Pour inclure la dernière version du rapport dans la diffusion, vous devez ajouter une **[!UICONTROL Pièce jointe calculée]** :

   * Cliquez sur le lien **[!UICONTROL Pièces jointes]**, puis sur la flèche en regard du bouton **[!UICONTROL Ajouter]**. Sélectionnez **[!UICONTROL Pièce jointe calculée...]**.

     ![Fenêtre Modifier les fichiers joints avec le menu Ajouter ouvert et Pièce jointe calculée sélectionnée.](assets/use_case_report_4.png)

   * Dans la liste déroulante **[!UICONTROL Type]**, sélectionnez la dernière option : **[!UICONTROL Le nom de fichier est calculé au moment de l’envoi pour chaque message (il peut dépendre du destinataire)]**.

     ![Définition d&#39;une pièce jointe avec le type défini sur le nom de fichier calculé lors de la diffusion pour chaque message et rapport de libellé.](assets/use_case_report_5.png)

     La valeur renseignée dans le champ **[!UICONTROL Libellé]** n&#39;apparaîtra pas dans la diffusion finale.

   * Dans la zone de texte, saisissez le chemin d’accès et le nom du fichier.

     ![Onglet Général de la définition de la pièce jointe avec le chemin du fichier /tmp/indicators.pdf saisi dans la zone de texte.](assets/use_case_report_6.png)

     >[!CAUTION]
     >
     >Le chemin d’accès et le nom doivent être identiques à ceux saisis dans l’activité de type **[!UICONTROL Code JavaScript]** du workflow. Reportez-vous à l’[Étape 3 : créer le workflow](#step-3--creating-the-workflow) pour plus de détails.

   * Sélectionnez l’onglet **[!UICONTROL Avancé]** et cochez la case **[!UICONTROL Scripter le nom du fichier qui sera affiché dans la messagerie du destinataire]**. Dans la zone de texte, saisissez le nom de la pièce jointe dans la diffusion finale.

     ![Onglet Avancé de définition de pièce jointe avec le script le nom du fichier vérifié et latest-report.pdf saisi.](assets/use_case_report_6b.png)

## Étape 3 : créer le workflow {#step-3--creating-the-workflow}

Créez le workflow suivant pour ce cas d’utilisation.

![Indicateurs de rapport mensuel du workflow : planificateur, puis code JavaScript, puis diffusion.](assets/use_case_report_8.png)

Trois activités interviennent dans ce workflow :

* Une activité **[!UICONTROL Planificateur]**, qui exécute le workflow une fois par mois ;
* Une activité **[!UICONTROL Code JavaScript]**, qui génère le rapport au format PDF ;
* Une activité **[!UICONTROL Diffusion]**, qui référence le modèle de diffusion créé précédemment.

Pour créer ce workflow, procédez comme suit :

1. Accédez au nœud **[!UICONTROL Administration > Exploitation > Workflows techniques]** de l’explorateur Campaign. Créez ensuite un dossier pour stocker vos workflows.
1. Créez un workflow.

   ![Nouvelle boîte de dialogue de workflow dans Administration > Exploitation > Workflows techniques avec un champ Libellé et un bouton Enregistrer.](assets/use_case_report_7.png)

1. Ajoutez tout d&#39;abord une activité de type **[!UICONTROL Planificateur]** et configurez-la pour que le workflow s&#39;exécute le premier lundi de chaque mois.

   ![L’activité Planificateur affiche le déclenchement à 00 h 00, le premier lundi de chaque mois.](assets/use_case_report_9.png):00:

   Pour plus d&#39;informations sur la configuration du planificateur, consultez la section [Planificateur](scheduler.md).

1. Ajoutez ensuite une activité de type **[!UICONTROL Code JavaScript]**.

   ![Activité de code JavaScript avec le script définissant reportName, path, exportFormat et l&#39;appel xtk.report.export.](assets/use_case_report_10.png)

   Dans la zone d&#39;édition, saisissez le code suivant :

   ```sql
   var reportName = "indicators";
   var path = "/tmp/indicators.pdf";
   var exportFormat = "PDF";
   var reportURL = "<PUT THE URL OF THE REPORT HERE>";
   var _ctx = <ctx _context="global" _reportContext="deliveryFeedback" />
   var isAdhoc = 0;
   
   xtk.report.export(reportName, _ctx, exportFormat, path, isAdhoc);
   ```


   Renseignez les variables suivantes :

   * **var reportName** : saisissez, entre guillemets, le nom interne du rapport. Dans notre exemple, le nom interne du rapport **Indicateur de tracking** est &quot;deliveryFeedback&quot;.
   * **var path** : saisissez le chemin de sauvegarde du fichier (« tmp »), le nom que vous souhaitez lui donner (« deliveryFeedback ») et son extension (« .pdf »). Ici, nous avons utilisé le nom interne comme nom de fichier. Les valeurs doivent être comprises entre guillemets et séparées par le caractère « + ».

     >[!CAUTION]
     >
     >Le fichier doit être enregistré sur le serveur. Vous devez saisir le même chemin d’accès et le même nom que ceux renseignés sous l’onglet **[!UICONTROL Général]** de la fenêtre de modification de la pièce jointe calculée, comme indiqué [Étape 2 : créer le modèle de diffusion](#step-2--create-the-delivery-template)).

   * **var exportFormat** : saisissez le format d&#39;export du fichier (&quot;PDF&quot;).
   * **var _ctx** (contexte) : dans notre exemple, nous utilisons le rapport **[!UICONTROL Indicateurs de tracking]** dans son contexte global.

1. Ajoutez enfin une activité de **[!UICONTROL Diffusion]** et choisissez les options suivantes :

   ![Activité de diffusion : nouvelle à partir du modèle, erreurs de préparation et de démarrage, de transition sortante et de traitement décochées.](assets/use_case_report_11.png)

   * **[!UICONTROL Diffusion]** : sélectionnez **[!UICONTROL Nouvelle, créée depuis un modèle]**, et sélectionnez le modèle de diffusion créé précédemment.
   * Pour les champs **[!UICONTROL Destinataires]** et **[!UICONTROL Contenu]**, sélectionnez **[!UICONTROL Spécifiés dans la diffusion]**.
   * **[!UICONTROL Action à effectuer]** : sélectionnez **[!UICONTROL Préparer et démarrer]**.
   * Décochez les options **[!UICONTROL Générer une transition sortante]** et **[!UICONTROL Traiter les erreurs]**.

1. Enregistrez les modifications apportées et lancez le workflow. Le message est envoyé à la liste de destinataires chaque premier lundi du mois, avec le rapport en pièce jointe.
