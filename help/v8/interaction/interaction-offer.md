---
title: Offre de Campaign Interaction
description: Découvrez comment créer une offre
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 4dc2008d-681c-4a79-8fc8-c270c9224ab9
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RcdMeKFZIeitseKyZb72sz6O1y7lhtwajxwAr5V9vLo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1183'
ht-degree: 68%
---
# Création d’une offre

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une offre, définir sa période d&#39;éligibilité et ses filtres, attribuer des poids pour permettre au moteur de décider entre plusieurs offres, définir son contenu et la prévisualiser.

>[!ENDSHADEBOX]

Pour créer une offre, procédez comme suit :

1. Accédez à l&#39;onglet **[!UICONTROL Campagnes]** et cliquez sur le lien **[!UICONTROL Offres]**.

1. Cliquez sur le bouton **[!UICONTROL Créer]**.

1. Modifiez le libellé et sélectionnez la catégorie à laquelle doit appartenir l&#39;offre.

1. Cliquez sur **[!UICONTROL Enregistrer]** pour créer l&#39;offre.

   L&#39;offre est disponible dans la plateforme et son contenu peut être paramétré.

## Paramètres d&#39;éligibilité

Vous pouvez désormais utiliser l&#39;onglet **[!UICONTROL Éligibilité]** pour définir :

* La période d&#39;éligibilité de l&#39;offre. [En savoir plus](#eligibility-period)
* Les filtres sur la population cible de l&#39;offre. [En savoir plus](#filters-on-the-target)
* Le poids d&#39;offre. [En savoir plus](#offer-weight)

### La période d&#39;éligibilité de l&#39;offre{#eligibility-period}

Dans l&#39;onglet **[!UICONTROL Éligibilité]** de l&#39;offre, définissez la période d&#39;éligibilité. Utilisez les listes déroulantes pour sélectionner une date de début et une date de fin dans le calendrier.

![Onglet Éligibilité avec le calendrier déroulant des dates de début et de fin pour la période d&#39;éligibilité de l&#39;offre.](assets/offer_eligibility_create_002.png)

En dehors de cette période, l&#39;offre ne sera pas sélectionnée. Si vous avez également paramétré des dates d&#39;éligibilité pour la catégorie d&#39;offre, la période la plus restrictive s&#39;applique.

### Ajouter des filtres sur la cible {#filters-on-the-target}

Dans l&#39;onglet **[!UICONTROL Éligibilité]** de l&#39;offre, appliquez des filtres à la cible de l&#39;offre.

Pour cela, cliquez sur le lien **[!UICONTROL Édition de la requête]** et sélectionnez le filtre que vous souhaitez appliquer.

![Assistant Conditions de filtrage du ciblage Select, ouvert à partir du lien Modifier la requête dans l&#39;onglet Éligibilité.](assets/offer_eligibility_create_003.png)

Si des filtres prédéfinis ont déjà été créés, vous pouvez les sélectionner dans la liste des filtres utilisateur. [En savoir plus](interaction-predefined-filters.md)

![Liste des filtres utilisateur dans l&#39;assistant de ciblage, avec le filtre sélectionné appliqué et un aperçu des destinataires correspondants.](assets/offer_eligibility_create_004.png)

### Définissez le poids de l&#39;offre {#offer-weight}

Pour permettre au moteur de décider entre plusieurs offres auxquelles la cible est éligible, vous devez attribuer un ou plusieurs poids à l’offre. Vous pouvez également appliquer des filtres sur la cible si nécessaire ou restreindre l’emplacement auquel le poids s’appliquera. Une offre ayant un poids plus important sera préférée à une offre ayant moins de poids.

Vous pouvez paramétrer plusieurs poids pour une même offre, par exemple pour distinguer des sous-périodes, des cibles spécifiques ou encore un emplacement.

Par exemple, une offre peut avoir un poids A pour les personnes contacts âgées de 18 à 25 ans et un poids B pour les personnes contacts plus âgées. Ou, si une offre est éligible tout l’été, elle peut avoir un poids A au mois de juillet, et un poids B au mois d’août.

>[!NOTE]
>
>Le poids affecté peut être temporairement modifié en fonction des paramètres de la catégorie de l&#39;offre. [En savoir plus](interaction-offer-catalog.md#creating-offer-categories)

Pour créer un poids dans une offre, procédez comme suit :

1. Dans l&#39;onglet **[!UICONTROL Éligibilité]** de l&#39;offre, cliquez sur **[!UICONTROL Ajouter]**.

   ![Onglet Éligibilité avec le bouton Ajouter ouvrant la boîte de dialogue Poids pour créer un poids d&#39;offre.](assets/offer_weight_create_001.png)

1. Modifiez le libellé et attribuez un poids. La valeur par défaut est 1.

   ![Boîte de dialogue Poids avec le champ Libellé et la valeur Poids dans la section Arbitrage.](assets/offer_weight_create_006.png)

   >[!CAUTION]
   >
   >Si aucun poids n&#39;est renseigné (0), la cible est considérée comme inéligible à l&#39;offre.

1. Définissez des dates d&#39;éligibilité si vous souhaitez que le poids ne s&#39;applique que pendant une période donnée.

   ![Boîte de dialogue Poids avec date de début et date de fin définies dans la section Dates d&#39;éligibilité.](assets/offer_weight_create_002.png)

1. Si besoin est, choisissez un emplacement auquel se limitera le poids.

   ![Boîte de dialogue Poids avec la liste déroulante Emplacement répertoriant les emplacements auxquels le poids peut être limité.](assets/offer_weight_create_003.png)

1. Appliquez un filtre sur la cible.

   ![Boîte de dialogue de poids avec le lien Modifier la requête dans Filtres sur la cible mis en surbrillance.](assets/offer_weight_create_004.png)

1. Cliquez sur **[!UICONTROL OK]** pour enregistrer le poids.

   ![Tableau de poids de l&#39;onglet Éligibilité répertoriant le nouveau poids Premium avec ses dates et son filtre.](assets/offer_weight_create_005.png)

   >[!NOTE]
   >
   >Si une cible est éligible à plusieurs poids pour une offre sélectionnée, le moteur garde le meilleur poids (le plus élevé). Lors d&#39;un appel au moteur d&#39;offres, une offre est sélectionnée au maximum une fois par contact.

### Résumé des règles d&#39;éligibilité d&#39;une offre {#a-summary-of-offer-eligibility-rules}

Une fois le paramétrage terminé, un résumé des règles d&#39;éligibilité est disponible dans le tableau de bord de l&#39;offre.

Pour le visualiser, cliquez sur le lien **[!UICONTROL Planning et règles d&#39;éligibilités de l&#39;offre]**.

![Tableau de bord des offres avec le lien Planification et règles d&#39;éligibilité mis en surbrillance.](assets/offer_eligibility_create_005.png)

## Créer le contenu de l&#39;offre {#creating-the-offer-content}

Utilisez l&#39;onglet **[!UICONTROL Contenu]** pour définir le contenu de l&#39;offre.

![Onglet Contenu de l&#39;offre avec les champs Titre, URL de destination, URL d&#39;image et éditeur de contenu HTML.](assets/offer_content_create_001.png)

1. Définissez les différents paramètres du contenu de l&#39;offre.

   * **[!UICONTROL Titre]** : indiquez le titre que vous souhaitez faire apparaître dans votre offre. Attention, il ne s’agit pas du libellé de l’offre, celui-ci étant défini dans l’onglet **[!UICONTROL Général]**.
   * **[!UICONTROL URL de destination]** : indiquez l’URL de votre offre. Toutes les URL doivent commencer par « http:// » ou « https:// ».
   * **[!UICONTROL URL de l’image]** : indiquez une URL ou un chemin d’accès vers l’image de votre offre.
   * **[!UICONTROL Contenu HTML]** / **[!UICONTROL Contenu texte]** : saisissez le corps de votre offre dans l’onglet de votre choix. Pour générer le tracking, le **[!UICONTROL contenu HTML]** doit être constitué d&#39;éléments HTML intégrables dans un élément de type `<div>`. Par exemple, le résultat d&#39;un élément `<table>` dans la page HTML sera le suivant :

   ```xml
      <div> 
       <table>
        <tr>
         <th>Month</th>
         <th>Savings</th>   
        </tr>   
        <tr>    
         <td>January</td>
         <td>$100</td>   
        </tr> 
       </table> 
      </div>
   ```

   Découvrez comment définir l&#39;URL d&#39;acceptation dans l&#39;état [Offre lorsque la proposition est acceptée](interaction-offer-spaces.md#configuring-the-status-when-the-proposition-is-accepted).

   ![Onglet Contenu renseigné avec un titre, une URL de destination et une URL d&#39;image, ainsi que le lien Définitions du contenu.](assets/offer_content_create_002.png)

   Pour retrouver les champs requis tels qu&#39;ils ont été définis lors du paramétrage des emplacements, cliquez sur le lien **[!UICONTROL Définitions du contenu]** pour afficher la liste. [En savoir plus](interaction-offer-spaces.md)

   ![Boîte de dialogue Définitions du contenu répertoriant, pour chaque emplacement, les champs de contenu requis.](assets/offer_content_create_003.png)

   Dans notre exemple, l&#39;offre doit être constituée d&#39;un titre, d&#39;une image, d&#39;un contenu en HTML et d&#39;une URL de destination.

## Prévisualiser l&#39;offre {#previewing-the-offer}

Une fois le contenu de l&#39;offre paramétré, vous pouvez prévisualiser l&#39;offre telle qu&#39;elle apparaîtra pour son destinataire.

Pour cela :

1. Cliquez sur l&#39;onglet **[!UICONTROL Aperçu]**.

   ![Onglet Aperçu de l&#39;offre répertoriant les représentations à prévisualiser pour chaque emplacement.](assets/offer_preview_create_001.png)

1. Sélectionnez la représentation de l&#39;offre que vous souhaitez voir.

   ![Onglet Aperçu avec la représentation E-mail/clients développée pour afficher le contenu de l&#39;offre rendue.](assets/offer_preview_create_002.png)

1. Si vous avez personnalisé le contenu de l&#39;offre, sélectionnez la cible de l&#39;offre afin de visualiser la personnalisation.

<!--
## Create a hypothesis on an offer {#creating-a-hypothesis-on-an-offer}

You can create hypotheses on your offer propositions. This lets you determine the impact of your offers on purchases carried out for the product concerned.

>[!NOTE]
>
>These hypotheses are carried out via Response Manager. Please check your license agreement.

Hypotheses carried out on an offer proposition are referenced in their **[!UICONTROL Measure]** tab.

Creating hypotheses is detailed in [this page](../../automation/response/about-response-manager.md).
-->

## Validation et activation d’une offre{#approve-offers}

Vous pouvez maintenant valider et activer l&#39;offre pour la rendre disponible dans l&#39;environnement **En ligne**.

Voir à ce sujet la section [Valider le contenu de l&#39;offre](approving-and-activating-an-offer.md#approving-offer-content).

## Gestion de la présentation des offres{#offer-presentation}

Campaign vous permet de contrôler le flux des propositions d&#39;offres à l&#39;aide des règles de présentation. Ces règles, spécifiques à Campaign Interaction, sont des **règles de typologie**. Elles permettent d&#39;exclure les offres en fonction de l&#39;historique des propositions déjà faites à un destinataire. Elles sont référencées dans l&#39;environnement.

Voir à ce sujet la section [Gestion de la présentation des offres](managing-offer-presentation.md).

## Simulation d’offres

Le module **Simulation** vous permet de tester la répartition des offres d&#39;une catégorie ou d&#39;un environnement avant de lancer votre proposition auprès de vos destinataires.

La simulation prend en compte les contextes et les règles d&#39;éligibilité précédemment appliqués aux offres ainsi que leurs règles de présentation. Il est ainsi possible de tester et d&#39;affiner différentes versions de votre proposition sans utiliser effectivement une offre ou solliciter excessivement ou insuffisamment une cible. La simulation n&#39;a en effet aucun impact sur les destinataires ciblés.

Pour plus d&#39;informations sur la simulation des offres, voir [À propos de la simulation des offres](about-offers-simulation.md).
