---
product: campaign
title: Créer une campagne locale
description: Créer une campagne locale
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: b46530b5-cb81-40d7-b596-c7685359782a
TQID: https://experienceleague.adobe.com/hxeStkXhnSKoLew2gYv3nIDeoRjwgTYINF83w70aFxo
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2406'
ht-degree: 69%
---
# Créer une campagne locale{#creating-a-local-campaign}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un modèle d&#39;opération locale, créer le kit d&#39;opération et commander une opération afin de répondre à un besoin local de communication à l&#39;aide d&#39;un modèle d&#39;opération configuré par l&#39;entité centrale.

>[!ENDSHADEBOX]

Une campagne locale est une instance créée à partir d’un modèle référencé dans la liste des **[!UICONTROL kits de campagne]** avec un **planning d’exécution spécifique**. L’objectif est de répondre à un besoin local de communication en utilisant un modèle de campagne mis en place et configuré par l’entité centrale. Les principales étapes d’implémentation d’une campagne locale sont les suivantes :

**Pour l&#39;entité centrale**

1. Créer un modèle d&#39;opération locale.
1. Créer un kit de campagne à partir du modèle.
1. Publier le kit de campagne.
1. Valider les commandes.

**Pour l&#39;entité locale**

1. Commander l&#39;opération.
1. Exécuter l&#39;opération.

## Créer un modèle d&#39;opération locale {#creating-a-local-campaign-template}

Pour créer un kit de campagne, vous devez d’abord créer le **modèle d’opération** à partir du nœud **[!UICONTROL Ressources > Modèles]**.

Pour créer un nouveau modèle local, dupliquez le modèle **[!UICONTROL Campagne locale (opLocal)]** par défaut.

![La liste des modèles de campagne avec le menu contextuel de la campagne locale (opLocal) et l&#39;option Dupliquer mise en surbrillance](assets/mkg_dist_local_op_creation.png)

Nommez votre modèle d&#39;opération et renseignez les champs disponibles.

![Boîte de dialogue de la nouvelle campagne marketing avec les champs Libellé, Nature, Type d&#39;opération, Canal principal, Durée et Description](assets/mkg_dist_local_op_creation1.png)

Dans la fenêtre de la campagne, cliquez sur l&#39;onglet **[!UICONTROL Modifier]**, puis sur le lien **[!UICONTROL Paramètres avancés de la campagne...]**.

![Onglet Modifier la campagne avec le lien Paramètres avancés de la campagne dans la section Propriétés](assets/mkt_distr_4.png)

### Interface Web {#web-interface}

Dans l&#39;onglet **Marketing Distribué**, vous pouvez choisir le type d&#39;interface Web, les valeurs par défaut et indiquer les paramètres avancés à saisir lors de la commande par les entités locales.

L’interface web correspond à un formulaire à renseigner par l’entité locale lors de la commande de l’opération.

Sélectionnez le type d’interface web à appliquer aux opérations créées à partir du modèle :

![Onglet Marketing distribué avec liste de type Interface Web : Prédéfini, Par brief, Par formulaire, Par formulaire externe](assets/mkt_distr_1.png)

Quatre types d’interface web sont disponibles :

* **[!UICONTROL Par brief]** : l&#39;entité locale doit fournir une description où elle décrit les paramétrages de la campagne. Une fois la commande approuvée, l’entité centrale configure et exécute l’intégralité de la campagne.

  ![Page web de commande de campagne pour l’interface par brief avec les champs Ciblage et Description du contenu et le bouton Valider](assets/mkt_distr_6.png)

* **[!UICONTROL Par formulaire]** : l’entité locale a accès à un formulaire web où elle peut, par exemple, modifier le contenu, la cible, la taille maximale de la cible, ainsi que les dates de création et d’extraction grâce à des champs de personnalisation, selon le modèle utilisé. Il est possible pour l’entité locale d’évaluer la cible et de prévisualiser le contenu depuis ce formulaire web.

  ![Formulaire web de commande de campagne avec date de contact, canal préféré, segment d&#39;âge, image, champs de message et liens d&#39;évaluation](assets/mkt_distr_8.png)

  Le formulaire proposé est indiqué dans une application web qui doit être sélectionnée dans la liste déroulante du champ **[!UICONTROL Interface web]** qui se trouve dans le lien **[!UICONTROL Paramètres avancés de la campagne...]**. Pour plus d&#39;informations, consultez la section [Créer une opération locale (par formulaire)](examples.md#creating-a-local-campaign--by-form-).

  >[!NOTE]
  >
  >L’application web utilisée ici est un exemple. Vous devez créer une application web spécifique pour pouvoir utiliser un formulaire.

  ![Liste déroulante de l&#39;interface Web des paramètres avancés répertoriant les applications web telles que la personnalisation des commandes de Campaign](assets/mkt_distr_7.png)

* **[!UICONTROL Par formulaire externe]** : l’entité locale a accès aux paramètres de la campagne dans son extranet (pas dans Adobe Campaign). Ces paramètres sont identiques à ceux d’une **campagne locale (par formulaire)**.
* **[!UICONTROL Prédéfini]** : l’entité locale commande la campagne en utilisant le formulaire par défaut, sans la localiser.

  ![Formulaire de commande de campagne avec les champs Début, Fin, Affecté à, Réviseur 1 et 2 et Description, et un bouton Valider](assets/mkt_distr_5.png)

### Les valeurs par défaut {#default-values}


Sélectionnez les **[!UICONTROL Valeurs par défaut]** qui seront renseignées par les entités locales. Par exemple :

* les dates de contact et d&#39;extraction,
* les caractéristiques de la cible (segment d&#39;âge, etc.).

![Tableau des valeurs par défaut des paramètres avancés avec les valeurs Canal préféré, Date de contact et Quantité demandée](assets/mkg_dist_local_op_creation2.png)

Sélectionnez le **[!UICONTROL Programme d&#39;appartenance]** et le **[!UICONTROL Budget]**.

![Paramètres avancés avec programme marketing parent et champs Frais mis en surbrillance sous le tableau Valeurs par défaut](assets/mkg_dist_local_op_creation3.png)

### Validations {#approvals}

A partir du lien **[!UICONTROL Paramètres avancés de saisie de l&#39;opération...]**, vous pouvez définir le nombre maximum de validants.

![Paramètres avancés de la boîte de dialogue de saisie de la campagne avec les champs Nombre de réviseurs et Nombre de documents](assets/s_advuser_mkg_dist_add_valid_op1.png)

Les validants seront renseignés par l&#39;entité locale lors de la commande de l&#39;opération.

![Formulaire de commande de campagne avec les champs Début, Fin, Affecté à, Réviseur 1 et 2 et Description, et un bouton Valider](assets/mkt_distr_5.png)

Si l&#39;on ne souhaite pas renseigner de validants pour les opérations, le nombre de validants doit être défini à 0.

### Documents {#documents}

Vous pouvez permettre aux opérateurs et opératrices de l’entité locale d’associer des documents (fichiers texte, tableurs, images, descriptions de campagnes, etc.) à la campagne locale lors de la création de la commande. Le lien **[!UICONTROL Paramètres avancés de saisie de l’opération...]** permet de limiter le nombre de documents. Pour ce faire, il vous suffit de saisir le nombre maximal autorisé dans le champ **[!UICONTROL Nombre de documents]**.

![Le champ Nombre de documents est défini sur 2, le nombre maximal de documents défini lors de la création de la commande](assets/s_advuser_mkg_dist_local_docs.png)

Lors de la commande d’un kit de campagne, le formulaire propose d’associer autant de documents qu’indiqué dans le champ correspondant du modèle :

![Formulaire web de commande Campaign avec champs de chargement de fichier Document 1 et Document 2, plus champs de validant et de budget](assets/s_advuser_mkg_dist_add_docs.png)

Pour ne proposer aucun champ pour le téléchargement de documents, saisissez la valeur **[!UICONTROL 0]** dans le champ **[!UICONTROL Nombre de documents]**.

>[!NOTE]
>
>Les **[!UICONTROL paramètres avancés de saisie de l&#39;opération...]** peuvent être désactivés en cliquant sur **[!UICONTROL Ne pas afficher la page de saisie des paramètres de l&#39;opération]**.

![Paramètres avancés avec l&#39;option Ne pas afficher la page de saisie des paramètres de la campagne cochée](assets/s_advuser_mkg_dist_disable_op_parameters.png)

### Workflow {#workflow}

Dans l&#39;onglet **[!UICONTROL Ciblages et workflows]**, créez le workflow de la campagne qui collecte les **[!UICONTROL Valeurs par défaut]** définies dans les **[!UICONTROL Paramètres avancés de la campagne...]** et crée les diffusions.

![Onglet Ciblage et workflows avec un workflow par défaut : requête, Partage, Diffusion e-mail et Diffusion par publipostage direct](assets/mkg_dist_local_op_creation4b.png)

Double-cliquez sur l&#39;activité **[!UICONTROL Requête]** pour la paramétrer en fonction des **[!UICONTROL Valeurs par défaut]** définies.

![Activité Requête avec le lien Modifier la requête ouvrant un filtre où le segment Age est égal au segment Age de la commande actuelle](assets/mkt_dist_local_campaign_localize_query.png)

### Diffusion {#delivery}

Dans l&#39;onglet **[!UICONTROL Suivi]**, cliquez sur l&#39;icône **[!UICONTROL Détails]** pour avoir accès à la **[!UICONTROL Planification]** de la diffusion choisie.

![Liste des diffusions de l&#39;onglet Audit avec le bouton Détail ouvrant une diffusion dont l&#39;icône de Planification est mise en surbrillance](assets/mkg_dist_local_op_creation4c.png)

L&#39;icône **[!UICONTROL Planification]** vous permet de paramétrer la date de contact et d&#39;exécution de la diffusion.

![Boîte de dialogue de planification avec l&#39;option Planifier la diffusion sélectionnée et le calcul de la date de contact basé sur des champs supplémentaires](assets/mkg_dist_local_op_creation4d.png)

Au besoin, paramétrez la taille maximale de la diffusion :

![Boîte de dialogue des paramètres d’exclusion avec le champ Limiter la diffusion à , ouvert à partir de l’onglet Sélectionner les exclusions cibles](assets/mkg_dist_local_op_creation4e.png)

Localisez le HTML de votre diffusion. Par exemple, dans **[!UICONTROL Diffusion > Commande courante > Champs additionnels]**, utilisez le champ **[!UICONTROL Segment d’âge]** pour localiser la diffusion en fonction de l’âge de la cible.

![Boîte de dialogue de sélection du champ affichant le champ de données supplémentaires du code segment, inséré via Message et Autre](assets/mkt_dist_local_campaign_localize_html.png)

Enregistrez votre modèle de campagne. Vous pouvez désormais l’utiliser depuis la vue **[!UICONTROL Kits de campagne]** de l’onglet **[!UICONTROL Campagnes]**, en cliquant sur le bouton **[!UICONTROL Créer]**.

![Vue des packages de campagne avec bouton Créer ouvrant la boîte de dialogue du package de campagne avec le modèle et référencez la campagne](assets/mkt_distr_9.png)

>[!NOTE]
>
>Les modèles de campagne et leur paramétrage général sont présentés dans la section [Modèles de campagne marketing](../campaigns/marketing-campaign-templates.md).

## Créer le kit de campagne {#creating-the-campaign-package}

Pour mettre le modèle de campagne à la disposition des entités locales, il doit être ajouté dans la liste. Pour cela, l’entité centrale doit créer un nouveau kit.

Les étapes sont les suivantes :

1. Dans la section **[!UICONTROL Navigation]** de l’univers **Campagnes**, cliquez sur le lien **[!UICONTROL Kits de campagne]**.
1. Cliquez sur le bouton **[!UICONTROL Créer]**.

   ![Boîte de dialogue du package de campagne avec les champs Modèle, Campagne de référence, Libellé, Dossier et Planning d’exécution](assets/mkg_dist_add_an_entry.png)

1. La section supérieure de la fenêtre permet de sélectionner le modèle de kit de campagne défini [précédemment](#creating-a-local-campaign-template).

   Par défaut, le modèle **[!UICONTROL Nouveau kit d’opération (localEmpty)]** peut être utilisé pour les campagnes locales.

1. Définissez le libellé du kit de campagne, son dossier d’enregistrement et indiquez son planning de réalisation.

### Dates {#dates}

Les dates de début et de fin correspondent à la période de visibilité de l’opération dans la liste des kits de campagne.

La date de disponibilité est la date à partir de laquelle l&#39;opération est disponible auprès des entités locales (pour la commander).

>[!CAUTION]
>
>Si une entité locale n&#39;a pas réservé l&#39;opération avant la date limite d&#39;inscription, elle ne pourra pas y participer.

Ces informations sont accessibles depuis le message de notification adressé aux agences locales, comme dans l’exemple ci-dessous :

![Nouvel e-mail de notification d’entrée au catalogue avec lien Commander la campagne, planning du package et date de disponibilité de la campagne](assets/s_advuser_mkg_dist_local_notif.png)

### Audience {#audience}

Pour une opération locale, l&#39;entité centrale peut définir les entités locales impliquées en cochant l&#39;option **[!UICONTROL Restreindre le kit à un ensemble d&#39;entités locales]**.

![Boîte de dialogue du package Campaign avec l&#39;option Limiter le package à un ensemble d&#39;entités locales mise en surbrillance](assets/s_advuser_mkg_dist_create_mutual_entry3.png)

### Configurations supplémentaires {#additional-settings}

Lorsque le kit est enregistré, l&#39;entité centrale peut l&#39;éditer depuis l&#39;onglet **[!UICONTROL Edition]**.

![Onglet Modifier du package de la campagne Section générale avec le lien Paramètres de validation , les options de commande et le Planning d&#39;exécution](assets/mkg_dist_edit_kit.png)

Depuis l&#39;onglet **[!UICONTROL Général]**, l&#39;entité centrale peut :

* paramétrer le ou les validants du kit de campagne depuis le lien **[!UICONTROL Paramètres de validation...]**,
* revoir le planning de réalisation,
* ajouter ou supprimer des entités locales.

>[!NOTE]
>
>Par défaut, chaque entité ne peut commander qu&#39;une seule fois une **opération locale**.
>   
>Cochez l’option **[!UICONTROL Activer la création multiple]** pour lui permettre de créer plusieurs opérations locales à partir du kit de campagne.

![Onglet Modifier du package de la campagne avec l’option Activer la création multiple cochée et la liste des entités locales](assets/mkg_dist_local_op_multi_crea.png)

### Notifications {#notifications}

Lorsqu’une opération est disponible ou lorsque la date limite d’inscription est atteinte, un message est adressé aux opérateurs du groupe de notification indiqué au niveau de l’entité locale. Pour plus d&#39;informations, consultez la section [Entités organisationnelles](about-distributed-marketing.md#organizational-entities).

## Commander une opération {#ordering-a-campaign}

Les kits de campagne deviennent accessibles aux entités locales une fois qu’ils sont approuvés et que leur période d’implémentation a commencé. Les entités locales sont informées par e-mail de la disponibilité d’un nouveau kit de campagne (dès que sa date de disponibilité est atteinte).

>[!NOTE]
>
>Si des entités locales ont été indiquées lors de la création du kit de campagne, elles seules recevront une notification. Si aucune entité locale n’a été indiquée, toutes les entités locales recevront une notification.

![Un e-mail vous informe qu’un nouveau package est disponible, avec le lien Commander la campagne et les détails du planning du package](assets/mkg_dist_local_op_notification.png)

Pour utiliser une opération proposée par l&#39;entité centrale, l&#39;entité locale doit la commander.

Pour commander une opération :

1. Cliquez sur lien **[!UICONTROL Commander l&#39;opération]** dans le message de notification, ou sur le bouton correspondant dans la console Adobe Campaign.

   Saisissez votre ID et votre mot de passe pour commander la campagne. L’interface se compose d’un ensemble de pages définies dans une application web.

1. Renseignez les informations utiles dans la première page (libellé de la commande et commentaire) et cliquez sur **[!UICONTROL Suivant]**.

   ![Page web de commande de la campagne avec les champs de numéro de commande, d&#39;entité locale, de libellé de commande et de commentaire de commande et le bouton Suivant](assets/mkg_dist_subscribe_step1.png)

1. Renseignez les paramètres disponibles et validez la commande.

1. Une notification est adressée au responsable de l&#39;entité organisationnelle à laquelle appartient l&#39;agence locale, pour valider cette commande.

   ![Page web d&#39;approbation de commande avec options Accepter et Rejeter, champ Commentaire et bouton d&#39;approbation](assets/mkg_dist_subscribe_step3.png)

1. Les informations sont renvoyées aux entités locales et centrale. Si chaque entité locale ne voit que ses commandes, l’entité centrale peut visualiser toutes les commandes de toutes les entités locales, comme ci-dessous :

   ![Onglet Commandes du package de campagne répertoriant quatre commandes client d&#39;été avec le statut Disponible, la campagne, les dates de début et de fin](assets/mkg_dist_subscribe_central_view.png)

   Les opérateurs peuvent afficher le détail de la commande :

   ![Tableau de bord des commandes ouvert à partir de la liste Commandes avec le statut, le kit de campagne, l&#39;entité locale et les détails de la campagne](assets/mkg_dist_local_op_catalog_detail_1.png)

   L&#39;onglet **[!UICONTROL Edition]** contient les informations renseignées par l&#39;entité locale lors de la commande :

   ![Onglet Modifier la commande avec le libellé, l&#39;entité organisationnelle, le statut et le commentaire saisi par l&#39;entité locale](assets/mkg_dist_local_op_catalog_detail_1b.png)

1. La commande doit être validée par l&#39;entité centrale pour être définitive.

   ![Tableau de bord des commandes avec statut d’approbation en attente et bouton Approuver l’abonnement](assets/mkg_dist_local_op_catalog_detail_3.png)

   Pour plus d&#39;informations, consultez la section [Processus de validation](#approval-process).

1. L’opérateur local est alors notifié de la disponibilité de la campagne : elle est accessible à partir de la liste des kits de campagne de l’onglet **Campagnes**. La campagne peut alors être utilisée. Pour plus d&#39;informations, consultez la section [Accéder aux opérations](accessing-campaigns.md).

   L&#39;option **[!UICONTROL Démarrer le ciblage à la validation de la commande]** permet à l&#39;entité locale d&#39;exécuter l&#39;opération dès que sa commande a été validée.

   ![Liste des packages de campagne dans l&#39;onglet Campagnes avec un package local publié disponible à l&#39;utilisation](assets/mkg_dist_local_op_catalog_use.png)

## Valider une commande {#approving-an-order}

Pour confirmer la commande d&#39;une opération, l&#39;entité centrale doit la valider.

La vue d’ensemble **[!UICONTROL Commandes des campagnes]**, accessible à partir du lien correspondant dans l’onglet **Campagnes**, permet de visualiser l’état des commandes des campagnes et de procéder à leur validation.

>[!NOTE]
>
>Tant que la commande n&#39;est pas validée, les acteurs locaux peuvent la modifier.

### Processus de validation {#approval-process}

#### Notification par email {#email-notification}

Lorsqu&#39;une commande d&#39;opération est effectuée par une entité locale, les opérateurs validants de cette entité sont notifiés par email, comme dans l&#39;exemple ci-dessous :

![Validation de l&#39;e-mail de commande de campagne avec le lien Accepter ou refuser, les détails de la commande et du package et les dates limites](assets/mkg_dist_valid_notif_email.png)

>[!NOTE]
>
>La sélection des opérateurs validants est présentée dans la section [Validants](#reviewers). Ils peuvent accepter ou refuser la commande.

![Page web d&#39;approbation de commande avec l&#39;option Accepter sélectionnée, un commentaire et le bouton Approbation](assets/mkg_dist_command_valid_web.png)

#### Approuver via la console cliente {#approving-via-the-adobe-campaign-console}

La commande peut également être approuvée à partir de la console cliente, dans la vue d’ensemble des commandes de la campagne. Pour approuver une commande, sélectionnez-la et cliquez sur **[!UICONTROL Approuver la commande]**.

![Tableau de bord des commandes dans la console avec le bouton Approuver l’abonnement ouvrant la boîte de dialogue Accepter ou rejeter l’approbation](assets/mkg_dist_local_order_valid.png)

>[!NOTE]
>
>La campagne peut toujours être éditée et reconfigurée jusqu’à sa date de disponibilité. Les entités locales peuvent également rejeter la campagne en cliquant sur le bouton **[!UICONTROL Annuler]**.

#### Créer une campagne {#creating-a-campaign}

Lorsque la commande d&#39;une opération est validée, celle-ci peut être paramétrée et exécutée par l&#39;entité locale.

![Liste des packages de campagne avec les statuts Approuvé, Refusé et En édition. Clic sur le lien de la campagne](assets/mkg_dist_mutual_op_created.png)

Pour plus d&#39;informations, consultez la section [Accéder aux opérations](accessing-campaigns.md).

### Refuser une validation {#rejecting-an-approval}

L’opérateur validant peut refuser la validation d’un kit de campagne ou d’une commande.

![Action dans la boîte de dialogue du package avec l&#39;option Rejeter sélectionnée, un champ Commentaire et le bouton Approbation](assets/mkg_dist_do_not_valid.png)

Si l&#39;opérateur validant refuse une commande, la notification correspondante est automatiquement envoyée aux entités locales concernées : elle affiche le commentaire saisi par l&#39;opérateur ayant refusé la validation.

Les informations sont affichées dans la liste des kits de campagne ou dans la page des commandes de campagne. Si les réviseurs et réviseuses ont accès à la console cliente Adobe Campaign, les entités locales sont informées de ce rejet.

![Liste des kits d&#39;opération avec le badge Statut Rejeté mis en surbrillance sur un kit d&#39;opération local](assets/mkg_dist_do_not_valid_view.png)

Elles peuvent visualiser le commentaire saisi dans l’onglet **[!UICONTROL Édition]** du kit de campagne.

![Onglet Audit du package de campagne avec journal des validations indiquant une action rejetée, avec colonne Commentaire](assets/mkg_dist_do_not_valid_tab.png)

### Opérateurs validants {#reviewers}

Les opérateurs validants sont notifiés par email lorsqu&#39;une validation est requise.

Pour chaque entité locale, les opérateurs validants sont sélectionnés pour l’approbation des commandes d’opération et la validation de la campagne. Pour plus d’informations sur la sélection des opérateurs validants, voir la section [Entités organisationnelles](about-distributed-marketing.md#organizational-entities).

>[!NOTE]
>
>La validation de la commande ne doit pas encore être effective pour que cette sélection soit possible.

### Annuler une commande {#canceling-an-order}

L&#39;entité centrale a la possibilité d&#39;annuler une commande à partir du bouton **[!UICONTROL Supprimer]**, disponible dans le tableau de bord de la commande.

![Tableau de bord du package Campaign avec le menu Actions sur une commande et l&#39;option Supprimer mise en surbrillance](assets/mkg_dist_local_op_cancel.png)

L&#39;opération est alors annulée au niveau de la vue **[!UICONTROL Commandes d&#39;opérations]**.
