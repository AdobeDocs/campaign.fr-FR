---
product: campaign
title: Joindre des fichiers
description: Joindre des fichiers
feature: Email
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 27d13642-2971-466b-818d-39328c198b14
TQID: 'https://experienceleague.adobe.com/4GMBlA0-rTnn8kBciPmJLozcPU1qmwM9-5sTFhxkua4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1428'
ht-degree: 77%
---
# Joindre des fichiers à un e-mail{#attaching-files}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment suivre les mécanismes de sécurisation des pièces jointes, joindre un fichier local et créer des pièces jointes calculées afin de personnaliser le contenu de la pièce jointe pour chaque destinataire.

>[!ENDSHADEBOX]

## À propos des pièces jointes à un email {#about-email-attachments}

Vous pouvez joindre un ou plusieurs fichiers à une diffusion d’email.

>[!NOTE]
>
>Pour éviter tout problème de performances, il est recommandé de ne pas inclure plusieurs pièces jointes par e-mail. Le seuil recommandé peut être configuré à partir de la liste des options de Campaign. Reportez-vous à la [documentation de Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=fr#delivery).

Deux cas se présentent :

* Sélectionner un fichier et le joindre tel quel à la diffusion.
* Personnaliser le contenu de la pièce jointe pour chaque destinataire. Dans ce cas, vous devez créer un **attachement calculé** : le nom de la pièce jointe est calculé au moment de l&#39;envoi pour chaque message et peut ainsi dépendre du destinataire. Le contenu peut également être personnalisé et converti en PDF au moment de l&#39;envoi, si vous avez souscrit à l&#39;option **Variable Digital Printing**.

>[!NOTE]
>
>Ce type de configuration est généralement réalisé dans les modèles de diffusion. Pour plus d’informations à ce sujet, consultez cette [page](../send/create-templates.md).

## Mécanismes de sécurisation {#attachments-guardrails}

Pour éviter des problèmes de performances, les images incluses dans les e-mails ne doivent pas dépasser 100 Ko. Cette limite, définie par défaut, peut être modifiée à partir de l’option `NmsDelivery_MaxDownloadedImageSize`. Cependant, Adobe recommande vivement d’éviter les images volumineuses dans vos diffusions e-mail.

Adobe recommande également de limiter la taille et le nombre de fichiers joints. Par défaut, vous ne pouvez ajouter qu’un seul fichier en tant que pièce jointe à un e-mail. Ce seuil peut être configuré à partir de l’option `NmsDelivery_MaxRecommendedAttachments`.

Pour en savoir plus, consultez la liste des options de Campaign dans la [documentation de Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=fr#delivery).

## Joindre un fichier local {#attaching-a-local-file}

Pour joindre un fichier local à une diffusion, procédez comme suit.

>[!NOTE]
>
>Vous pouvez joindre plusieurs fichiers à une diffusion. Les pièces jointes peuvent avoir n’importe quel format, y compris le format compressé.

1. Cliquez sur le lien **[!UICONTROL Pièces jointes]**.
1. Cliquez sur le bouton **[!UICONTROL Ajouter]**.
1. Cliquez sur **[!UICONTROL Fichier...]** pour sélectionner le fichier à joindre à la diffusion.

   ![Boîte de dialogue Modifier les fichiers joints avec le menu Ajouter ouvert et Fichier... sélectionné pour joindre un fichier à une diffusion par e-mail](assets/s_ncs_user_wizard_email_attachement.png)

Vous pouvez également faire glisser et déposer directement le fichier dans le champ de diffusion **[!UICONTROL Pièces jointes]** ou utiliser l’icône **[!UICONTROL Joindre]** de la barre d’outils de l’assistant de diffusion.

![Icône Joindre dans la barre d’outils de l’assistant de diffusion, en regard de la section Paramètres de l’e-mail](assets/s_ncs_user_wizard_add_file_ico.png)

Une fois le fichier sélectionné, il est immédiatement téléchargé sur le serveur afin d&#39;être disponible au moment de la diffusion. Il est répertorié dans le champ **[!UICONTROL Pièces jointes]**.

![Paramètres de l&#39;e-mail avec le fichier chargé répertoriés dans le champ Pièces jointes](assets/s_ncs_user_wizard_email_attachement_e.png)

## Créer une pièce jointe calculée {#creating-a-calculated-attachment}

Lorsque vous créez une pièce jointe calculée, le nom de la pièce jointe peut être calculé lors de l’analyse ou de la diffusion de chaque message et peut dépendre de la personne destinataire. Il peut également être personnalisé et converti au format PDF.

![Boîte de dialogue Modifier les fichiers joints avec le menu Ajouter ouvert et Pièce jointe calculée... sélectionnée](assets/s_ncs_user_wizard_attachment.png)

Pour créer une pièce jointe personnalisée, procédez comme suit :

1. Cliquez sur le lien **[!UICONTROL Pièces jointes]**.
1. Cliquez sur le bouton **[!UICONTROL Ajouter]**, puis sélectionnez **[!UICONTROL Pièce jointe calculée]**.
1. Sélectionnez le type de calcul dans la liste déroulante **[!UICONTROL Type]** :

![Boîte de dialogue Définition d’une pièce jointe avec la liste déroulante Type affichant les quatre options de pièce jointe calculée](assets/s_ncs_user_wizard_email01_136.png)

Les options disponibles sont les suivantes :

* **Le nom de fichier est renseigné lors de la création du modèle de diffusion**
* **Le contenu du fichier est personnalisé et converti en PDF au moment de l&#39;envoi pour chaque message**
* **Le nom de fichier est calculé lors de l&#39;analyse de la diffusion (il ne peut pas dépendre du destinataire)**
* **Le nom de fichier est calculé au moment de l&#39;envoi pour chaque destinataire (il peut dépendre du destinataire)**

### Joindre un fichier local {#attach-a-local-file}

Si la pièce jointe est un fichier local, sélectionnez l’option : **[!UICONTROL Le nom de fichier est renseigné lors de la création du modèle de diffusion]**. Le fichier est sélectionné en local et téléchargé sur le serveur. Suivez les étapes ci-dessous :

1. Sélectionnez le fichier à télécharger dans le champ **[!UICONTROL Fichier local]**.
1. Précisez le libellé si nécessaire. Le libellé remplace le nom de fichier lorsqu’il est affiché dans des systèmes de messagerie. Si rien n’est spécifié, le nom de fichier est utilisé par défaut.

   ![Onglet Général de la définition de la pièce jointe avec les champs Type, Libellé et Fichier local et l&#39;option Télécharger le fichier sur le serveur](assets/s_ncs_user_wizard_email_calc_attachement_02.png)

1. Au besoin, sélectionnez l&#39;option **[!UICONTROL Télécharger le fichier sur le serveur]**, puis cliquez sur le lien **[!UICONTROL Mettre à jour sur le serveur]** pour lancer le transfert.

   ![Fenêtre de progression du chargement répertoriant les messages du journal et affichant le transfert du fichier vers le serveur à 100 pour cent](assets/s_ncs_user_wizard_email_calc_attachement_01.png)

Le fichier est alors disponible sur le serveur pour être joint aux diffusions créées à partir de ce modèle.

### Ajout d’un message personnalisé {#attach-a-personalized-message}

L’option **[!UICONTROL Le contenu du fichier est personnalisé et converti en PDF au moment de l’envoi pour chaque message]** permet de sélectionner un fichier avec des champs de personnalisation tels que le nom et le prénom du destinataire visé.

![Document de traitement de texte contenant les champs de personnalisation du prénom et du nom du destinataire pour une pièce jointe PDF](assets/s_ncs_user_wizard_email_calc_attachement_06.png)

Pour ce type de pièce jointe, les étapes de configuration sont les suivantes :

1. Sélectionnez le fichier à télécharger.
1. Précisez le libellé si nécessaire.
1. Sélectionnez l&#39;option **[!UICONTROL Télécharger le fichier sur le serveur]**, puis cliquez sur le lien **[!UICONTROL Mettre à jour sur le serveur]** pour lancer le transfert.
1. Vous pouvez afficher une prévisualisation. Pour cela, sélectionnez une personne destinataire.

   ![Boîte de dialogue de définition de pièce jointe prévisualisant le PDF personnalisé pour un destinataire sélectionné dans la liste de prévisualisation](assets/s_ncs_user_wizard_email_calc_attachement_07.png)

1. Analysez votre diffusion puis démarrez-la.

   Chaque destinataire reçoit un PDF personnalisé en attachement de la diffusion.

   ![E-mail reçu avec une pièce jointe PDF personnalisée, ouvert pour afficher le nom du destinataire dans le message d&#39;accueil](assets/s_ncs_user_wizard_email_calc_attachement_08.png)



### Joindre un fichier calculé {#attach-a-calculated-file}

Vous pouvez calculer le nom d’une pièce jointe pendant la préparation de la diffusion. Pour cela, sélectionnez l’option **[!UICONTROL Le nom de fichier est calculé lors de l’analyse de la diffusion (il ne peut pas dépendre du destinataire)]**.

>[!NOTE]
>
>Cette option n&#39;est utilisée que lorsque la diffusion est envoyée par un procédé externe ou par un workflow.

1. Précisez le libellé que vous souhaitez appliquer à la pièce jointe.
1. Indiquez le chemin d&#39;accès au fichier et son nom exact dans la fenêtre de définition.

   >[!IMPORTANT]
   >
   >Le fichier doit être présent sur le serveur.

   ![Définition d&#39;une pièce jointe avec un script calculant le chemin et le nom du fichier, y compris la date, lors de l&#39;analyse de la diffusion](assets/s_ncs_user_wizard_email_calc_attachement_04.png)

1. Analysez puis démarrez votre diffusion.

   Le calcul du nom du fichier est visible dans le log de l&#39;analyse.

   ![Log d&#39;analyse de la diffusion avec la ligne affichant le résultat du nom de fichier de pièce jointe calculé mis en surbrillance](assets/s_ncs_user_wizard_email_calc_attachement_05.png)

### Joindre un fichier personnalisé {#attach-a-personalized-file}

Lorsque vous sélectionnez la pièce jointe, vous pouvez choisir l’option **[!UICONTROL Le nom de fichier est calculé au moment de la diffusion pour chaque personne destinataire (il peut dépendre de la personne destinataire)]**. Vous pouvez ensuite associer les données de personnalisation des personnes destinataires au nom du fichier à envoyer.

>[!NOTE]
>
>Cette option n&#39;est utilisée que lorsque la diffusion est envoyée par un procédé externe ou par un workflow.

1. Précisez le libellé que vous souhaitez appliquer à la pièce jointe.
1. Indiquez le chemin d&#39;accès au fichier et son nom exact dans la fenêtre de définition. Si le nom du fichier est personnalisé, vous pouvez utiliser les champs de personnalisation pour les valeurs correspondantes.

   ![Définition d&#39;une pièce jointe utilisant le nom du destinataire dans le chemin d&#39;accès au fichier pour sélectionner un fichier différent pour chaque destinataire](assets/s_ncs_user_wizard_email_calc_attachement_010.png)

   >[!IMPORTANT]
   >
   >Le fichier doit être présent sur le serveur.

1. Analysez puis démarrez votre diffusion.

   Dans l&#39;exemple ci-dessous, le fichier attaché a été choisi en fonction de son nom tel qu&#39;il a été défini à l&#39;aide des champs de fusion.

   ![E-mail reçu avec un fichier joint dont le nom a été créé à partir du nom du destinataire](assets/s_ncs_user_wizard_email_calc_attachement_011.png)

### Paramètres des pièces jointes {#attachment-settings}

Pour les deux premières options, vous pouvez choisir de **[!UICONTROL Télécharger le fichier sur le serveur]**, en cochant l&#39;option correspondante. Le lien **[!UICONTROL Mettre à jour sur le serveur]** permet de lancer le téléchargement.

![Onglet Général de la définition de la pièce jointe avec Télécharger le fichier sur le serveur sélectionné et le lien Mettre à jour sur le serveur](assets/s_ncs_user_wizard_email01_137.png)

Un message vous indique que le fichier a bien été téléchargé sur le serveur :

![La définition de la pièce jointe indiquant le fichier existe déjà sur le message du serveur](assets/s_ncs_user_wizard_email01_1371.png)

En cas de changement de fichier, un message d&#39;avertissement est affiché :

![Définition d&#39;une pièce jointe affichant l&#39;avertissement que le fichier local n&#39;est pas égal à celui du serveur](assets/s_ncs_user_wizard_email01_1372.png)

L&#39;onglet **[!UICONTROL Avancé]** permet de définir des options avancées sur les fichiers joints :

* Vous pouvez définir des options de filtrage afin de ne pas transmettre le fichier joint à l’ensemble des destinataires. L&#39;option **[!UICONTROL Activer le filtrage des destinataires qui recevront la pièce jointe]** active une zone de saisie utilisée pour définir un script de sélection des destinataires. Ce script doit être saisi en JavaScript.
* Vous pouvez scripter le nom du fichier afin de le personnaliser.

  Saisissez votre texte dans la fenêtre et utilisez les champs de personnalisation disponibles dans la liste déroulante. Dans l’exemple ci-dessous, le nom du fichier est personnalisé pour contenir la date du jour et le nom de la personne destinataire.

  ![Onglet Avancé avec un script qui personnalise le nom du fichier joint et l&#39;e-mail affichant le nom obtenu](assets/s_ncs_user_wizard_email_calc_attachement_09.png)
