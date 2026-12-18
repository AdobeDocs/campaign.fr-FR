---
product: campaign
title: Définir le contenu d’e-mail dans Adobe Campaign
description: Découvrez comment définir le contenu d'e-mail avec Adobe Campaign
feature: Email Design
role: User
version: Campaign v8, Campaign Classic v7
exl-id: c3e107b5-6d2e-408f-9c7d-a81a4756b4ef
TQID: 'https://experienceleague.adobe.com/9TXL-RQE41IZCKWoh7jvGNLfBonStPosLB7qkIHZdKo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2603'
ht-degree: 75%
---
# Définition du contenu de l’e-mail {#defining-the-email-content}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment définir le contenu de l&#39;expéditeur, de l&#39;objet et du message, insérer des émoticônes et des images, ajouter un code-barres personnalisé, puis vérifier votre contenu dans l&#39;onglet Aperçu pour éviter les erreurs.

>[!ENDSHADEBOX]

## Expéditeur {#sender}

Pour définir le nom et l’adresse de l’expéditeur qui apparaîtront dans l’en-tête des messages envoyés, cliquez sur le lien **[!UICONTROL De]**.

![Boîte de dialogue des paramètres d’en-tête d’e-mail ouverte à partir du lien De, avec le menu de personnalisation dans le champ De](assets/s_ncs_user_wizard_email02.png)

Cette fenêtre permet de saisir toutes les informations nécessaires à l’élaboration des en-têtes de messages e-mail. Ces informations peuvent être personnalisées. Cette fenêtre permet de saisir toutes les informations nécessaires à l’élaboration des en-têtes de messages e-mail.

Pour savoir comment insérer et utiliser des champs de personnalisation, consultez la section [Prise en main de la personnalisation](personalize.md).

>[!NOTE]
>
>* Par défaut, l’adresse de réponse est l’adresse de l’expéditeur ou de l’expéditrice.
>* Les paramètres d’en-tête ne doivent pas être vides. Par défaut, ils contiennent les valeurs saisies lors de la configuration de l’assistant de déploiement.
>* L&#39;adresse de l&#39;expéditeur est obligatoire pour permettre l&#39;envoi d&#39;un email (norme RFC).
>* Adobe Campaign effectue une vérification syntaxique des adresses email saisies.

>[!CAUTION]
>
>Pour éviter tout problème de délivrabilité, les comptes e-mail qui correspondent aux adresses spécifiées pour les diffusions et les réponses doivent exister et doivent être surveillés. Parlez-en avec l’administrateur ou l’administratrice système.

## Objet du message {#message-subject}

L&#39;objet du message est paramétré dans le champ correspondant. Vous pouvez le saisir directement dans le champ ou cliquer sur le lien **[!UICONTROL Objet]** pour saisir un script. Le lien de personnalisation permet d&#39;insérer des champs de la base dans l&#39;objet.

>[!IMPORTANT]
>
>L&#39;objet du message est obligatoire.

![Boîte de dialogue Modifier l’objet du message avec le menu de personnalisation ouvert sur Destinataire pour insérer le Prénom](assets/s_ncs_user_wizard_email_object.png)

Le contenu des champs sera remplacé par la valeur enregistrée dans le profil du destinataire lors de l&#39;envoi du message.

Par exemple, dans le message ci-dessus, l’objet du message est personnalisé pour chaque destinataire avec les données de son profil.

>[!NOTE]
>
>L&#39;utilisation des champs de personnalisation est présentée dans [Prise en main de la personnalisation](personalize.md).

Vous pouvez également insérer des émoticônes dans votre ligne Objet à l’aide de la fenêtre pop-up **[!UICONTROL Insérer une émoticône]**.

## Contenu du message {#message-content}

>[!IMPORTANT]
>
>Pour des raisons de confidentialité, nous vous recommandons d’utiliser HTTPS pour toutes les ressources externes.

>[!IMPORTANT]
>
>La version 8.9.3 d’comprend une mise à jour de la liste autorisée URL externe. Assurez-vous que les domaines utilisés dans le contenu de votre message sont ajoutés à la liste autorisée approuvée de votre instance afin que les ressources puissent continuer à se charger sans interruption. En tant qu’administrateur ou administratrice de Campaign, utilisez le panneau de contrôle pour ajouter et gérer des URL placées sur la liste autorisée. Pour connaître la procédure, consultez [Ajouter des autorisations d’URL](https://experienceleague.adobe.com/fr/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}.

>[!IMPORTANT]
>
>N’utilisez pas la balise HTML `<base>` dans le contenu de votre e-mail. Pour des raisons de sécurité, cette balise n’est pas prise en charge et peut empêcher le chargement de votre contenu dans l’éditeur de contenu. Utilisez plutôt des URL absolues pour vos liens et ressources externes.

Le contenu du message est défini dans la section inférieure de la fenêtre de configuration de la diffusion.

Les messages sont envoyés par défaut au format HTML ou texte, selon les préférences des destinataires. Il est recommandé de créer un contenu dans les deux formats afin de permettre un affichage correct dans toutes les messageries. Voir à ce sujet la section [Sélection des formats du message](email-parameters.md#selecting-message-formats).

* Pour importer du contenu HTML, utilisez le bouton **[!UICONTROL Ouvrir]**. Vous pouvez également coller le code source directement dans le sous-onglet **[!UICONTROL Source]**.

  Si vous utilisez le Digital Content Editor (DCE), reportez-vous à la section [Étape 3 - Sélection du contenu](../dev/web/use-case-creating-an-email-delivery.md#step-3---selecting-a-content).

  >[!IMPORTANT]
  >
  >Le contenu HTML doit être préalablement créé puis importé dans Adobe Campaign. L’éditeur HTML n’est pas conçu pour la création de contenu.

  Le sous-onglet **[!UICONTROL Prévisualisation]** vous permet de visualiser le rendu de chaque contenu pour une personne destinataire. Les champs de personnalisation et les éléments conditionnels du contenu sont remplacés par les informations correspondantes pour le profil sélectionné.

  Les boutons de la barre d&#39;outils permettent d&#39;accéder aux paramètres de mise en forme standard pour la page HTML.

  ![Onglet de contenu HTML avec la barre d’outils de mise en forme et le bouton Insérer un lien hypertexte en surbrillance](assets/s_ncs_user_wizard_email01_138.png)

  Vous pouvez insérer des images dans les messages depuis un fichier local ou depuis la bibliothèque d&#39;images disponible dans Adobe Campaign. Pour cela, cliquez sur l&#39;icône **[!UICONTROL Image]** et sélectionnez l&#39;option adéquate.

  ![Menu du bouton Image dans la barre d’outils HTML avec les options À partir d’un fichier local et À partir de la bibliothèque](assets/s_ncs_user_wizard_email01_18.png)

  Les images de la bibliothèque sont accessibles depuis le dossier **[!UICONTROL Ressources>On-line>Ressources publiques]** de l’arborescence. Voir aussi la section [Ajout d’images](#adding-images).

  Le dernier bouton de la barre d&#39;outils permet d&#39;insérer des champs de personnalisation.

  >[!NOTE]
  >
  >L&#39;utilisation des champs de personnalisation est présentée dans [Prise en main de la personnalisation](personalize.md).

  Les onglets en bas de page permettent d’afficher le code HTML associé à la page en cours de création et de visualiser le rendu du message, avec sa personnalisation. Pour lancer la visualisation, cliquez sur l’onglet **[!UICONTROL Aperçu]** et sélectionnez un destinataire à partir du bouton **[!UICONTROL Tester la personnalisation]** situé dans la barre d’outils. Vous pouvez sélectionner un destinataire parmi la ou les cibles définies ou choisir un autre destinataire.

  ![Aperçu dans l&#39;onglet contenu d&#39;HTML : menu de personnalisation pour choisir un destinataire, une adresse de contrôle ou une population cible](assets/s_ncs_user_wizard_email01_139.png)

  Vous pouvez valider le message HTML. Vous pouvez également visualiser le contenu de l’en-tête de l’e-mail.

  ![Aperçu HTML pour un destinataire sélectionné, avec un objet et un contenu personnalisés et l&#39;en-tête De, Objet et Taille](assets/s_ncs_user_wizard_email01_140.png)

* Pour importer un contenu texte, utilisez le bouton **[!UICONTROL Ouvrir]** ou l’onglet **[!UICONTROL Contenu texte]** pour saisir le contenu du message lorsqu’il sera affiché au format texte. Utilisez les boutons de la barre d’outils pour accéder aux actions sur le contenu. Le dernier bouton permet d’insérer des champs de personnalisation.

  ![Onglet Contenu texte avec la source du message en texte brut et les champs de personnalisation](assets/s_ncs_user_wizard_email01_141.png)

  En ce qui concerne le format HTML, cliquez sur l&#39;onglet **[!UICONTROL Aperçu]** au bas de la page pour visualiser le rendu du message avec sa personnalisation.

  ![Aperçu du contenu textuel pour un destinataire sélectionné, avec du texte personnalisé et la page miroir et les blocs de désinscription](assets/s_ncs_user_wizard_email01_142.png)


## Définition du contenu interactif {#amp-for-email-format}

Adobe Campaign permet de tester le nouveau format interactif [AMP for Email](https://amp.dev/fr/about/email/), qui permet d’envoyer des e-mails dynamiques, sous certaines conditions.

Pour plus d&#39;informations, consultez la section [Définir du contenu interactif dans Adobe Campaign](defining-interactive-content.md).

## Utiliser la gestion de contenu {#using-content-management}

Vous pouvez définir le contenu de la diffusion en utilisant les formulaires d’une gestion de contenu, directement dans l’assistant de diffusion. Pour cela, vous devez référencer le modèle de publication de la gestion de contenu à utiliser, dans l&#39;onglet **[!UICONTROL Avancé]** des propriétés de la diffusion.

![Onglet Avancé des propriétés de diffusion avec un modèle de publication sélectionné dans le champ Modèle](assets/s_ncs_content_in_delivery.png)

Ainsi, un onglet supplémentaire permet de saisir un contenu qui sera automatiquement intégré et mis en forme selon les règles de la gestion de contenu.

![Diffusion avec un modèle de contenu, affichant l&#39;onglet Modifier avec les champs de contenu à remplir](assets/s_ncs_content_in_delivery_edition_tab.png)

>[!NOTE]
>
>Pour plus d’informations sur la gestion de contenu dans Adobe Campaign, voir [cette section](../delivery/about-content-management.md).

## Insérer des émoticônes {#inserting-emoticons}

Vous pouvez insérer des émoticônes dans le contenu d’un email.

1. Cliquez sur l’icône **[!UICONTROL Insérer une émoticône]**.
1. Sélectionnez une émoticône dans la fenêtre pop-up.

   ![Fenêtre pop-up Insérer une émoticône répertoriant les émoticônes disponibles, une étant sélectionnée pour le contenu HTML](assets/emoticon_4.png)

1. Cliquez sur le bouton **[!UICONTROL Fermer]** lorsque vous avez terminé.

Pour personnaliser la liste des émoticônes, voir cette [page](customizing-emoticon-list.md).

## Ajouter des images {#adding-images}

Les diffusions par e-mail au format HTML peuvent contenir des images. Depuis l’assistant de diffusion, vous pouvez importer une page HTML contenant des images ou insérer des images directement depuis l’éditeur HTML à partir de l’icône **[!UICONTROL Image]**.


### Mécanismes de sécurisation {#img-guardrails}

Pour éviter des problèmes de performances, les images incluses dans les e-mails ne doivent pas dépasser 100 Ko. Cette limite, définie par défaut, peut être modifiée à partir de l’option `NmsDelivery_MaxDownloadedImageSize`. Cependant, Adobe recommande vivement d’éviter les images volumineuses dans vos diffusions e-mail.

Pour en savoir plus sur la liste des options de Campaign, consultez la [documentation de Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=fr#delivery).

### Types d’images {#img-types}

Ces images peuvent être :

* locales ou appelées depuis un serveur
* stockées dans la bibliothèque des ressources publiques d&#39;Adobe Campaign

  Les ressources publiques sont accessibles à partir du nœud **[!UICONTROL Ressources > En ligne]** de la hiérarchie d’Adobe Campaign. Elles sont regroupées dans une bibliothèque et peuvent être incluses dans les e-mails, mais aussi utilisées au niveau des opérations ou des tâches, ainsi que pour la gestion de contenu.

* Une ressource partagée via Adobe Experience Cloud. Pour plus d&#39;informations, consultez la section [Partage de ressources avec Adobe CX Enterprise](../integrations/sharing-assets-with-adobe-experience-cloud.md).

### Insérer et gérer des images {#manage-images}

L’assistant de diffusion vous permet d’ajouter dans le contenu des messages des images locales ou des images stockées dans la bibliothèque. Pour cela, cliquez sur le bouton **[!UICONTROL Image]** situé dans la barre d&#39;outils du contenu HTML.

![Menu du bouton Image dans la barre d’outils HTML avec l’option À partir de la bibliothèque sélectionnée](assets/s_ncs_user_image_from_library.png)

>[!IMPORTANT]
>
>Pour être visibles par les destinataires, ces images dans les messages doivent être présentes sur un serveur accessible depuis l&#39;extérieur.

Pour gérer les images via l’assistant de diffusion, procédez comme suit :

1. Cliquez sur l’icône **[!UICONTROL Tracking &amp; Images]** dans la barre d’outils.
   ![Bouton Tracking et images mis en surbrillance dans la barre d&#39;outils de diffusion](assets/s_ncs_user_email_del_img_param.png)

1. Sélectionnez **[!UICONTROL Chargement des images]** dans l’onglet **[!UICONTROL Images]**.
1. Vous pouvez ensuite choisir d’inclure les images dans le message email.
   Onglet ![Images avec l’option Charger les images sélectionnée et la liste des images détectées avec leur statut Pas encore en ligne](assets/s_ncs_user_email_del_img_upload.png)

* Vous pouvez charger les images manuellement sans attendre la phase d’analyse de la diffusion. Pour ce faire, cliquez sur le lien **[!UICONTROL Charger les images tout de suite...]**.
* Vous pouvez spécifier un autre chemin d’accès aux images sur le serveur de tracking. Pour ce faire, renseignez-le dans le champ **[!UICONTROL URL des images]**. Cette valeur remplace la valeur définie dans les paramètres de l’assistant d’installation.

Dans l’assistant de diffusion, lorsque vous ouvrez un contenu HTML avec des images incluses, un message vous propose alors de charger immédiatement les images, selon les paramètres de la diffusion.

![Invite demandant s&#39;il faut publier maintenant les images relatives du fichier HTML ouvert, avec les boutons Oui et Non](assets/s_ncs_user_email_del_img_local.png)

>[!IMPORTANT]
>
> Les URL des images sont modifiées lors d’un chargement manuel ou lors de l’envoi des messages.
> 

### Cas pratique : envoyer un message avec des images {#uc-images}

Voici un exemple de diffusion avec quatre images :

![Contenu HTML d&#39;une diffusion avec des flèches pointant vers ses quatre images](assets/s_ncs_user_images_in_delivery_wiz_1.png)

Ces images sont issues d&#39;un répertoire local ou d&#39;un site web, comme vous pouvez le vérifier depuis l&#39;onglet **[!UICONTROL Source]**.

![Onglet Source de la diffusion affichant les chemins d’accès aux images, depuis un répertoire local ou un site web, matérialisés par des flèches](assets/s_ncs_user_images_in_delivery_wiz_2.png)

Cliquez sur l&#39;icône **[!UICONTROL Tracking &amp; Images]** puis sur l&#39;onglet **[!UICONTROL Images]** pour lancer la détection des images présentes dans le message.

Pour chaque image détectée, vous pouvez visualiser son état :

* Si une image est locale ou enregistrée sur un autre serveur, et même si ce serveur est accessible depuis l&#39;extérieur (sur un site internet par exemple), elle sera détectée comme **[!UICONTROL Pas encore en ligne]**.
* Les images sont détectées comme **[!UICONTROL Déjà en ligne]** si elles ont été chargées antérieurement lors de la création d’une autre diffusion.
* Dans l’assistant de déploiement, vous pouvez définir des URL pour lesquelles la détection des images ne sera pas active : le chargement de ces images est alors **[!UICONTROL Ignorée]**.

>[!NOTE]
>
>Une image est identifiée par son contenu, et non par son nom ou son chemin d’accès. Ainsi, une image chargée antérieurement sous un autre nom ou depuis un autre répertoire sera détectée comme **[!UICONTROL Déjà en ligne]**.

Lors de la phase d&#39;analyse du message, les images sont automatiquement téléchargées sur le serveur afin d&#39;être accessibles depuis l&#39;extérieur, sauf les images locales qui doivent avoir été téléchargées préalablement.

Vous pouvez anticiper le chargement des images afin qu’elles puissent être visualisées par d’autres opérateurs et opératrices d’Adobe Campaign. Cela peut s’avérer utile si vous travaillez en collaboration. Pour cela, sélectionnez l&#39;option **[!UICONTROL Charger les images tout de suite]** et cliquez sur le lien pour charger les images sur le serveur.

Onglet ![Images répertoriant les chemins d’accès aux images locales avec le statut Pas encore en ligne et le lien Télécharger les images immédiatement](assets/s_ncs_user_images_in_delivery_wiz_3.png)

>[!NOTE]
>
>Les URL des images de l&#39;email sont alors modifiées, et notamment les noms des images.

Une fois les images en ligne, vous pouvez visualiser la modification de leur nom et de leur chemin d&#39;accès depuis l&#39;onglet **[!UICONTROL Source]** du message.

![Onglet Source après le chargement, avec les URL des images remplacées par de nouveaux chemins signalés par des flèches](assets/s_ncs_user_images_in_delivery_wiz_4.png)

Si vous cochez l&#39;option **[!UICONTROL Inclure les images dans l&#39;email]**, vous pouvez choisir quelles images inclure ou ne pas inclure depuis la colonne correspondante.

![Onglet Images avec Inclure les images dans l’e-mail sélectionné et l’option Inclure dans l’e-mail pour une image](assets/s_ncs_user_images_in_delivery_wiz_5.png)

>[!NOTE]
>
>Si des images locales sont incluses dans le message, vous devez confirmer la modification du code source du message.

## Insertion d’un code-barres personnalisé{#insert-a-barcode}

Le module de génération de codes-barres permet de créer plusieurs types de codes-barres répondant aux normes les plus courantes, dans les formats 1D (unidimensionnel) et 2D (bidimensionnel).

Il est possible de générer dynamiquement un code-barres sous forme d’image bitmap à l’aide d’une valeur définie selon les critères de la clientèle. Des codes-barres personnalisés peuvent être inclus dans les campagnes par e-mail. La personne destinataire peut imprimer le message et le montrer à la société émettrice pour qu’elle l’analyse (lors d’une extraction, par exemple).

Pour insérer un code-barres dans un email, positionnez le curseur dans le contenu, là où vous souhaitez l&#39;afficher, et cliquez sur le bouton de personnalisation. Choisissez **[!UICONTROL Inclure > Code-barres...]**.

![Menu Personalization dans l’éditeur HTML avec les options Inclure et Code à barres sélectionnées](assets/barcode_insert_14.png)

Puis paramétrez les éléments suivants en fonction de vos besoins :

1. Choisissez le type de code-barres.

   * Pour le format 1D, Adobe Campaign propose les types suivants: Codabar, Code 128, GS1-128 (anciennement EAN-128), UPC-A, UPC-E, ISBN, EAN-8, Code39, Interleaved 2 of 5, POSTNET et Royal Mail (RM4SCC).

     Exemple de code-barres 1D :

     ![Exemple de code-barres 1D dont le numéro se trouve sous](assets/barcode_insert_08.png)

   * Les types DataMatrix et PDF417 concernent le format 2D.

     Exemple de code-barres 2D :

     ![Exemple de code-barres DataMatrix 2D](assets/barcode_insert_09.png)

   * Pour insérer un code QR, sélectionnez ce type et indiquez le taux de correction d’erreur à appliquer. Ce taux définit la quantité d’informations répétées et donc une tolérance plus ou moins importante aux dégradations.

     ![Paramètres de code à barres avec le type Code QR, une valeur avec un champ de personnalisation et une correction d&#39;erreur de 30 %](assets/barcode_insert_06.png)

     Exemple de QR Code :

     ![Exemple de code QR](assets/barcode_insert_12.png)

1. Indiquez la taille du code-barres à insérer dans l&#39;email : le paramétrage de l&#39;échelle permet d&#39;augmenter ou de réduire la taille du code-barres, de x 1 à x 10.
1. Le champ **[!UICONTROL Valeur]** permet de définir la valeur du code-barres. Une valeur peut correspondre à une offre spéciale et peut être la fonction d&#39;un critère, elle peut être la valeur d&#39;un champ de base de données lié aux clients.

   L&#39;exemple ci-dessous montre un code-barres de type EAN-8 auquel a été ajouté le numéro de compte d&#39;un destinataire. Pour ajouter ce numéro de compte, cliquez sur le bouton de personnalisation situé à droite du champ **[!UICONTROL Valeur]** et sélectionnez **[!UICONTROL Destinataire > N° de compte]**.

   ![Menu de personnalisation du champ Valeur du code-barres avec le destinataire et le numéro de compte sélectionnés](assets/barcode_insert_15.png)

1. Le champ **[!UICONTROL Hauteur]** permet de paramétrer la hauteur du code-barres sans en modifier la largeur, soit l&#39;espacement entre chaque barre.

   Il n&#39;existe pas de contrôle restrictif de saisie en fonction du type de code-barres sélectionné. Si une valeur de code-barres est erronée, vous ne le saurez que lorsque vous passerez en vue **Aperçu** avec le code-barres marqué d&#39;une croix rouge.

   >[!NOTE]
   >
   >La valeur attribuée à un code-barres dépend de son type. Par exemple, un type EAN-8 doit avoir exactement 8 numéros.
   >
   >Le bouton de personnalisation situé à droite du champ **[!UICONTROL Valeur]** permet d’ajouter une ou plusieurs données en plus de la valeur elle-même. Cela enrichit le code-barres, à condition que le standard de code-barres l’accepte.
   >
   >Par exemple, si vous utilisez un code-barres de type GS1-128 et que vous souhaitez renseigner le numéro de compte d’une personne destinataire en plus de la valeur, cliquez sur le bouton de personnalisation et sélectionnez **[!UICONTROL Destinataire > N° de compte]**. Si le numéro de compte de la personne destinataire sélectionnée est correctement saisi, le code-barres en tient compte.

Une fois ces éléments paramétrés, vous pouvez finaliser votre email et l&#39;envoyer. Pour éviter toute erreur, vérifiez toujours avant une diffusion que votre contenu s&#39;affiche correctement en cliquant sur l&#39;onglet **[!UICONTROL Aperçu]**.

![Aperçu de la diffusion avec un code QR inséré à la fin du contenu du message personnalisé](assets/barcode_insert_10.png)

>[!NOTE]
>
>Si la valeur d&#39;un code-barres s&#39;avère incorrecte, le bitmap qui le représente s&#39;affiche barré d&#39;une croix rouge.

![Aperçu d&#39;un e-mail dans lequel une valeur de code-barres non valide affiche le code-barres barré en rouge](assets/barcode_insert_11.png)
