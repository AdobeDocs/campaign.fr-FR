---
product: campaign
title: Règles de cohérence
description: Règles de cohérence
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: dcb4ffcf-71e5-48a2-b0f7-42915a599652
TQID: 'https://experienceleague.adobe.com/KaybpQFNgtTiMgQOWX0-bNqPEMeWGWR8vb6qjZzr63k'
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
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1044'
ht-degree: 70%
---
# Règles de cohérence{#consistency-rules}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des règles de typologie de capacité, définir la charge maximale et exclure les messages excédentaires afin d&#39;éviter de surcharger la plateforme concernée par la diffusion des messages.

>[!ENDSHADEBOX]

Adobe Campaign garantit la cohérence des communications grâce à un ensemble de règles contenues dans les typologies de campagne. Leur objectif est de contrôler les diffusions envoyées aux personnes destinataires, comme le volume, la nature, la pertinence, etc.

Des règles de **capacité**, par exemple, peuvent éviter de surcharger la plateforme concernée par la diffusion de messages. Par exemple, les offres spéciales contenant un lien de téléchargement ne doivent pas être envoyées à un trop grand nombre de personnes à la fois, afin d’éviter de saturer le serveur ; les campagnes téléphoniques ne doivent pas dépasser la capacité de traitement des centres d’appels, etc.

## Contrôle de la capacité {#control-capacity}

Avant de diffuser des messages, vous devez vous assurer que votre organisation a la capacité (infrastructure matérielle) de traiter la diffusion, les réponses que la diffusion peut générer (messages entrants) et le nombre d’appels à assurer pour contacter les personnes abonnées (capacité de traitement du centre d’appel), etc.

Pour cela, créez des règles de typologie de type **[!UICONTROL Capacité]**.

Dans l’exemple suivant, nous créons une règle de typologie pour une campagne de fidélité par téléphone. Nous limitons le nombre des messages à 20 par jour, ce qui correspond à la capacité de traitement quotidienne d’un centre d’appel. Une fois la règle appliquée à deux diffusions, nous pouvons su la consommation via les logs.

Pour créer une règle de capacité, procédez comme suit :

1. Dans le dossier **[!UICONTROL Administration > Gestion de campagne > Gestion des typologies > Règles de typologie]**, cliquez sur **[!UICONTROL Nouveau]**.
1. Sélectionnez un type de règle **[!UICONTROL Capacité]**.

   ![Écran de création de règle de typologie avec l’option Capacité sélectionnée dans la liste déroulante Type de règle.](assets/campaign_opt_create_capacity_01.png)

1. Dans l’onglet **[!UICONTROL Capacité]**, créez les lignes de disponibilité : dans notre exemple, elles correspondent à des périodes pendant lesquelles les appels peuvent être passés. Sélectionnez une période de 24 heures et saisissez 150 dans la quantité initiale, ce qui indique que le centre d’appel peut traiter 150 appels par jour.

   ![Onglet Capacité avec la boîte de dialogue Modifier la ligne de disponibilité pour saisir la quantité de début, de fin et initiale.](assets/campaign_opt_create_capacity_02.png)

   >[!NOTE]
   >
   >Les lignes de disponibilité n&#39;ont qu&#39;un caractère indicatif. Si vous devez exclure des messages lorsque la limite de capacité est atteinte, consultez la section [Exclure des messages lorsque la limite de capacité est atteinte](#exclude-messages-when-capacity-limit-reached).

1. Associez cette règle à une typologie, puis référencez cette typologie au niveau de la diffusion pour appliquer cette règle de capacité. Voir à ce sujet la section [Appliquer une typologie à une diffusion](apply-rules.md#apply-a-typology-to-a-delivery).
1. Vous pouvez su la consommation dans les onglets **[!UICONTROL Consommations]** et **[!UICONTROL Capacité]**.

   Lorsqu&#39;une règle est utilisée dans une diffusion, les colonnes **[!UICONTROL Consommé]** et **[!UICONTROL Restant]** indiquent la charge utilisée, comme dans l&#39;exemple ci-dessous :

   ![Onglet Capacité affichant une ligne de disponibilité avec 150 quantités initiales, 200 consommées et -50 restantes.](assets/campaign_opt_create_capacity_03.png)

   Pour plus d’informations, consultez [cette section](#monitor-consumption).

## Définition de la charge maximale {#define-the-maximum-load}

Pour définir la charge maximale, vous devez définir les lignes de disponibilité. Pour ce faire, deux options sont disponibles : vous pouvez manuellement [créer une ou plusieurs lignes de disponibilité](#add-availability-lines-one-by-one) ou créer des plages de disponibilité. La fréquence de ces périodes peut être automatisée. [En savoir plus](#add-a-set-of-availability-lines).

### Ajout de lignes de disponibilité une par une {#add-availability-lines-one-by-one}

Pour créer une ligne de disponibilité, cliquez sur le bouton **[!UICONTROL Ajouter]** et sélectionnez **[!UICONTROL Ajouter une ligne de disponibilité]**. Saisissez la période de disponibilité et la charge disponible.

![Boîte de dialogue Modifier la ligne de disponibilité ouverte à partir du bouton Ajouter, avec les champs de début, de fin et de quantité initiale.](assets/campaign_opt_create_capacity_02.png)

Vous pouvez ajouter autant de lignes que nécessaires pour correspondre à votre capacité de traitement.

### Ajouter un ensemble de lignes de disponibilité {#add-a-set-of-availability-lines}

Pour définir des périodes de disponibilité pour une durée donnée, cliquez sur le bouton **[!UICONTROL Ajouter]** et sélectionnez l’option **[!UICONTROL Ajouter un ensemble de lignes de disponibilité]**. Indiquez la durée de chaque période et le nombre de périodes à créer.

Pour automatiser la fréquence de création des plages, cliquez sur le bouton **[!UICONTROL Changer]** et définissez la planification des plages.

![Boîte de dialogue Modifier la ligne de disponibilité avec Ajouter un ensemble de lignes de disponibilité sélectionnées et le bouton Modifier pour la planification.](assets/campaign_opt_create_capacity_07.png)

Par exemple, définissons un planning afin de créer les périodes de disponibilité pour tous les jours ouvrés, pour 10 appels par heure, entre 9h et 17h. Pour cela, les étapes sont les suivantes :

1. Sélectionnez le type de périodicité et les jours et heures de validité :

   ![Page Période de validité de l&#39;assistant Planifier la modification avec les dates de début et de fin valides sélectionnées dans un calendrier.](assets/campaign_opt_create_capacity_08.png)

1. Indiquez les dates de validité :

   ![Page Période de validité de l&#39;assistant de modification de planification avec la date de fin de validité sélectionnée dans un calendrier.](assets/campaign_opt_create_capacity_09.png)

1. Vérifiez ce planning avant de le valider :

   ![Page Résumé de l&#39;assistant de modification de planification avec la description de la planification et la liste des heures de lancement avant la fin.](assets/campaign_opt_create_capacity_10.png)

Le workflow **[!UICONTROL Prévisionnel]** crée automatiquement toutes les lignes correspondantes.

![Onglet Capacité de la règle du centre d&#39;appels répertoriant les lignes de disponibilité créées automatiquement par le planning.](assets/campaign_opt_create_capacity_12.png)

>[!NOTE]
>
>Nous vous recommandons de créer des lignes de disponibilité à partir d’imports de fichiers. Cet onglet vous permet de visualiser et de vérifier les lignes de consommation.

## Exclure des messages lorsque la limite de capacité est atteinte {#exclude-messages-when-capacity-limit-reached}

Les lignes de disponibilité n’ont qu’un caractère indicatif. Pour exclure les messages excédentaires, cochez l’option **[!UICONTROL Exclure de la cible les messages en sur-capacité]**. Dans ce cas, la capacité ne pourra pas être dépassée. Pour la même population que dans l’exemple précédent, la consommation et la capacité restante ne pourront pas excéder la quantité initiale :

![Onglet Capacité avec Exclure de la cible les messages en sur-capacité sélectionnés : 100 consommés, 50 restants.](assets/campaign_opt_create_capacity_04.png)

Le nombre maximum de messages qui peuvent être traités est réparti proportionnellement sur l’ensemble de la plage de disponibilité définie. Cela est particulièrement adapté aux centres d’appels, car leur nombre maximum d’appels par jour est limité. Dans le cas de diffusions par e-mail, l’option **[!UICONTROL Ne pas limiter la capacité instantanée de diffusion]** vous permet d’ignorer cette plage de disponibilité et d’envoyer vos e-mails en même temps.

![Onglet Capacité avec l&#39;option Ne pas limiter la capacité de diffusion instantanée sélectionnée, affichant 150 consommés et 0 restant.](assets/campaign_opt_create_capacity_05.png)

>[!NOTE]
>
>En cas de surcharge, les messages conservés sont sélectionnés selon la formule définie au niveau des propriétés de la diffusion.

![Onglet Typologie des propriétés de diffusion avec Paramètres de capacité : formule Capacité du canal du centre d’appels et importance.](assets/campaign_opt_create_capacity_06.png)

## Su de la consommation {#monitoring-consumption}

Par défaut, les règles de capacité n&#39;ont qu&#39;un caractère indicatif. Sélectionnez l&#39;option **[!UICONTROL Exclure de la cible les messages en sur-capacité]** pour que la charge définie ne puisse pas être dépassée. Dans ce cas, les messages excédentaires seront automatiquement exclus des diffusions utilisant cette règle de typologie.

Pour surveiller les consommations, consultez les valeurs affichées dans la colonne **[!UICONTROL Consommé]** de l&#39;onglet **[!UICONTROL Capacité]** de la règle de typologie.

![Onglet Capacité avec l&#39;option d&#39;exclusion sélectionnée, affichant 100 Consommé et 50 Restant sur 150 quantité initiale.](assets/campaign_opt_create_capacity_04.png)

Pour visualiser les lignes de consommation, cliquez sur l&#39;onglet **[!UICONTROL Consommations]** de la règle.
