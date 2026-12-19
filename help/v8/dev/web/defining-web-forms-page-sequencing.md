---
product: campaign
title: Définir lʼenchaînement des pages des formulaires web
description: Définir lʼenchaînement des pages des formulaires web
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: c5b5c398-c13b-4ebe-88b2-8ff84741422e
TQID: 'https://experienceleague.adobe.com/G1sd0NfOozlAyvMZpi6R8IEbfr6ZHE2ibhnfttEd7J8'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1014'
ht-degree: 73%
---
# Définir lʼenchaînement des pages des formulaires web{#defining-web-forms-page-sequencing}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment insérer un saut vers une autre page ou un autre formulaire, utiliser la zone Test et ajouter des scripts afin de pouvoir séquencer un formulaire et afficher différentes pages en fonction des réponses fournies par les utilisateurs.

>[!ENDSHADEBOX]

Le formulaire peut contenir une ou plusieurs pages. Il est créé à l’aide d’un diagramme qui vous permet de séquencer les pages, les tests, l’exécution de scripts, le saut de page et l’enregistrement des étapes. Le mode de conception de diagramme global est identique à celui d’un workflow Campaign.

## À propos des pages précédente et suivante {#about-previous-page-and-next-page}

Pour chaque page, vous pouvez supprimer les boutons **[!UICONTROL Suivant]** ou **[!UICONTROL Précédent]**. Pour cela, sélectionnez la page concernée et cochez l’option **[!UICONTROL Ne pas autoriser le passage à la page suivante]** ou **[!UICONTROL Ne pas autoriser le retour à la page précédente]**.

![Propriétés de page, onglet Général, avec l&#39;option Désactiver la page suivante sélectionnée dans la section Navigation.](assets/s_ncs_admin_survey_no_next_page.png)

Vous pouvez remplacer ces boutons par des liens. Pour plus d&#39;informations, consultez la section [Insérer du contenu HTML](static-elements-in-a-web-form.md#inserting-html-content).

## Insérer un saut {#inserting-a-jump}

L&#39;objet **[!UICONTROL Saut]** permet d&#39;accéder à une autre page ou un autre formulaire lorsque l&#39;utilisateur clique sur le bouton **[!UICONTROL Suivant]**.

La destination peut être :

* Une autre page du formulaire. Pour cela, sélectionnez l&#39;option **[!UICONTROL Activité interne]**, puis indiquez la page souhaitée, comme illustré ci-dessous :

  ![Boîte de dialogue Saut avec activité interne sélectionnée et la liste Activité affichant les pages de formulaire auxquelles accéder.](assets/s_ncs_admin_jump_param1.png)

* Un autre formulaire. Pour cela, sélectionnez l&#39;option **[!UICONTROL Explicite]** et indiquez le formulaire de destination.

  ![Boîte de dialogue Saut avec Explicite sélectionné et un formulaire de destination choisi dans le champ Application web cible.](assets/s_ncs_admin_jump_param2.png)

* La destination peut être stockée dans une variable. Dans ce cas, il suffit de la sélectionner dans la liste déroulante, comme dans l’exemple suivant :

  ![Boîte de dialogue de saut avec Stocké dans une variable sélectionnée et la liste déroulante Variable locale ouverte.](assets/s_ncs_admin_jump_param3.png)

* L&#39;onglet **[!UICONTROL Commentaire]** permet de saisir des informations qui seront visibles par l&#39;opérateur lorsqu&#39;il clique sur l&#39;objet dans le diagramme.

  ![Onglet Commentaire de la boîte de dialogue Saut ; le texte s&#39;affiche sous forme d&#39;info-bulle sur l&#39;objet Saut dans le diagramme de formulaire.](assets/s_ncs_admin_survey_jump_comment.png)

## Exemple : accéder à un autre formulaire en fonction d&#39;un paramètre de l&#39;URL {#example--accessing-another-form-according-to-a-parameter-of-the-url}

Dans cet exemple, nous allons paramétrer un formulaire web qui permet, à l’approbation, d’afficher un autre formulaire, désigné par un paramètre de l’URL. Pour cela, les étapes sont les suivantes :

1. Insérez un saut à la fin d&#39;un formulaire : le saut remplace alors la boîte de **[!UICONTROL Fin]**.

   ![Diagramme de formulaire avec un objet Saut inséré après le stockage à la fin du formulaire, en remplaçant la zone Fin.](assets/s_ncs_admin_survey_jump_sample1.png)

1. Dans les propriétés du formulaire, ajoutez un paramètre (**next**) stocké dans une variable locale (**next**). Les variables locales sont détaillées dans la section [Stocker les données dans une variable locale](web-forms-answers.md#storing-data-in-a-local-variable).

   ![Onglet Paramètres des propriétés du formulaire ajoutant le paramètre suivant, stocké dans la variable locale next.](assets/s_ncs_admin_survey_jump_sample2.png)

1. Editez l&#39;objet **[!UICONTROL Saut]**, choisissez l&#39;option **[!UICONTROL Stockée dans une variable]** et sélectionnez la variable **next** dans la liste déroulante.

   ![Boîte de dialogue de saut avec Stocké dans une variable sélectionnée et la variable suivante choisie dans la liste des variables locales.](assets/s_ncs_admin_survey_jump_sample3.png)

1. L&#39;URL de diffusion doit contenir le nom interne du formulaire de destination, par exemple :

   ```text
   https://[myserver]/webForm/APP62?&next=APP22
   ```

   Ainsi, lorsque l&#39;utilisateur clique sur le bouton **[!UICONTROL Approuver]**, le formulaire **APP22** est affiché.

## Insérer un lien vers une autre page du formulaire {#inserting-a-link-to-another-page-of-the-form}

Vous pouvez insérer des liens vers d&#39;autres pages du formulaire. Vous devez ajouter dans la page un élément statique de type **[!UICONTROL Lien]**. Voir à ce sujet la section [Insérer un lien](static-elements-in-a-web-form.md#inserting-a-link).

## Affichage conditionnel des pages {#conditional-page-display}

### Affichage en fonction des réponses {#display-based-on-responses}

La boîte **[!UICONTROL Test]** permet de conditionner l’enchaînement des pages d’un formulaire. Elle permet de définir différentes lignes de dérivation en fonction des résultats du test. Vous pouvez ainsi afficher différentes pages en fonction des réponses fournies par les utilisateurs et utilisatrices.

Par exemple, vous pouvez afficher une page différente pour les clients ayant déjà commandé sur internet, et une autre pour ceux ayant effectué plus de dix commandes. Pour cela, dans la première page du formulaire, insérez une zone de saisie de type **[!UICONTROL Nombre]** pour que l&#39;utilisateur indique le nombre de commandes passées.

![Formulaire page Vos coordonnées et commandes avec titre, nom, champs d&#39;e-mail et un à quelle fréquence commandez-vous sur la question Web.](assets/s_ncs_admin_survey_test_ex0.png)

Vous pouvez stocker cette information dans un champ de la base de données ou utiliser une variable locale, selon vos besoins.

>[!NOTE]
>
>Les modes de stockage sont détaillés dans les [champs de stockage des réponses](web-forms-answers.md#response-storage-fields).

Dans notre exemple, nous allons utiliser une variable :

![Le champ Nombre d&#39;ordres de la page avec son stockage défini sur l&#39;option Variable et la variable Ordres sélectionnés.](assets/s_ncs_admin_survey_test_ex1.png)

Dans le diagramme du formulaire, insérez une boîte de test afin de définir les conditions. Pour chaque condition, un nouveau branchement sera ajouté en sortie de la boîte de test.

![Boîte de dialogue Tests avec les branches Commandes +10 et Commandes 1—>9 et la boîte de dialogue Modifier la branche définissant leurs conditions.](assets/s_ncs_admin_survey_test_ex2.png)

Cochez l’option **[!UICONTROL Activer le branchement par défaut]** afin d’ajouter une transition pour les cas où aucune des conditions n’est vraie. Cette option n’est pas utile si tous les cas possibles sont couverts par les conditions définies.

Définissez ensuite l&#39;enchaînement des pages lorsque l&#39;une ou l&#39;autre des conditions est vérifiée, par exemple :

![Diagramme de formulaire : les commandes ? Le test mène aux pages Nouveau, Standard ou Gold, qui mènent toutes au stockage et à la fin.](assets/s_ncs_admin_survey_test_ex3.png)

### Affichage en fonction des paramètres {#display-based-on-parameters}

Vous pouvez également personnaliser l&#39;enchaînement des pages en fonction des paramètres d&#39;initialisation du formulaire web ou en fonction de valeurs stockées en base. Pour plus d&#39;informations, consultez la section [Paramètres d&#39;URL de formulaire](defining-web-forms-properties.md#form-url-parameters).

## Ajouter des scripts {#adding-scripts}

L&#39;objet **[!UICONTROL Script]** vous permet de saisir directement un script Javascript par exemple pour modifier la valeur d&#39;un champ, récupérer des données dans la base ou appeler une API Adobe Campaign.

## Personnaliser la page de fin {#personalizing-the-end-page}

Vous devez positionner une page de fin à la fin du diagramme. La page de fin est affichée lorsque l&#39;utilisateur clique sur le bouton **[!UICONTROL Valider]** du formulaire Web.

Pour personnaliser cette page, double-cliquez sur l&#39;objet **[!UICONTROL Fin]** et saisissez le contenu de la page dans l&#39;éditeur central.

![Terminez la boîte de dialogue avec le titre de la page de fin et l&#39;éditeur de contenu, affichant un message de remerciement pour avoir répondu au questionnaire.](assets/s_ncs_admin_survey_end_page_edit.png)

* Vous pouvez copier et coller un contenu HTML existant. Pour cela, cliquez sur le bouton **[!UICONTROL Afficher le code source]** et insérez le code HTML.
* Vous pouvez utiliser une URL externe : pour cela, cochez l&#39;option correspondante et saisissez l&#39;URL de la page à afficher.
