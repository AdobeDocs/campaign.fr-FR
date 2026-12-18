---
product: campaign
title: Prestataires, stocks et budgets
description: Prestataires, stocks et budgets
feature: Budget Management, Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 1d4a98e6-af11-4645-864e-29aa5766d9d8
TQID: 'https://experienceleague.adobe.com/-9-67l8H1X7fXH708FbQc0Tu37mWAxpuFFvHfT9hQoo'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
subfeature_v2:
  - id: f4694696-6278-5131-97cc-3f6c23e232a2
    internal-label: Budget Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2300'
ht-degree: 83%
---
# Prestataires, stocks et budgets{#providers-stocks-and-budgets}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des fournisseurs de services et leurs structures de coûts, configurer la gestion des stocks et des commandes et calculer les budgets afin de pouvoir déterminer les coûts associés à une diffusion et gérer le stock concerné.

>[!ENDSHADEBOX]

Adobe Campaign vous permet de définir des prestataires qui seront impliqués dans les traitements réalisés dans les campagnes. Les informations relatives aux prestataires et les structures de coûts qui leur sont associées sont définies par l’administrateur ou l’administratrice Adobe Campaign, à partir de la vue principale. Le prestataire est référencé au niveau de la diffusion et ses structures de coûts permettent le calcul des coûts associés à cette diffusion ainsi que la gestion des stocks concernés.

## Créer les fournisseurs et leurs structures de coûts {#create-service-providers-and-their-cost-structures}

Chaque prestataire est enregistré dans une fiche avec ses coordonnées, ses modèles de prestation et les traitements associés.

Les prestataires sont paramétrés dans le dossier **[!UICONTROL Administration > Gestion de campagne]** de l’explorateur Campaign.

Les traitements réalisés dans les diffusions sont assurés par des prestataires, notamment pour les canaux publipostage direct et mobile. Ces prestataires peuvent par exemple être impliqués dans l’impression ou la distribution de messages. Ces traitements impliquent des configurations et des coûts spécifiques à chaque prestataire. La configuration des prestataires se déroule en quatre étapes :

1. Création du prestataire dans Adobe Campaign. [En savoir plus](#add-a-service-provider)

1. Définition des postes et structures de coûts des modèles de prestation qui lui sont associés. [En savoir plus](#define-cost-categories)

1. Configuration des traitements. [En savoir plus](#configure-processes-associated-with-a-service).

1. Référencement du fournisseur au niveau des campagnes. [En savoir plus](#associate-a-service-with-a-campaign).

### Créer un fournisseur et ses postes de coûts {#create-a-service-provider-and-its-cost-categories}

#### Ajouter un fournisseur {#add-a-service-provider}

Vous pouvez créer autant de prestataires que nécessaire pour vos diffusions. Pour ajouter un prestataire, les étapes sont les suivantes :

1. Cliquez sur le bouton **[!UICONTROL Nouveau]** situé au-dessus de la liste des fournisseurs.
1. Dans la section inférieure de la fenêtre, indiquez son nom et ses coordonnées.

   ![Liste des fournisseurs de services dans l&#39;Explorateur et un nouveau formulaire de fournisseur de services avec les champs Libellé, Nom interne et Commentaire](assets/add-a-supplier.png)

1. Cliquez sur le bouton **[!UICONTROL Enregistrer]** pour ajouter le prestataire dans la liste.

#### Définir des postes de coûts {#define-cost-categories}

Vous pouvez désormais associer des modèles de service à chaque fournisseur. Dans ces modèles, vous devez d&#39;abord identifier les postes de coûts et, au besoin, le stock concerné. Vous pouvez ensuite créer les règles de calcul des coûts pour chaque poste, via les structures de coûts. [En savoir plus](#define-the-cost-structure).

Un poste de coût est une entité contenant un ensemble de coûts éligibles pour un type de diffusion (e-mail, publipostage direct, SMS, etc.). Les postes de coûts sont regroupés dans les modèles de prestations associés aux fournisseurs. Chaque fournisseur peut référencer un ou plusieurs modèles de prestation.

Pour créer un modèle de prestation et définir son contenu, procédez comme suit :

1. Sous l&#39;onglet **[!UICONTROL Prestations]** du fournisseur, cliquez sur le bouton **[!UICONTROL Ajouter]** et nommez le modèle de prestation.

   ![Boîte de dialogue Service pour un nouveau modèle de service, onglet Général, avec les champs Libellé, Nom interne et Commentaire](assets/supplier-new-template.png)

1. Créez les catégories de coûts pour chaque type de traitement (diffusion par courrier/e-mail/etc. ou tâche). Pour ce faire, cliquez sur l’onglet **[!UICONTROL Catégories de coûts]**, puis sur le bouton **[!UICONTROL Ajouter]** et renseignez les paramètres de chaque catégorie de coût.

   ![Onglet Postes de coût avec le bouton Ajouter et la boîte de dialogue Poste de coût pour un poste Courrier et ses types de coûts](assets/add-cost-categories.png)

   * Saisissez un libellé pour ce poste de coût et sélectionnez le type de traitement concerné : diffusion par **[!UICONTROL Publipostage direct]**, **[!UICONTROL E-mail]**, **[!UICONTROL Mobile]**, etc.
   * Cliquez sur le bouton **[!UICONTROL Ajouter]** pour définir les types de coûts associés à ce poste.
   * Au besoin, associez une ligne de stock à chaque type de coût afin de reporter automatiquement les quantités utilisées sur les stocks existant.

     >[!NOTE]
     >
     >Les lignes de stock sont définies dans le nœud **[!UICONTROL Gestion des stocks]**. [En savoir plus](#stock-and-order-management).

1. Vous pouvez présélectionner une valeur pour ce poste de coût, qui est celle par défaut dans les postes de coûts des fournisseurs (au lieu d&#39;une valeur vide). Pour ce faire, activez l&#39;option **Oui** dans la colonne **[!UICONTROL Sélectionné]** pour le type de poste concerné :

   ![Boîte de dialogue Poste de coût avec l&#39;option Oui activée dans la colonne Sélectionné pour le type de coût Lettre](assets/default-cost-type.png)

   Au niveau de la diffusion, la valeur sera sélectionnée par défaut.

### Définir la structure de coûts {#define-the-cost-structure}

Une structure de coûts indique, pour chaque type de coût, les règles de calcul à appliquer.

Cliquez sur l’onglet **[!UICONTROL Structure de coûts]** pour configurer le calcul des coûts pour chaque catégorie et type de coût. Cliquez sur **[!UICONTROL Ajouter]** et saisissez la structure de coûts.

![Onglet Structure de coût avec le bouton Ajouter et la boîte de dialogue Définition de la structure de coût : canal, poste de coût, calcul](assets/add-cost-structure.png)

* Pour créer la structure de coûts, sélectionnez dans les listes déroulantes le type de message et la catégorie de coût concerné, ainsi que le type de coût auquel s’appliquera la règle de calcul. Le contenu de ces listes déroulantes reprend les informations renseignées à partir de l’onglet **[!UICONTROL Catégories de coût]**.

  Vous devez attribuer un libellé à la structure de coûts. Par défaut, elle présente la composition de diffusion suivante : **Catégorie de coût - Type de coût**.

  Vous pouvez toutefois le renommer : saisissez alors directement la valeur souhaitée dans le champ **[!UICONTROL Libellé]**.

* La formule de calcul du coût est définie dans la section inférieure de la fenêtre.

  Cette formule peut être fixe (quel que soit le nombre de message), ou calculée en fonction du nombre de messages.

  Lorsqu&#39;elle dépend du nombre de messages, la structure de calcul du coût peut être **[!UICONTROL Linéaire]**, **[!UICONTROL Linéaire par seuil]** ou **[!UICONTROL Constant par seuil]**.

#### Structure linéaire {#linear-structure}

Si le montant est toujours le même, pour un message (ou un lot de messages), et ce, quel que soit le nombre de messages total, sélectionnez un type de structure **[!UICONTROL Linéaire]** et saisissez le coût de chaque message.

Si ce montant s&#39;applique à un lot de messages, indiquez le nombre de messages concernés dans le champ **[!UICONTROL pour]**.

![Boîte de dialogue de structure de coût avec les options Par message et Linéaire sélectionnées, un montant de 4,00 pour 5 unités](assets/supplier_cost_structure_calc.png)


#### Structure linéaire par seuil {#linear-structure-by-threshold}

Si le montant s’applique par seuil pour chaque message, vous devez définir une structure de calcul **[!UICONTROL Linéaire par seuil]**. Dans ce type de structure de coûts, chaque message coûtera 0,13, par exemple, si le nombre total de messages se situe entre 1 et 100, puis coûtera 0,12 entre 100 et 1 000 messages envoyés, et 0,11 au-delà de 1 000 messages.

La configuration est la suivante :

![Boîte de dialogue Structure de coût avec le type Linéaire par seuil, une liste de seuils avec des montants et une valeur Au-delà](assets/supplier-cost-structure-linear.png)

Pour ajouter un seuil, cliquez sur le bouton **[!UICONTROL Ajouter]** situé à droite de la liste.

#### Structure constante par seuil {#constant-structure-by-threshold}

Enfin, vous pouvez configurer un calcul des coûts en fonction du nombre total de messages. Pour ce faire, sélectionnez une structure de calcul **[!UICONTROL Constante par seuil]**. Par exemple, le coût sera fixé à 12 pour 1 à 100 messages ; à 100 pour une diffusion de 101 à 1000 messages, et à 500 pour toute diffusion de plus de 1 000 messages, quel que soit le nombre total.

![Boîte de dialogue Structure de coût avec le type Constante par seuil, une liste de seuils avec des montants fixes et une valeur Au-delà](assets/supplier-cost-structure-constant.png)

### Configurer les traitements associés à un prestataire {#configure-processes-associated-with-a-service}

Vous pouvez associer des informations sur les traitements liés à une prestation depuis l&#39;onglet **[!UICONTROL Traitements]**. Cette section permet de configurer l&#39;envoi d&#39;informations au routeur.

![Onglet Tâches d’un service affichant les paramètres d’extraction de fichiers, d’e-mail de notification et de modèle de workflow de post-traitement](assets/cost-supplier-jobs.png)

* La section **[!UICONTROL Extraction de fichier]** indique le modèle d’export utilisé pour la diffusion lorsque cette prestation est sélectionnée. Vous pouvez indiquer le nom du fichier de sortie dans le champ **[!UICONTROL Fichier d’extraction]**. Le bouton situé à droite du champ permet d’insérer des variables.

* La section **[!UICONTROL E-mail de notification]** vous permet d’indiquer le modèle de notification aux prestataires après l’envoi des fichiers. Sélectionnez le modèle utilisé pour créer le message d’alerte et le groupe de personnes destinataires.

  Par défaut, les modèles de diffusion pour les messages de notification sont enregistrés dans le dossier **[!UICONTROL Administration > Gestion de campagne > Modèles des diffusions techniques]**, accessible à partir de la vue globale.

* La section **[!UICONTROL Post-traitement]** vous permet de sélectionner le workflow à lancer une fois la diffusion approuvée. Si un modèle de workflow est entré, une instance de workflow est automatiquement créée, puis lancée dès que la validation prend effet. Ce workflow peut, par exemple, envoyer le fichier d’extraction à un prestataire externe pour traitement.

### Associer un service à une campagne {#associate-a-service-with-a-campaign}

Les fournisseurs sont associés aux diffusions de campagnes. Ils sont référencés dans les modèles de diffusion pour offrir leurs services dans les diffusions créées via ce modèle.

Lorsqu’un service est sélectionné, les postes de coûts correspondant au type de diffusion (publipostage direct, e-mail, etc.) sont automatiquement indiqués dans le tableau central, ainsi que les options de traitement qui ont été définies.

>[!NOTE]
>
>Si aucune catégorie de coût n’est affichée lorsqu’une prestation est sélectionnée, cela signifie qu’aucune catégorie de coût n’a été définie pour ce type de traitement. Par exemple, pour une diffusion e-mail, si aucun type de catégorie de coût **[!UICONTROL E-mail]** n’a été défini, aucune catégorie ne s’affichera et la sélection du service n’aura aucun effet.

* Pour une diffusion courrier, vous pouvez sélectionner le service à partir de la fenêtre de configuration.

  ![Diffusion courrier avec la section Prestataire mise en surbrillance : champ Service et liste des postes de coûts](assets/supplier-mail-delivery-select.png)

* Pour une diffusion sur canaux mobiles, le mode de sélection est le même.
* Pour une diffusion par email, la prestation est sélectionnée à partir de l&#39;onglet **[!UICONTROL Avancé]** des propriétés de la diffusion, comme dans l&#39;exemple ci-dessous :

  ![Propriétés de diffusion, onglet Avancé, avec la section Prestataire affichant le champ Service et la liste des postes de coûts](assets/supplier-email-delivery-select.png)

La colonne **[!UICONTROL Montant à surcharger]** permet d&#39;ajouter un coût pour ce poste dans le contexte de la diffusion ou de la tâche concernée.

Vous pouvez définir une sélection obligatoire d&#39;un type de coût lors de la définition des postes de coût pour une diffusion. Pour ce faire, sélectionnez **[!UICONTROL Un type de coût doit être sélectionné]**.

![La boîte de dialogue Poste de coût avec l&#39;option A type de coût doit être cochée, au-dessus de la liste des types de coûts](assets/cost-type-must-be-selected.png)

## Gestion des stocks et des commandes {#stock-and-order-management}

Les types de coûts peuvent être associés à des lignes de stocks afin de gérer les alertes, suivre les approvisionnements et lancer des commandes.

Pour mettre en place la gestion des stocks et des commandes dans Adobe Campaign, et alerter les opérateurs en cas d&#39;approvisionnement insuffisant pour la réalisation d&#39;une diffusion, les étapes sont les suivantes :

1. Création des stocks et référencement des prestataires associés. [En savoir plus](#create-a-stock).

1. Ajout des lignes de stocks. [En savoir plus](#add-stock-lines).

1. Notification des opérateurs en cas d&#39;alerte. [En savoir plus](#alert-operators).

1. Commandes et approvisionnement [En savoir plus](#orders).

### Gestion des stocks {#stock-management}

Adobe Campaign peut alerter un groupe d’opérateurs et d’opératrices si le stock est épuisé ou a atteint un seuil minimum. Les niveaux de stock sont accessibles via le lien **[!UICONTROL Stocks]** de l’onglet **[!UICONTROL Campagnes]** à partir du lien **[!UICONTROL Autres choix]** dans la zone de navigation.

![Accueil Adobe Campaign, onglet Campagnes, avec la liste Stocks affichant les stocks disponibles](assets/stock-dashboard.png)

#### Créer un stock {#creating-a-stock}

Pour créer un nouveau stock, les étapes sont les suivantes :

1. Cliquez sur le bouton **[!UICONTROL Créer]** situé au-dessus de la liste des stocks.
1. Saisissez le libellé du stock et sélectionnez dans la liste déroulante le prestataire auquel il est associé. [En savoir plus](#create-service-providers-and-their-cost-structures).

#### Ajouter des lignes de stock {#add-stock-lines}

Un stock comprend différentes lignes de stock. Une ligne de stock contient une quantité initiale de ressources qui seront consommées par les diffusions. Chaque ligne de stock indique la quantité consommée, la quantité en stock et la quantité commandée.

Lorsque vous créez un stock, cliquez sur l&#39;onglet **[!UICONTROL Lignes de stock]** pour ajouter des lignes de stocks.

![Écran de modification des stocks, onglet Lignes de stock, répertoriant les lignes de stock avec les colonnes Stock initial, Consommé, En stock et Niveau d’alerte](assets/stock-new-lines.png)

Une fois le stock créé, utilisez son tableau de bord pour créer et surveiller les lignes de stock.

Cliquez sur le bouton **[!UICONTROL Créer]** pour ajouter de nouvelles lignes de stock.

![Tableau de bord des stocks avec le bouton Créer au-dessus d&#39;une liste de lignes de stock indiquant les quantités initiales, consommées et en stock](assets/add-stock-lines.png)

* Indiquez la quantité initialement en stock dans le champ **[!UICONTROL Stock initial]**. Les champs **[!UICONTROL Consommé]** et **[!UICONTROL En stock]** sont calculés automatiquement et mis à jour au fil des campagnes.

  ![Boîte de dialogue Ligne de stock, onglet Général, avec le stock initial, les quantités consommées et en stock et le champ Niveau d&#39;alerte](assets/create-new-stock-line.png)

* Indiquez, dans le champ **[!UICONTROL Niveau d’alerte]**, le seuil à partir duquel il faudra alerter les opérateurs et opératrices pour le renouvellement. Lorsque le niveau d’alerte est atteint, un message d’avertissement est affiché dans la fenêtre de validation des diffusions qui utilisent ce stock.

#### Associer un stock à des postes de coûts {#associate-a-stock-with-cost-categories}

Au niveau du prestataire, dans une prestation, une ligne de stock peut être référencée par l&#39;un de ses postes de coûts, comme ci-dessous :

![Boîte de dialogue Poste de coût avec une ligne de stock sélectionnée dans la liste déroulante Ligne de stock d&#39;un type de coût](assets/select-stock-line-supplier.png)

### Tracking des stocks {#stock-tracking}

#### Alerter les opérateurs {#alert-operators}

Une alerte s’affiche lorsqu’un stock référencé dans une diffusion est insuffisant. Par exemple, l’alerte suivante s’affiche lors de l’approbation d’un fichier d’extraction :

![Action de la boîte de dialogue de diffusion présentant une alerte de stock insuffisante avec les options Accepter et Rejeter avant l&#39;approbation du fichier](assets/stock-alert.png)

#### Les commandes {#orders}

Le sous-onglet **[!UICONTROL Commandes]** permet de visualiser les commandes en cours et d&#39;enregistrer de nouvelles commandes.

Pour enregistrer une commande, éditez la ligne de stock visée, cliquez sur le bouton **[!UICONTROL Ajouter]** et indiquez la date de livraison et la quantité commandée.

![Onglet Commandes de ligne de stock avec le bouton Ajouter et une boîte de dialogue Commande de stock avec les champs Date de livraison et Volume de la commande](assets/order-stocks.png)

>[!NOTE]
>
>Une fois la date de diffusion atteinte, la ligne de stock en commande disparaît automatiquement et la quantité renseignée dans le champ **[!UICONTROL Volume en commande]** passe dans l’onglet **[!UICONTROL Tracking]**. Cette quantité est automatiquement ajoutée au volume de stock.

L’onglet **[!UICONTROL Consommations]** contient le volume consommé par campagne. Les informations de cet onglet sont automatiquement renseignées en fonction des diffusions réalisées. Cliquez sur le bouton **[!UICONTROL Modifier]** pour ouvrir la campagne concernée.

## Calculer les budgets {#calculate-budgets}

### Principe {#principle}

Les coûts sont gérés pour les diffusions et les campagnes. En fonction de l’état d’avancement, ces coûts seront répercutés sur les budgets.

Les coûts de diffusion d’une opération sont consolidés au niveau de la campagne et les coûts de toutes les campagnes d’un programme sont répercutées au niveau du programme auquel elles sont associées. Les rapports dédiés permettent de suivre les budgets pour l’ensemble de la plateforme ou pour chaque plan et chaque programme.

### Mise en œuvre {#implementation}

Dans une campagne, lorsque vous sélectionnez le budget, vous devez saisir le montant initial. Les coûts calculés seront mis à jour automatiquement en fonction du degré d’engagement des montants renseignés (dépenses réalisées, prévues, réservées, engagées).


<!--
See [Calculating amounts](../../mrm/using/controlling-costs.md#calculating-amounts).

>[!NOTE]
>
>The procedure for creating budgets is presented in [Creating a budget](../../mrm/using/controlling-costs.md#creating-a-budget).
-->
