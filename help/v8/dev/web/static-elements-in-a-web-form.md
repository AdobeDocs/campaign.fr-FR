---
product: campaign
title: Eléments statiques dans un formulaire web
description: Eléments statiques dans un formulaire web
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 364d90af-4b18-4104-8b6a-be80cfde3b0b
TQID: 'https://experienceleague.adobe.com/X32IQAVVq68tRjHIXaHN99S-EbL3vqP0j7gTL0fvmNA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1446'
ht-degree: 74%
---
# Eléments statiques dans un formulaire web{#static-elements-in-a-web-form}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment insérer du contenu, des liens et des images HTML, personnaliser du contenu HTML et utiliser des variables de texte afin de ne définir le texte des formulaires Web qu&#39;une seule fois et de gérer les traductions à l&#39;aide de l&#39;outil de traduction intégré.

>[!ENDSHADEBOX]

Vous pouvez inclure des éléments avec lesquels l’utilisateur n’a aucune interaction dans les pages du formulaire ; il s’agit d’éléments statiques tels que des images, du contenu HTML, une barre horizontale ou un lien hypertexte. Ces éléments sont créés par le premier bouton de la barre d&#39;outils, en sélectionnant **[!UICONTROL Éléments statiques]**.

Menu de la barre d&#39;outils de la page ![pour les éléments statiques : valeur, lien, HTML, image, barre horizontale, balise de suivi et script](assets/s_ncs_admin_survey_add_static_element.png)

Les types de champs disponibles sont les suivants :

* Valeur issue des réponses fournies antérieurement (dans le contexte du formulaire) ou de la base de données.
* Lien hypertexte, HTML, barre horizontale. Voir [Insérer du contenu HTML](#inserting-html-content).
* Image enregistrée dans la bibliothèque de ressources ou sur un serveur accessible par les utilisateurs. Voir [Insérer des images](#inserting-images).
* Script exécuté côté client et/ou côté serveur. Il doit être écrit en JavaScript et compatible avec la plupart des navigateurs afin d’assurer une bonne exécution côté client.

  >[!NOTE]
  >
  >Côté serveur, le script peut utiliser les fonctions définies dans la [documentation JSAPI Campaign](https://experienceleague.adobe.com/fr/tools/campaign-api).

## Insérer du contenu HTML {#inserting-html-content}

Vous pouvez inclure des contenus HTML dans une page de formulaire : liens hypertextes, images, paragraphes formatés, vidéos, etc.

L&#39;éditeur HTML vous permet de saisir le contenu à insérer dans la page du formulaire. Pour ouvrir l&#39;éditeur, cliquez sur **[!UICONTROL Éléments statiques]** > **[!UICONTROL HTML]**.

Vous pouvez saisir et mettre en forme directement votre contenu ou afficher la fenêtre du code source pour y coller un contenu externe. Pour basculer en mode « code source », cliquez sur la première icône de la barre d’outils :

![Éditeur HTML d’une page avec le bouton Afficher le code source en surbrillance et la source HTML affichée](assets/s_ncs_admin_survey_html_editor.png)

Pour insérer un champ de la base, utilisez le bouton de personnalisation.

![Menu de personnalisation de l&#39;éditeur d&#39;HTML proposant des champs Destinataires tels que le Prénom, le Nom et la clé de Principal](assets/webapp_perso_button_in_html.png)

>[!NOTE]
>
>Les chaînes saisies dans l’éditeur HTML ne font l’objet d’une traduction que si elles sont définies dans le sous-onglet **[!UICONTROL Textes]**. Sinon, elles ne seront pas collectées. Voir à ce sujet la section [Traduire un formulaire web](translating-a-web-form.md).

### Insérer un lien {#inserting-a-link}

Renseignez les champs de la fenêtre d&#39;édition, comme dans l&#39;exemple ci-dessous :

Pour ajouter un lien hypertexte, accédez au menu **[!UICONTROL Éléments statiques]** > **[!UICONTROL Lien]**.

![Propriétés du lien : libellé, action définie sur URL, URL mailto, fenêtre, info-bulle et paramètres d&#39;affichage](assets/s_ncs_admin_survey_add_link.png)

* Le **[!UICONTROL Libellé]** est le contenu du lien hypertexte, tel qu&#39;il sera affiché dans la page du formulaire.
* L&#39;**[!UICONTROL URL]** correspond à l&#39;adresse visée, par exemple : [https://www.adobe.com/fr](https://www.adobe.com/fr) pour un site web ou [info@adobe.com](mailto:info@adobe.com) pour envoyer un message.
* Le champ **[!UICONTROL Fenêtre]** vous permet de sélectionner le mode d’affichage du lien, lorsqu’il s’agit d’un site. Vous pouvez choisir d’ouvrir le lien dans une nouvelle fenêtre, dans la fenêtre actuelle ou dans une autre fenêtre.
* Vous pouvez ajouter une bulle d&#39;aide, comme dans l&#39;exemple ci-dessous :

  ![Rendu Envoyez un lien de message avec l&#39;info-bulle Cliquez ici pour nous envoyer un e-mail](assets/s_ncs_admin_survey_send_an_email.png)

* Vous pouvez choisir d&#39;afficher le lien sous forme de bouton ou d&#39;image. Pour cela, sélectionnez l&#39;affichage dans le champ **[!UICONTROL Type]**.

### Types de liens {#types-of-links}

Par défaut, les liens sont associés à une action de type URL, qui permettent de saisir une adresse de destination du lien dans le champ URL.

![Lier des propriétés avec une URL mailto, le champ Fenêtre défini sur Créer une nouvelle fenêtre et une info-bulle](assets/s_ncs_admin_survey_link_url.png)

Vous pouvez définir d&#39;autres actions pour le lien. Ainsi, lorsque l&#39;utilisateur clique sur le lien, il peut :

* Actualiser la page

  Pour cela, sélectionnez l&#39;option **[!UICONTROL Actualiser la page]** dans la liste déroulante du champ **[!UICONTROL Action]**.

  ![Liste déroulante Action du lien répertoriant Aucune, URL, Affichage, Actualiser la page, Page suivante et Activer une transition, avec l&#39;option Actualiser la page sélectionnée](assets/s_ncs_admin_survey_link_refresh.png)

* Afficher la page suivante / précédente

  Pour cela, sélectionnez l&#39;option **[!UICONTROL Page suivante]** ou **[!UICONTROL Page précédente]** dans la liste déroulante du champ **[!UICONTROL Action]**.

  ![Menu déroulant Action de lien avec Page suivante sélectionnée pour un lien intitulé Page suivante](assets/s_ncs_admin_survey_link_next.png)

  Vous pouvez masquer les boutons **[!UICONTROL Suivant]** et/ou **[!UICONTROL Précédent]** si un lien est destiné à les remplacer. Voir cette [page](defining-web-forms-page-sequencing.md).

  Ainsi, le lien paramétré remplacera le bouton **[!UICONTROL Suivant]** utilisé par défaut.

  ![Page de formulaire avec les champs Prénom, Nom et Mot de passe et un lien Suivant affichant une info-bulle de validation](assets/s_ncs_admin_survey_link_next_ex.png)

* Afficher une autre page

  L&#39;option **[!UICONTROL Activer une transition]** permet d&#39;afficher une page spécifique, associée à la transition sortante sélectionnée dans le champ **[!UICONTROL Transition]**.

  ![Lier avec l&#39;action définie pour activer une transition et la liste de transition offre Suivant et envoyé à un ami](assets/s_ncs_admin_survey_link_viral.png)

  Par défaut, une page ne comporte qu’une seule transition sortante. Pour créer de nouvelles transitions, sélectionnez la page, puis cliquez sur le bouton **[!UICONTROL Ajouter]** dans la section **[!UICONTROL Transitions sortantes]**, comme illustré ci-dessous :

  ![Propriétés de la page d&#39;accueil avec les transitions sortantes activées, énumération de Suivant et Viral (envoyé à un ami), et le bouton Ajouter](assets/s_ncs_admin_survey_add_transition.png)

  Dans le diagramme, cet ajout sera représenté comme dans l&#39;exemple ci-dessous :

  ![Flux de formulaire Web où vos contrats mènent à votre compte, ou via Envoyé à un ami pour sponsoriser, puis Stockage et Fin](assets/s_ncs_admin_survey_add_transition_graph.png)

  >[!NOTE]
  >
  >Pour plus d&#39;informations sur l&#39;enchaînement des pages dans un formulaire web, voir [Définir l&#39;enchaînement des pages des formulaires web](defining-web-forms-page-sequencing.md).

### Personnaliser le contenu HTML {#personalizing-html-content}

Vous pouvez personnaliser le contenu HTML d’une page de formulaire avec des données enregistrées dans une page précédente. Par exemple, vous pouvez créer un formulaire web d’assurance automobile dont la première page permet d’indiquer les coordonnées et la marque du véhicule.

![Formulaire page 1 sur 2 demandant le titre, le nom, l&#39;adresse électronique, l&#39;identificateur et la marque de la voiture, avec un bouton Suivant](assets/s_ncs_admin_survey_tag_ctx_1.png)

Utilisez des champs de personnalisation pour réinjecter dans la page suivante le nom de l’utilisateur ou de l’utilisatrice et la marque sélectionnée. La syntaxe à utiliser dépend du mode de stockage des informations. Pour plus d&#39;informations, consultez la section [Utiliser les informations collectées](web-forms-answers.md#using-collected-information).

>[!NOTE]
>
>Pour des raisons de sécurité, la valeur saisie dans la formule **`<%=`** est remplacée par des caractères avec échappement.

Dans notre exemple, le nom et le prénom de la personne destinataire sont stockés dans un champ de la base de données, tandis que la marque de son véhicule est stockée dans une variable. La syntaxe du message personnalisé en page 2 sera la suivante :

![Message personnalisé HTML avec le prénom du destinataire, son nom et une variable de marque de voiture insérée à l&#39;aide de la syntaxe de balise](assets/webapp_perso_vars_include.png)

```xml
<P>Welcome <%= ctx.recipient.@firstName %> <%= ctx.recipient.@lastName %>,</P>
<P>To start your customized study, please select your car <%=ctx.vars.marque%> and its year of purchase.</P>
```

Le résultat sera le suivant :

![Formulaire page 2 sur 2 saluant le destinataire par nom et marque, avec Select votre modèle et l&#39;année de vos listes de voitures](assets/s_ncs_admin_survey_tag_ctx_2.png)

### Utiliser des variables de texte {#using-text-variables}

L&#39;onglet **[!UICONTROL Texte]** permet de créer des champs variables qui peuvent être utilisés dans le HTML entre les caractères &lt;%= et %>, avec la syntaxe suivante : **$(IDENTIFIER)**.

Utilisez cette méthode pour localiser facilement vos chaînes. Voir [Traduire un formulaire web](translating-a-web-form.md)

Par exemple, vous pouvez créer un champ **Contact** qui permettra d&#39;afficher la chaîne « Dernier contact le » dans le contenu HTML. Pour ce faire, procédez comme suit :

1. Cliquez sur l&#39;onglet **[!UICONTROL Textes]** du texte HTML.
1. Cliquez sur l&#39;icône **[!UICONTROL Ajouter]**.
1. Dans la colonne **[!UICONTROL Identifiant]**, indiquez le nom de la variable.
1. Dans la colonne **[!UICONTROL Texte]**, saisissez la valeur par défaut.

   ![L’onglet Textes de l’élément HTML répertorie les identifiants Country et DateFormat avec leurs valeurs de texte](assets/s_ncs_admin_survey_html_text.png)

1. Dans le contenu HTML, insérez cette variable texte via la syntaxe **&lt;%= $(Contact) %>**.

   ![Éditeur de contenu HTML avec l’identifiant de texte de contact inséré en regard du champ de date de dernière modification](assets/s_ncs_admin_survey_html_content.png)

   >[!CAUTION]
   >
   >Si vous saisissez ces caractères dans l&#39;éditeur HTML, les champs **&lt;** et **>** seront remplacés par leurs caractères avec échappement. Dans ce cas, vous devez corriger le code source en cliquant sur l&#39;icône **[!UICONTROL Afficher le code source]** de l&#39;éditeur de texte HTML.

1. Ouvrez le libellé **[!UICONTROL Aperçu]** du formulaire pour afficher la valeur renseignée dans le HTML :

   ![Formulaire page 2 sur 2 affichant la date du dernier contact avec l&#39;identifiant de texte traduit](assets/s_ncs_admin_survey_html_content_preview.png)

Ce mode de fonctionnement permet de définir les textes des formulaires web et d&#39;en gérer les traductions à l&#39;aide de l&#39;outil de traduction intégré. Voir à ce sujet la section [Traduire un formulaire web](translating-a-web-form.md).

## Insérer des images {#inserting-images}

Pour inclure des images dans les formulaires, elles doivent être enregistrées sur un serveur accessible depuis l&#39;extérieur.

Sélectionnez le menu **[!UICONTROL Éléments statiques]** > **[!UICONTROL Image]**.

Sélectionner la source de l&#39;image à insérer : elle peut être issue de la bibliothèque de ressources publiques ou stockée sur un serveur externe accessible de l&#39;extérieur.

![Propriétés de l&#39;élément d&#39;image pour un Logo, avec la liste Source de l&#39;image offrant Bibliothèque et Externe](assets/s_ncs_admin_survey_add_img.png)

S’il s’agit d’une image de la bibliothèque, sélectionnez-la dans la liste déroulante du champ. S’il s’agit d’une image externe, saisissez le chemin d’accès à l’image à insérer. Le libellé sera affiché lorsque l’utilisateur ou l’utilisatrice passe le curseur sur l’image (correspond à un champ ALT en HTML), ou lorsque l’image n’est pas affichée.

La section centrale de l&#39;éditeur permet de visualiser l&#39;image.
