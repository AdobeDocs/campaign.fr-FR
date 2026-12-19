---
title: Envoyer une offre avec Campaign Interaction
description: Découvrez comment envoyer une offre
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: d39b1768-4c39-4d64-b9b6-d9c9424a2b0d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/K-eSL7fzZ0mPQgyumhnWSDBPbvkEml80n0aGrJWazd8'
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1684'
ht-degree: 71%
---
# Envoi d&#39;une offre{#send}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment insérer des offres dans une diffusion, sélectionner une ou plusieurs catégories afin d&#39;affiner le choix des offres du moteur et présenter des offres dans des workflows avec les activités Enrichissement , Moteur d&#39;offres et Offres par cellule .

>[!ENDSHADEBOX]

Pour qu&#39;une offre puisse être sélectionnée par le moteur d&#39;offres, elle doit avoir été validée et être disponible dans un environnement **En ligne**. [En savoir plus](interaction-offer.md#approve-offers)

La présentation des offres via un canal de communication sortant s&#39;effectue par le biais de diffusions par courrier, par e-mail ou mobiles. Vous pouvez également utiliser le mode unitaire avec les messages transactionnels (Message Center).

## Insérer une offre dans une diffusion {#offer-into-a-delivery}

Pour insérer des propositions d&#39;offres dans une diffusion, procédez comme suit :

1. Dans la fenêtre de diffusion, cliquez sur l&#39;icône **Offres**.

   ![Diffusion par e-mail avec le bouton Offres , ouvrant la boîte de dialogue Gestion des offres avec un champ Emplacement vide](assets/offer_delivery_001.png)

1. Sélectionnez l&#39;emplacement correspondant à votre environnement d&#39;offres.

   ![Liste déroulante d’emplacements dans la boîte de dialogue Gestion des offres répertoriant les emplacements d’e-mail disponibles](assets/offer_delivery_002.png)

1. Choisissez la catégorie dont la ou les offres à présenter font partie ou un ou plusieurs thèmes pour affiner le choix des offres réalisé par le moteur. Il est recommandé de ne pas utiliser ces deux champs conjointement afin de ne pas surcharger les restrictions.

   ![Boîte de dialogue Gestion des offres avec la liste déroulante Catégorie répertoriant les catégories du catalogue d&#39;offres](assets/offer_delivery_003.png)

   ![Boîte de dialogue Gestion des offres avec le champ Thèmes renseigné](assets/offer_delivery_004.png)

1. Indiquez le nombre d&#39;offres que vous souhaitez insérer dans le corps de la diffusion.

   ![Boîte de dialogue Gestion des offres avec le champ Nombre de propositions par message défini sur 2](assets/offer_delivery_005.png)

1. Sélectionnez l&#39;option **[!UICONTROL Exclure les destinataires non éligibles]**, si nécessaire. [En savoir plus](#parameters-for-calling-offer-engine)

   ![Boîte de dialogue Gestion des offres avec l’option Exclure les destinataires non éligibles sélectionnée](assets/offer_delivery_006.png)

1. Si besoin, sélectionnez l&#39;option **[!UICONTROL Ne rien afficher si aucune offre n&#39;est sélectionnée]**. [En savoir plus](#parameters-for-calling-offer-engine)

   ![Boîte de dialogue Gestion des offres avec l’option Ne rien afficher si aucune offre n’est sélectionnée](assets/offer_delivery_007.png)

1. Insérez les propriétés dans le contenu de la diffusion à l&#39;aide des champs de fusion. Le nombre de propositions disponibles dépend de la configuration de l&#39;appel au moteur et leur ordre dépend de la priorité des offres.

   ![Chemin du menu de contenu de la diffusion, Propositions 2, Fonction de rendu, Rendu HTML](assets/offer_delivery_008.png)

1. Finalisez le contenu, puis testez et envoyez votre diffusion.

   ![Le contenu de diffusion par e-mail avec deux propositions comprend des scripts et le bouton Envoyer mis en surbrillance](assets/offer_delivery_010.png)


### Paramètres du moteur d&#39;offres {#parameters-for-calling-offer-engine}

* **[!UICONTROL Emplacement]** : emplacement de l’environnement des offres qui doit être sélectionné pour activer le moteur d’offres.
* **[!UICONTROL Catégorie]** : dossier spécifique dans lequel les offres sont classées. Si aucune catégorie n’est spécifiée, la totalité des offres contenues dans l’environnement sera prise en compte par le moteur d’offres, sauf si un thème est sélectionné.
* **[!UICONTROL Thèmes]** : mots-clés définis en amont dans les catégories. Ceux-ci servent de filtre et vous permettent d’affiner le nombre d’offres à présenter en les sélectionnant dans un ensemble de catégories.
* **[!UICONTROL Nombre de propositions]** : nombre d&#39;offres renvoyées par le moteur qui pourront être insérées dans le corps de la diffusion. Si elles ne sont pas insérées dans le message, les offres seront néanmoins générées, mais non présentées.
* **[!UICONTROL Exclure les destinataires non éligibles]** : cette option permet d&#39;activer ou non l&#39;exclusion des destinataires pour lesquels il n&#39;y a pas assez d&#39;offres éligibles. Le nombre de propositions éligibles peut être inférieur au nombre de propositions demandées. Si cette case est cochée, les personnes destinataires qui n’ont pas assez de propositions seront exclues de la diffusion. Si vous ne sélectionnez pas cette option, ces personnes destinataires ne seront pas exclues, mais elles n’auront pas le nombre de propositions demandées.
* **[!UICONTROL Ne rien afficher si aucune offre n&#39;est sélectionnée]** : cette option permet de choisir le traitement du message au cas où l&#39;une des propositions n&#39;existerait pas. Lorsque cette case est cochée, la représentation de la proposition manquante ne s’affiche pas et aucun contenu n’apparaîtra dans le message pour cette proposition. Si la case n’est pas cochée, le message est annulé lors de l’envoi et les personnes destinataires ne pourront plus recevoir de messages.

## Envoi d&#39;offres dans des workflows{#offer-via-wf}

Plusieurs activités de workflow permettent de définir la présentation des offres :

* Enrichissement
* Moteur d’offres
* Offres par cellule

### Enrichissement {#enrichment}

L&#39;activité **Enrichissement** vous permet d&#39;ajouter des offres ou des liens vers des offres pour les destinataires d&#39;une diffusion.[En savoir plus](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/enrichment.html?lang=fr){target="_blank"}.

Vous pouvez par exemple enrichir les données d&#39;une requête sur les destinataires, avant une diffusion.

![Workflow avec une activité Requête, Enrichissement et Diffusion Courrier liée par des transitions de résultat](assets/int_enrichment_offer1.png)

Deux méthodes permettent de définir des propositions d&#39;offre.

* En spécifiant une offre ou un appel au moteur d&#39;offres.
* En référençant un lien vers une offre.

#### Spécification d&#39;une offre ou d&#39;un appel au moteur d&#39;offres {#specifying-an-offer-or-a-call-to-the-offer-engine}

Après avoir configuré votre activité **Requête** :

1. Placez et ouvrez une activité **Enrichissement**.
1. Dans l&#39;onglet **[!UICONTROL Enrichissement]**, sélectionnez **[!UICONTROL Ajouter des données]**.
1. Sélectionnez **[!UICONTROL Une proposition d&#39;offre]** dans les types de données à ajouter.

   ![Assistant de données additionnelles avec l&#39;option Une proposition d&#39;offre sélectionnée](assets/int_enrichment_offer2.png)

1. Indiquez un identifiant ainsi qu&#39;un libellé pour la proposition qui sera ajoutée.
1. Définissez la sélection de l’offre. Deux options sont possibles :

   * **[!UICONTROL Rechercher la meilleure offre dans une catégorie]** : cochez cette option et définissez les paramètres de l’appel au moteur d’offres (emplacement, catégorie ou thématique, date de contact, nombre d’offres à conserver). Le moteur calculera automatiquement la ou les offres à ajouter en fonction de ces paramètres. Nous vous recommandons de renseigner soit le champ **[!UICONTROL Catégorie]**, soit le champ le **[!UICONTROL Thème]**, plutôt que les deux à la fois.

     ![Étape de proposition d&#39;offre définie pour rechercher la meilleure offre dans une catégorie, avec un emplacement, une catégorie et des offres à conserver](assets/int_enrichment_offer3.png)

   * **[!UICONTROL Une offre prédéfinie]** : cochez cette option et définissez un emplacement, une offre précise, ainsi quʼune date de contact afin de directement paramétrer lʼoffre que vous souhaitez ajouter, sans appeler le moteur dʼoffres.

     ![L’étape de proposition d’offre est définie sur une offre prédéfinie, avec les champs Emplacement et Offre](assets/int_enrichment_offer4.png)

1. Paramétrez ensuite une activité de diffusion correspondant au canal de votre choix. [En savoir plus](#offer-into-a-delivery)

   >[!NOTE]
   >
   >Le nombre de propositions disponibles pour la prévisualisation dépend du paramétrage réalisé dans l’activité d’enrichissement et non d’un éventuel paramétrage directement dans la diffusion.

#### Référencer un lien vers une offre {#referencing-a-link-to-an-offer}

Vous avez également la possibilité de référencer un lien vers une offre dans une activité **Enrichissement**.

Pour ce faire, procédez comme suit :

1. Dans l&#39;onglet **[!UICONTROL Enrichissement]** de l&#39;activité, sélectionnez **[!UICONTROL Ajouter des données]**.
1. Dans la fenêtre de sélection du type de données à ajouter, choisissez **[!UICONTROL Un lien]**.
1. Sélectionnez le type du lien que vous souhaitez établir ainsi que sa cible. Dans ce cas, la cible est le schéma de l’offre.

   ![Étape de définition du lien avec un lien dont la cible est toujours disponible et le schéma Offres marketing comme cible](assets/int_enrichment_link1.png)

1. Définissez la jointure entre les données de la table entrante dans l’activité d’enrichissement (ici la table de destinataire) et la table d’offre. Vous pouvez, par exemple, lier un code d’offre à une personne destinataire.

   ![Conditions de jointure de la définition de lien correspondant au champ source cryptedId au champ de code cible](assets/int_enrichment_link2.png)

1. Paramétrez ensuite une activité de diffusion correspondant au canal de votre choix. [En savoir plus](#offer-into-a-delivery)

   >[!NOTE]
   >
   >Le nombre de propositions disponibles pour la prévisualisation dépend du paramétrage réalisé dans la diffusion.

#### Stocker le rang et le poids des offres {#storing-offer-rankings-and-weights}

Par défaut, lorsque l&#39;activité **Enrichissement** est utilisée pour diffuser des offres, leur rang ainsi que leur poids ne sont pas stockés dans la table des propositions.

>[!NOTE]
>
>L&#39;activité **[!UICONTROL Moteur d&#39;offres]** stocke bien ces informations par défaut.

Cependant, il est possible de stocker ces informations de la manière suivante :

1. Créez un appel au moteur d’offres dans une activité d’enrichissement placée après une requête et avant une activité de diffusion. [En savoir plus](#specifying-an-offer-or-a-call-to-the-offer-engine)
1. Dans la fenêtre principale de l&#39;activité, sélectionnez **[!UICONTROL Editer les données additionnelles]**.

   ![Activité d&#39;enrichissement avec le lien Modifier les données additionnelles mis en surbrillance, répertoriant les données de proposition](assets/ita_enrichment_rankweight_1.png)

1. Ajoutez les colonnes **[!UICONTROL @rank]** pour le rang et **[!UICONTROL @weight]** pour le poids des offres.

   ![Boîte de dialogue des colonnes supplémentaires de Select avec les colonnes de sortie Poids et Classement ajoutées sous la proposition](assets/ita_enrichment_rankweight_2.png)

1. Validez votre ajout et enregistrez votre workflow.

La diffusion stocke automatiquement le rang et le poids des offres. Ces informations sont visibles dans l’onglet **[!UICONTROL Offres]** de la diffusion.

### Moteur d’offres {#offer-engine}

L&#39;activité **[!UICONTROL Moteur d&#39;offres]** vous permet également de définir un appel au moteur d&#39;offres en amont de la diffusion.

Pour plus d&#39;informations sur l&#39;activité **Moteur d&#39;offres**, consultez [cette page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/offer-engine.html?lang=fr){target="_blank"}.

Cette activité fonctionne sur le même principe que l&#39;activité **Enrichissement** avec un appel au moteur, en enrichissant les données de la population entrante avec une offre calculée par le moteur, avant une diffusion.

![Workflow avec une requête, un moteur d&#39;offres et une activité de diffusion Courrier liée par des transitions de résultat](assets/int_offerengine_activity2.png)

Après avoir configuré votre activité **Requête** :

1. Placez et ouvrez une activité **[!UICONTROL Moteur d&#39;offres]**.
1. Renseignez les différents champs disponibles afin de définir les paramètres de l&#39;appel au moteur d&#39;offres (emplacement, catégorie ou thème(s), date de contact, nombre d&#39;offres à conserver). Le moteur calculera automatiquement la ou les offres à ajouter en fonction de ces paramètres.

   >[!CAUTION]
   >
   >Si vous utilisez cette activité, seules les propositions utilisées dans la diffusion sont stockées.

   ![Activité du moteur d&#39;offres avec l&#39;emplacement, la catégorie d&#39;offres et le nombre de propositions à calculer](assets/int_offerengine_activity1.png)

1. Paramétrez ensuite une activité de diffusion correspondant au canal de votre choix. [En savoir plus](#inserting-an-offer-proposition-into-a-delivery)

### Offres par cellule {#offers-by-cell}

L&#39;activité **[!UICONTROL Offres par cellules]** vous permet de répartir la population entrante (par exemple issue d&#39;une requête) en plusieurs segments, et de définir une offre à proposer pour chacun de ces segments.

Pour plus d’informations sur l’activité **Offre par cellule**, consultez [cette page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/offers-by-cell.html?lang=fr){target="_blank"}.

Pour cela :

1. Placez l&#39;activité **[!UICONTROL Offres par cellules]** après avoir défini la population cible, puis ouvrez-là.
1. Dans l&#39;onglet **[!UICONTROL Général]**, sélectionnez l&#39;emplacement sur lequel vous souhaitez proposer les offres.
1. Dans l&#39;onglet **[!UICONTROL Cellules]**, définissez les différents sous-ensembles via le bouton **[!UICONTROL Ajouter]** :

   * Définissez la population du sous-ensemble grâce aux règles de filtrage et de limitation disponibles.
   * Sélectionnez ensuite l’offre que vous souhaitez présenter au sous-ensemble. Les offres disponibles sont celles éligibles sur l’environnement d’offre sélectionné à l’étape précédente.

     ![Activité Sous-ensemble avec un emplacement E-mail et la liste déroulante Offre répertoriant les offres disponibles](assets/int_offer_per_cell1.png)

1. Paramétrez ensuite une activité de diffusion correspondant au canal de votre choix.

<!--
## Delivering with delivery outlines {#delivering-with-delivery-outlines}

You can also present offers in a delivery using delivery outlines.

For more information on delivery outlines, refer to the Campaign - MRM guide.

1. Create a new campaign or access an existing campaign.
1. Access the delivery outlines via the campaign's **[!UICONTROL Edit]** > **[!UICONTROL Documents]** tab.
1. Add an outline then insert as many offers as you like into it by right-clicking on the outline and selecting **[!UICONTROL New]** > **[!UICONTROL Offer]**, then save the campaign.


1. Create a delivery whose delivery outlines you have access to (for example, a direct mail delivery).
1. When editing the delivery, click **[!UICONTROL Select a delivery outline]**.

   >[!NOTE]
   >
   >Depending on the type of delivery, this option can be found in the **[!UICONTROL Properties]** > **[!UICONTROL Advanced]** menu (for email deliveries for example).


1. Using the **[!UICONTROL Offers]** button, you can then configure the offer space as well as the number of offers to present in the delivery.


1. Add the propositions into the delivery body using the personalization fields (for more on this, refer to the [Inserting an offer proposition into a delivery](#inserting-an-offer-proposition-into-a-delivery) section), or in the case of a direct mail delivery, by editing the extraction file format.

   Propositions will be selected from the offers referenced in the delivery outline.

   >[!NOTE]
   >
   >Information regarding the offer rankings and weights is only saved in the proposition table if the offers are generated directly in the delivery.
-->
