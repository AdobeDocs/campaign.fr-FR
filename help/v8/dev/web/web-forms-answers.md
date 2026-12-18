---
product: campaign
title: Réponses aux formulaires web
description: Réponses aux formulaires web
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 5d48bb27-1884-47f1-acb7-dff5113565bc
TQID: 'https://experienceleague.adobe.com/WPVKOgF2ilspLhbrTd-s6x8MEX254boeoSzJsgZVaTE'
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
source-wordcount: '1139'
ht-degree: 74%
---
# Réponses aux formulaires web{#web-forms-answers}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment stocker les réponses dans un champ de base de données ou une variable locale, réutiliser les informations collectées dans des champs et des libellés et enregistrer les réponses dans une boîte de stockage afin d’utiliser les données de formulaire sur plusieurs pages.

>[!ENDSHADEBOX]

## Champs de stockage des réponses {#response-storage-fields}

Les réponses aux formulaires peuvent être enregistrées dans un champ de la base de données ou temporairement dans une variable locale. Le mode de stockage des réponses est sélectionné lors de la création d’un champ. Il peut être modifié à partir du lien **[!UICONTROL Éditer le stockage…]**.

Pour chaque champ de saisie d&#39;un formulaire, les options de stockage suivantes sont disponibles :

![Champ d’entrée Nom avec le lien Modifier le stockage et la boîte de dialogue Stockage affichant les options Modifier un destinataire et Variable.](assets/s_ncs_admin_survey_select_storage.png)

* **[!UICONTROL Editer un destinataire]**

  Vous pouvez sélectionner un champ de la base de données : les réponses des utilisateurs seront stockées dans ce champ. Pour chaque utilisateur, seule la dernière valeur saisie est enregistrée : elle est ajoutée à son profil. Voir [Stockage des données dans la base de données](#storing-data-in-the-database).

* **[!UICONTROL Variable]**

  Vous pouvez utiliser une variable si vous ne souhaitez pas stocker les informations dans la base de données. Les variables locales peuvent être déclarées en amont. Voir à ce sujet la section [Stocker les données dans une variable locale](#storing-data-in-a-local-variable).

### Stockage des données dans la base de données {#storing-data-in-the-database}

Pour enregistrer les données dans un champ existant de la base de données, cliquez sur l&#39;icône **[!UICONTROL Editer l&#39;expression]** et sélectionnez-le dans la liste des champs disponibles.

![Boîte de dialogue de stockage avec l&#39;expression Modifier ouvrant le sélecteur de champ, où Nom (@lastName) est sélectionné.](assets/s_ncs_admin_survey_storage_type1.png)

>[!NOTE]
>
>Le document de référence par défaut est le schéma **nms:recipient**. Pour le visualiser ou en choisir un nouveau, sélectionnez le formulaire dans la liste et cliquez sur le bouton **[!UICONTROL Propriétés]**.

### Stocker les données dans une variable locale {#storing-data-in-a-local-variable}

Vous pouvez utiliser des variables locales : en effet, quoique non stockées dans la base, les données peuvent ainsi être réutilisées dans la page ou dans les autres pages, par exemple pour conditionner l&#39;affichage d&#39;une zone ou personnaliser un message.

Ainsi, vous pouvez utiliser la valeur d’un champ non enregistré pour autoriser l’affichage d’un groupe d’options dans la page. Dans la page ci-dessous, le type de véhicule n’est pas stocké dans la base de données :

![Type de zone de liste modifiable de voiture avec le stockage défini sur la variable typeV et le lien Modifier le stockage.](assets/s_ncs_admin_survey_no_storage_variable.png)

Il est enregistré dans une variable qui doit être sélectionnée lors de la création de la liste déroulante ou via le lien **[!UICONTROL Editer le stockage...]**.

![Boîte de dialogue de stockage avec l&#39;option Variable et une liste déroulante Type de voiture, de camion de déménagement et de voiture personnelle.](assets/s_ncs_admin_survey_no_storage_variable2.png)

Vous pouvez afficher les variables existantes et créer de nouvelles variables à partir du lien **[!UICONTROL Editer les variables...]**. Cliquez sur le bouton **[!UICONTROL Ajouter]** pour créer une nouvelle variable.

![Modifiez la liste des variables et la boîte de dialogue Variable avec l&#39;étiquette et le nom de l&#39;énergie de la voiture, saisissez Texte, pour ajouter une variable.](assets/s_ncs_admin_survey_add_a_variable.png)

La variable ajoutée sera disponible dans la liste des variables locales lors de la création des champs de saisie de la page.

>[!NOTE]
>
>Pour chaque formulaire, les variables peuvent être créées en amont. Pour cela, sélectionnez le formulaire et cliquez sur le bouton **[!UICONTROL Propriétés]**. L&#39;onglet **[!UICONTROL Variables]** regroupe les variables locales pour le formulaire.

**Exemple de stockage local avec conditionnement**

Dans l&#39;exemple ci-dessus, le conteneur PARTICULIER (qui regroupe les données relatives aux véhicules particuliers) n&#39;est affiché que si l&#39;option **[!UICONTROL Particulier]** est sélectionnée dans la liste déroulante, comme indiqué dans la condition de visibilité :

![Conteneur personnel de voiture Condition de visibilité : type de voiture égal à Personnel.](assets/s_ncs_admin_survey_add_a_condition.png)

Ainsi, si l&#39;utilisateur sélectionne un véhicule particulier, le formulaire Web proposera les options suivantes :

![Page de formulaire de réservation de voiture affichant la liste déroulante Type de voiture avec Select, Compact, Intermédiaire et Standard.](assets/s_ncs_admin_survey_no_storage_conda.png)

Le conteneur qui regroupe les données relatives aux utilitaires sera affiché si l&#39;option PROFESSIONNEL est sélectionnée, comme exprimé dans la condition de visibilité :

![Conteneur camion/fourgon Condition de visibilité : origine égale à Camion.](assets/s_ncs_admin_survey_view_a_condition.png)

Ainsi, si l&#39;utilisateur sélectionne un véhicule utilitaire, le formulaire proposera les options suivantes :

![Formulaire de réservation de voiture avec camion de déménagement sélectionné et une liste déroulante Classe énumérant Minibus, Pick-up, Fourgonnette et 20 Camions.](assets/s_ncs_admin_survey_no_storage_condb.png)

## Utiliser les informations collectées {#using-collected-information}

Pour chaque formulaire, les réponses fournies peuvent être réutilisées dans les champs ou les libellés. Les syntaxes à utiliser sont les suivantes :

* Pour le contenu stocké dans un champ de la base :

  ```html
  <%=ctx.recipient.@field name%
  ```

* Pour le contenu stocké dans une variable locale :

  ```html
  <%= ctx.vars.variable name %
  ```

* Pour le contenu stocké dans un champ de texte HTML :

  ```html
  <%== HTML field name %
  ```

  >[!NOTE]
  >
  >Contrairement aux autres champs pour lesquels les caractères `<%=` sont remplacés par des caractères d’échappement, le contenu HTML est conservé tel quel grâce à l’utilisation de la syntaxe`<%==`.

## Enregistrer les réponses aux formulaires web {#saving-web-forms-answers}

Pour enregistrer les informations collectées dans les pages d&#39;un formulaire, vous devez positionner une boîte d&#39;enregistrement dans le diagramme.

![Diagramme de formulaire web avec les activités Page d’accueil, Abonnement, Stockage et Fin, la zone Stockage mise en surbrillance.](assets/s_ncs_admin_survey_save_box.png)

Deux modes d&#39;utilisation de cette boîte sont possibles :

* Si l’accès au formulaire web se fait via un lien envoyé dans un email, et donc si l’utilisateur qui a accès à l’application web est déjà en base, vous pouvez cocher l’option **[!UICONTROL Mettre à jour l’enregistrement pré-chargé]**. Voir à ce sujet la section [Diffuser un formulaire par email](publishing-a-web-form.md#delivering-a-form-via-email).

  Adobe Campaign utilise alors par défaut la clé primaire chiffrée du profil d’utilisation, qui est un identifiant unique attribué à chaque profil par Adobe Campaign. Vous devez configurer les informations à précharger à partir de la boîte de préchargement. Voir à ce sujet la section [Précharger les données du formulaire](publishing-a-web-form.md#pre-loading-the-form-data).

  >[!CAUTION]
  >
  >Cette option remplace les données de l’utilisateur ou de l’utilisatrice, notamment son adresse e-mail si un champ permet de la saisir. Elle ne permet pas de créer des profils et requiert l’utilisation d’une boîte de préchargement dans le formulaire.

* Pour enrichir les données des personnes destinataires dans la base de données, modifiez la boîte de stockage et sélectionnez la clé de réconciliation. Pour une utilisation en interne (typiquement, sur un intranet) ou pour un formulaire de création de profils, par exemple, vous pouvez sélectionner le ou les champs de réconciliation. La boîte propose tous les champs de la base de données utilisés dans les différentes pages de l’application web :

  ![Boîte de dialogue de l&#39;activité de stockage avec l&#39;arborescence des options de réconciliation des champs Destinataires et Dossier de recherche.](assets/s_ncs_admin_survey_save_box_edit.png)

Par défaut, les données sont importées dans la base de données par une opération de **[!UICONTROL mise à jour ou insertion]** : s’il existe dans la base de données, l’élément est mis à jour (par exemple la newsletter sélectionnée ou l’adresse e-mail saisie). S’il n’existe pas, l’information est ajoutée.

Vous pouvez toutefois modifier ce comportement. Pour cela, sélectionnez la racine de l’élément et sélectionnez l’opération à effectuer dans la liste déroulante :

![Liste des opérations d&#39;activité de stockage : réconciliation uniquement, mise à jour ou insertion, insertion, mise à jour et suppression.](assets/s_ncs_admin_survey_save_operation.png)

Vous pouvez sélectionner un dossier de recherche pour la réconciliation et le dossier de création pour les nouveaux profils. Si ces champs sont vides, les profils sont recherchés et créés dans le dossier par défaut de l’opérateur ou l’opératrice.

>[!NOTE]
>
>Les opérations possibles sont : **[!UICONTROL Réconciliation seule]**,**[!UICONTROL Mise à jour ou insertion]**, **[!UICONTROL Insertion]**, **[!UICONTROL Mise à jour]**, **[!UICONTROL Suppression]**.\
>Le dossier par défaut de l&#39;opérateur correspond au premier dossier dans lequel l&#39;opérateur a le droit d&#39;écrire.\
>Consultez [cette section](https://experienceleague.adobe.com/en/docs/campaign-classic/using/getting-started/permissions/access-management){target="_blank"}.
