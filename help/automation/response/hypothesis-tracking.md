---
product: campaign
title: Suivi des hypothèses
description: Découvrez comment effectuer un suivi des d'hypothèses dans la Gestion de la réaction (Response Manager) de Campaign
feature: Campaigns, Monitoring, Reporting
version: Campaign v8, Campaign Classic v7
audience: campaign
content-type: reference
topic-tags: response-manager
exl-id: 1dc6d03b-698c-4750-9563-0676fcd185df
TQID: 'https://experienceleague.adobe.com/MKJg0M0gWR9XvgsRkXvZqAkNx2IzLg24l9c4nG26r20'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: d72afaa0-c842-48c8-9a3c-51b7911edc1b
    internal-label: Response Management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '588'
ht-degree: 81%
---
# Suivi des hypothèses{#hypothesis-tracking}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire les indicateurs d&#39;une hypothèse, afficher les réactions des destinataires et ouvrir le rapport d&#39;hypothèse afin de pouvoir visualiser les résultats des hypothèses effectuées sur les campagnes et les diffusions.

>[!ENDSHADEBOX]

Le résultat des calculs des hypothèses est disponible à divers niveaux de la plateforme Adobe Campaign : les indicateurs calculés par les hypothèses et les réactions de la population cible peuvent être consultés depuis l&#39;hypothèse de mesure elle-même, ainsi que dans des rapports d&#39;hypothèses accessibles depuis les opérations et les diffusions.

## Résultats des hypothèses {#hypothesis-results}

### Indicators {#indicators}

Lorsque l’hypothèse a été calculée, plusieurs indicateurs de mesure sont automatiquement mis à jour. Ils sont disponibles dans l’onglet **[!UICONTROL Général]** de l’hypothèse.

![Onglet Général d&#39;une hypothèse terminée avec les indicateurs calculés par l&#39;hypothèse mis en surbrillance.](assets/response_hypothesis_delivery_example_010.png)

Ces indicateurs sont les suivants :

* **Nombre de contacts répondants** : nombre distinct d&#39;individus contactés qui répondent à l&#39;hypothèse.
* **Taux de réponse des contactés** : nombre de contacts répondants / total des contacts de la diffusion.
* **Nombre de contacts de la population témoin interrogés** : nombre de populations témoins correspondant à l’hypothèse.
* **Taux de réponse de la population témoin** : nombre de populations témoins interrogées / nombre total des populations témoins de la diffusion.
* **Nombres de réactions** : nombre d&#39;enregistrements dans la table contenant la relation entre les individus, l&#39;hypothèse et la table des transactions.

Vous pouvez obtenir la liste complète des indicateurs en cliquant sur le lien **[!UICONTROL Afficher la liste]** :

![Fenêtre en lecture seule des indicateurs ouverte à partir de Afficher la liste, affichant la liste complète des indicateurs et leurs valeurs.](assets/response_hypothesis_indicators_002.png)

Les informations données par les indicateurs sont les suivantes :

* **Chiffre d’affaires total de la population contactée** : somme des montants sur le nombre de personnes contactées.
* **Chiffre d’affaires total de la population témoin** : somme des montants sur le nombre de populations témoins.
* **Chiffre d&#39;affaires moyen des contactés** : somme des montants / nombre des contactés.
* **Chiffre d’affaires moyen de la population témoin** : somme des montants / population témoin.
* **Marge totale des contactés** : somme des marges sur le nombre des contactés.
* **Marge totale de la population témoin** : somme des marges sur population témoin.
* **Marge moyenne des contactés** : somme des marges / nombre des contactés.
* **Marge moyenne des populations témoins** : somme des marges / population témoin.
* **Chiffre d’affaire additionnel** : (Chiffre d’affaire moyen des personnes contactés - Chiffre d’affaire moyen de la population témoin)&#42;Nombre de personnes contactées
* **Marge additionnelle** : (Marge moyenne des contactés-Marge moyenne de la population témoin) / nombre de contactés
* **Coût moyen des contactés** : coût calculé de la diffusion / Nombre de contactés.
* **ROI** : coût calculé de la diffusion / Marge totale des contactés
* **ROI effectif** : coût calculé de la diffusion / Marge additionnelle.
* **Significativité** : contient les valeurs 0 à 3 selon que la campagne est plus ou moins significative.

### Réactions {#reactions}

Vous pouvez visualiser les réactions des destinataires aux hypothèses depuis l&#39;onglet **[!UICONTROL Réactions]**.

1. Lorsque le calcul de l&#39;hypothèse est terminé, positionnez-vous au niveau du noeud **[!UICONTROL Gestion de campagne > Hypothèses de mesure]** dans l&#39;arborescence d&#39;Adobe Campaign.
1. Sélectionnez l&#39;hypothèse voulue dans la liste et cliquez sur l&#39;onglet **[!UICONTROL Réactions]** afin de voir la liste des destinataires susceptibles de faire un achat suite à la campagne marketing.

   ![Onglet Réactions d&#39;une hypothèse répertoriant les répondants et si chacun d&#39;eux appartient à la population témoin.](assets/response_hypothesis_reactions_001.png)

## Rapports {#reports}

Le **[!UICONTROL Rapport des hypothèses]** permet de consulter les résultats des hypothèses appliquées aux opérations et diffusions. Il contient les indicateurs calculés par l’hypothèse (voir à ce propos la section [Indicateurs](#indicators)).

* **Au niveau d’une campagne** : cliquez sur le lien **[!UICONTROL Rapports]** de la campagne concernée et sélectionnez le **[!UICONTROL Rapport des hypothèses]**. Ce rapport contiendra la liste des diffusions de la campagne et les hypothèses calculées pour chacune des diffusions.

  ![Rapport d&#39;hypothèse au niveau d&#39;une opération répertoriant les hypothèses calculées pour chaque diffusion avec leurs indicateurs.](assets/response_hypothesis_campaign_report_001.png)

* **Au niveau d’une diffusion** : pour accéder au rapport, ouvrez la diffusion concernée, cliquez sur **[!UICONTROL Rapports]** dans l’onglet **[!UICONTROL Résumé]**, et sélectionnez le **[!UICONTROL Rapport des hypothèses]**. Si plusieurs hypothèses ont été calculées pour une même diffusion, le rapport contiendra l’ensemble des hypothèses.

  ![Rapport d&#39;hypothèse au niveau de la diffusion présentant les détails de l&#39;hypothèse, l&#39;état et les indicateurs calculés.](assets/response_hypothesis_delivery_report_001.png)
