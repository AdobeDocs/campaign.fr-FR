---
product: campaign
title: Ressources de campagne marketing, documents et compositions de diffusion
description: En savoir plus sur les compositions de diffusions et sur les documents des campagnes marketing
feature: Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 352f6cd5-777d-413d-af79-6f53444b336f
TQID: 'https://experienceleague.adobe.com/snshYvtbT3wG1N5-A4VHjl1bylxlXObi-97yVwuKAXk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '944'
ht-degree: 72%
---
# Gérer les ressources et les documents {#manage-assets-documents}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment associer des documents à une campagne et créer des compositions de diffusion pour le publipostage direct afin de pouvoir regrouper des éléments tels que des documents et des coupons promotionnels et les joindre à une diffusion.

>[!ENDSHADEBOX]

Vous pouvez associer différents documents à une opération : rapports, photos, pages web, diagrammes, etc. Ces documents peuvent avoir n’importe quel format.

Dans une campagne, vous pouvez également référencer d’autres éléments, tels que des coupons promotionnels, des offres spécifiques à une agence ou à un magasin, etc. Regroupés dans une composition, ces éléments peuvent être associés à une diffusion courrier. [En savoir plus](#associating-and-structuring-resources-linked-via-a-delivery-outline).


>[!CAUTION]
>
>Cette fonctionnalité est conçue pour les petites ressources et documents.

<!--
>[!NOTE]
>
>If you are using Campaign Marketing Resource Management module, you can also manage a library of marketing resources that are available for several users for collaborative work. [Learn more](../../mrm/using/managing-marketing-resources.md).
-->

## Ajout de documents {#add-documents}

Des documents peuvent être associés au niveau de l&#39;opération (documents contextuels) ou au niveau du programme (documents généraux).

Pour une opération, l&#39;onglet **[!UICONTROL Documents]** contient :

* La liste de tous les documents requis pour le contenu (modèle, images, etc.) qui peuvent être téléchargés localement par les opérateurs et opératrices Adobe Campaign disposant des droits adéquats,
* les documents contenant des informations destinées au routeur, s&#39;ils existent.

Les documents sont rattachés au programme ou à l&#39;opération via leur onglet **[!UICONTROL Edition > Documents]**.

![Onglet Modifier de la campagne, sous-onglet Documents : liste des documents joints avec boutons Ajouter, Supprimer et Détailler.](assets/op_add_document.png)

Vous pouvez également ajouter un document dans une opération via le lien dédié de son tableau de bord.

![Tableau de bord de Campaign avec le lien Ajouter un document et la boîte de dialogue Document marketing pour charger un fichier.](assets/add_a_document_in_op.png)

Cliquez sur l&#39;icône **[!UICONTROL Détails...]** pour afficher le contenu d&#39;un fichier et y ajouter des informations complémentaires :

![La boîte de dialogue du document s&#39;est ouverte à partir des Détails : libellé, version, nature, lien du fichier chargé et description.](assets/add_document_details.png)

Au niveau du tableau de bord, les documents associés à l&#39;opération sont regroupés dans la section **[!UICONTROL Document(s)]**, comme dans l&#39;exemple ci-dessous :

![Tableau de bord de la campagne avec la section Document(s) mettant en surbrillance les documents joints à la campagne.](assets/edit_documents.png)

Ils peuvent également être édités et modifiés depuis cette vue.

## Utiliser les compositions de diffusion {#delivery-outlines}

Une composition de diffusion est un ensemble structuré d&#39;éléments (documents, magasins, coupons promotionnels, etc.) créés dans l’entreprise pour une campagne particulière. Elle est utilisée dans le cadre de diffusions par publipostage direct.

Ces éléments sont regroupés au sein de compositions de diffusions, chacune associée à une diffusion. La composition de diffusion sera référencée dans le fichier d’extraction envoyé au **fournisseur** afin d’être jointe à la diffusion. Par exemple, vous pouvez créer une composition de diffusion faisant référence à une unité et aux brochures marketing qu&#39;elle utilise.

Les compositions de diffusions permettent, au niveau de l&#39;opération, de structurer des éléments externes qui seront associés à la diffusion en fonction de certains critères : entité de rattachement, offre promotionnelle accordée, invitation à un événement local, etc.

>[!CAUTION]
>
>Les compositions de diffusion sont limitées aux campagnes par publipostage direct.

### Créer une composition de diffusion {#create-an-outline}

Pour créer une composition de diffusion, cliquez sur le sous-onglet **[!UICONTROL Compositions de diffusion]** proposé sous l&#39;onglet **[!UICONTROL Modifier > Documents]** de l&#39;opération concernée.

![Onglet Modifier la campagne, Sous-onglet Documents, compositions de diffusion avec le lien Ajouter une composition de diffusion.](assets/add-a-delivery-outline.png)


>[!NOTE]
>
>Si cet onglet n&#39;est pas visible, cette fonctionnalité n&#39;est pas disponible pour cette opération ou alors la diffusion par publipostage direct n&#39;est pas activée dans votre instance. Reportez-vous à la section [configuration du modèle de campagne](marketing-campaign-templates.md#campaign-templates) ou référez-vous à votre contrat de licence.

Cliquez ensuite sur **[!UICONTROL Ajouter une composition de diffusion]** et créez l&#39;arborescence des compositions pour l&#39;opération :

1. Cliquez avec le bouton droit sur la racine de l&#39;arborescence et choisissez **[!UICONTROL Nouveau > Compositions de diffusion]**.
1. Cliquez avec le bouton droit de la souris sur la composition que vous venez de créer et choisissez **[!UICONTROL Nouveau > Article]** ou **[!UICONTROL Nouveau > Champs de personnalisation]**.

![Arborescence de compositions de diffusion avec le menu contextuel : Nouveau > Article, Champs de personnalisation ou Offre.](assets/del-outline-add-new-item.png)

Une composition peut contenir des articles, des champs de personnalisation et des offres :

* Les articles sont par exemple des documents physiques qui sont ici référencés et décrits, et seront joints à la diffusion.
* Les champs de personnalisation permettent de créer des éléments de personnalisation relatifs aux diffusions et non aux destinataires. Il est ainsi possible de créer des valeurs qui seront utilisées dans les diffusions pour une cible spécifique (offre de bienvenue, remise, etc.). Elles sont créées dans Adobe Campaign et importées dans la composition via le lien **[!UICONTROL Importer des champs de personnalisation…]**.

  ![Sélectionnez la boîte de dialogue des champs de personnalisation répertoriant Pack, Gold et Premium, ouverte à partir de l&#39;option Importer des champs de personnalisation.](assets/del-outline-perso-field.png)

  Ils peuvent également être créés directement dans la composition, en cliquant sur l&#39;icône **[!UICONTROL Ajouter]** située à droite de la zone de liste.

  ![Liste des champs de personnalisation dans une composition de diffusion avec des valeurs saisies et l&#39;icône Ajouter située à droite de la liste.](assets/add-del-outline-button.png)


### Sélection d’une composition {#select-an-outline}

Pour chaque diffusion, vous pouvez sélectionner la composition à associer à partir de la section réservée à la configuration de l&#39;extraction, comme dans l&#39;exemple ci-dessous :

![Onglet Publipostage direct d&#39;une diffusion avec la boîte de dialogue Sélectionner une composition de diffusion répertoriant l&#39;unité B, l&#39;unité C et l&#39;unité A.](assets/select-delivery-outline.png)

La composition sélectionnée s’affiche alors dans la partie inférieure de la fenêtre. Elle peut être éditée à partir de l’icône située à droite du champ ou modifiée en utilisant la liste déroulante :

![Onglet Publipostage direct d&#39;une diffusion avec le champ Composition de diffusion mis en surbrillance et affichant l&#39;unité C.](assets/delivery-outline-selected.png)

L&#39;onglet **[!UICONTROL Résumé]** de la diffusion affiche également cette information :

![Onglet Résumé de la diffusion avec une flèche pointant vers la valeur Composition de diffusion, Unité C.](assets/delivery-outline-in-dashboard.png)

### Résultat de l&#39;extraction {#extraction-result}

Dans le fichier extrait et transmis au prestataire, le nom de la composition et éventuellement ses caractéristiques (coût, description, etc.) sont ajoutés au contenu, selon les informations présentes dans le modèle d’export associé au prestataire.

Dans l&#39;exemple suivant, le libellé, le coût prévisionnel estimé et la description de la composition associée à la diffusion seront ajoutés dans le fichier d&#39;extraction.

![Données à extraire : étape du modèle d&#39;export avec la colonne de sortie Libellé (composition de diffusion/diffusion) mise en surbrillance.](assets/campaign-export-template.png)

Le modèle d&#39;export doit être associé au prestataire sélectionné pour la diffusion concernée. Consultez [cette section](providers-stocks-and-budgets.md#create-service-providers-and-their-cost-structures).
