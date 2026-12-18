---
title: Catalogue d'offres de Campaign Interaction
description: Découvrez comment créer un catalogue d'offres
feature: Interaction, Offers
role: Developer
level: Beginner
exl-id: 911096e2-0307-46a8-873c-ee2248b8e3e8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/mEif2EAPpb8XtjHY-eWxEfnRS-zdx5ezYI1Td9JPbG0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 64%
---
# Création d&#39;un catalogue d&#39;offres

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des catégories d&#39;offres avec des dates d&#39;éligibilité et ajouter une catégorie de secours afin que le destinataire reçoive au moins une offre de cette catégorie si aucune offre de poids supérieur n&#39;est disponible.

>[!ENDSHADEBOX]

En tant que **Chargé d&#39;offres**, vous êtes responsable de la création du catalogue d&#39;offres.

Un catalogue d&#39;offres est associé à un seul environnement préexistant. Les offres de ce catalogue ne peuvent être associées qu&#39;aux espaces spécifiés dans ce même environnement.

Avant de créer vos offres, vous devez d&#39;abord définir un [environnement](interaction-env.md) qui contient toutes les caractéristiques (éligibilité, contraintes sur la cible, règles de présentation) d&#39;un ensemble d&#39;offres, classées par catégories, ainsi que la liste de leurs emplacements.

## Création de catégories d’offres{#creating-offer-categories}

Les offres sont organisées en catégories/sous-catégories. Les catégories sont créées dans l&#39;environnement **[!UICONTROL En édition]** et déployées automatiquement dans l&#39;environnement **[!UICONTROL En ligne]** (c&#39;est-à-dire mises à disposition) lorsque les offres qu&#39;elles contiennent sont validées. L&#39;environnement **[!UICONTROL En édition]** contient une catégorie par défaut pour recevoir toutes les offres. Il est possible de créer des sous-catégories pour ajouter une hiérarchie aux offres du catalogue.

Pour chaque catégorie, vous pouvez définir des **dates d&#39;éligibilité**, c&#39;est-à-dire la période pendant laquelle les offres contenues dans la catégorie peuvent être présentées à leur cible. Vous pouvez également ajuster le poids d&#39;une catégorie pour donner la priorité à la présentation de l&#39;offre.

Pour créer une nouvelle catégorie, procédez comme suit :

1. Accédez au dossier **[!UICONTROL Catalogue d’offres]**.

   ![Arborescence de l’Explorateur avec le dossier Catalogue d’offres sélectionné sous Offres - Conception et Environnement - Destinataire](assets/offer_cat_create_001.png)

1. Cliquez avec le bouton droit de la souris et sélectionnez **[!UICONTROL Créer un dossier « Catégorie d’offres »]** dans le menu contextuel.

   ![Menu contextuel du Catalogue d&#39;offres avec l&#39;option Créer un dossier de catégorie d&#39;offres mise en surbrillance](assets/offer_cat_create_002.png)

1. Renommez la catégorie. Vous pourrez modifier le libellé ultérieurement via l&#39;onglet **[!UICONTROL Général]** de la catégorie.

   ![Nouveau dossier de catégorie nommé Neobank - Personal banking dans l&#39;arborescence Catalogue d&#39;offres, prêt à être renommé](assets/offer_cat_create_003.png)

   >[!NOTE]
   >
   >Répétez ces étapes pour créer autant de catégories que nécessaire.

   Par la suite, il vous est possible, selon vos besoins :

   * D&#39;attribuer des dates d&#39;éligibilité, depuis l&#39;onglet **[!UICONTROL Éligibilité]**.

     ![Onglet Éligibilité avec les champs Date de début et Date de fin, un calendrier ouvert et le lien Modifier la requête pour les filtres cibles](assets/offer_cat_create_004.png)

   * **[!UICONTROL Éditez la requête]** pour appliquer des filtres à la cible de l&#39;offre.

   * Récapitulatif des règles d’éligibilité. Pour les visualiser, cliquez sur le lien **[!UICONTROL Planning et règles d&#39;éligibilité de l&#39;offre]**.

## Ajouter une catégorie de secours

Afin de s&#39;assurer que tous les destinataires reçoivent une proposition d&#39;offre, il est possible d&#39;ajouter systématiquement une ou plusieurs catégories d&#39;offres dans les recommandations.

Ces offres de secours doivent avoir un poids faible (mais non nul), de sorte qu&#39;elles ne soient prises en compte que si aucune offre de poids supérieur n&#39;est éligible.

En outre, aucune règle de présentation ne doit être appliquée à ces offres pour assurer qu&#39;elles sont toujours incluses dans les recommandations. Cela signifie que, lors d&#39;une proposition, si aucune offre de poids supérieur n&#39;est disponible, le destinataire recevra au moins une offre de cette catégorie.

Pour inclure une catégorie de secours dans les recommandations, procédez comme suit :

1. Accédez à votre catalogue d&#39;offres.
1. Cliquez sur l&#39;onglet **[!UICONTROL Éligibilité]** et sélectionnez l&#39;option **[!UICONTROL Toujours inclure cette catégorie dans les recommandations]**.
1. Cliquez sur **[!UICONTROL Enregistrer]**.

   ![Onglet Éligibilité de la catégorie avec Toujours inclure cette catégorie dans les recommandations sélectionnées](assets/offer_cat_default_001.png)
