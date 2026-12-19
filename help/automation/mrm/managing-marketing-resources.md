---
product: campaign
title: Gérer des ressources marketing
description: Découvrez comment gérer les ressources marketing
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4d91fb7d-f846-4644-b83d-5a6a988ae297
TQID: 'https://experienceleague.adobe.com/YowEClSN-SSHkR3yXX57hKjwXY-6JUjakGlccGKS6V8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1434'
ht-degree: 80%
---
# Gestion des ressources marketing{#managing-marketing-resources}

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez comment ajouter, verrouiller, approuver et publier des ressources marketing, et les lier à des campagnes afin de suivre le statut et l’historique de chaque ressource à tout moment.

>[!ENDSHADEBOX]

Utilisez Adobe Campaign pour gérer et suivre les ressources marketing impliquées dans le cycle de vie de la campagne. Ces ressources marketing peuvent être un livre blanc, un fichier de données, un logo ou toute autre ressource liée à une campagne.

Pour chaque ressource marketing gérée via Adobe Campaign, vous pouvez contrôler à tout moment son statut, son historique et visualiser la version actuelle.

Par défaut, les ressources marketing sont stockées dans le dossier **[!UICONTROL MRM > Ressources marketing]** de l’explorateur Campaign.

## Ajouter une ressource marketing {#adding-a-marketing-resource}

Pour ajouter une ressource marketing, procédez comme suit :

1. Accédez à l’onglet **[!UICONTROL Campagnes]** et sélectionnez **[!UICONTROL Ressources marketing]**.

1. Cliquez sur le bouton **[!UICONTROL Créer]**.
   ![Liste des ressources marketing dans l&#39;onglet Campagnes avec le bouton Créer en surbrillance.](assets/add-a-mkt-resource.png)
1. Faites glisser et déposez le fichier dans la fenêtre Ressource marketing pour le télécharger sur le serveur Campaign. Vous pouvez également utiliser le lien **[!UICONTROL Télécharger le fichier sur le serveur...]**.
   ![Fenêtre de création de ressource marketing avec le lien Charger le fichier sur le serveur pour ajouter le fichier.](assets/mkt-resource-creation.png)

Une fois le téléchargement terminé, la ressource est ajoutée à la liste des ressources disponibles.

## Gérer des ressources marketing {#manage-marketing-resources}

Une fois le téléchargement effectué, la ressource marketing est disponible pour tous les opérateurs et opératrices Adobe Campaign. Ils peuvent la visualiser, en faire une copie pour la modifier ou mettre à jour le fichier sur le serveur.

![Tableau de bord des ressources marketing avec onglets Tableau de bord, Modifier et Prévisualiser, statut, fichier et opérateur affecté.](assets/open-a-marketing-resource.png)

Utilisez la liste déroulante **[!UICONTROL Affecté à]** dans l’onglet **[!UICONTROL Modifier]** pour sélectionner l’opérateur ou l’opératrice responsable de la ressource.

![Onglet Modifier d&#39;une ressource marketing avec la liste déroulante Affecté à ouverte d&#39;opérateurs.](assets/assign-a-mkt-resource.png)

Vous pouvez également sélectionner les opérateurs et opératrices ou les groupes d’opérateurs et d’opératrices chargés de la validation et de la publication des ressources. Pour accéder à ces options, cliquez sur le lien **[!UICONTROL Paramètres avancés]**.

Ces opérateurs et opératrices sont avertis par e-mail lorsque le processus de validation de la ressource est lancé.

Si aucun opérateur validant n&#39;est sélectionné, la ressource **[!UICONTROL ne pourra pas]** être soumise à validation.

L’onglet **[!UICONTROL Audit]** vous permet d’ajouter un relecteur ou une relectrice et de définir une date de disponibilité pour la ressource. Au-delà de cette date, la ressource reçoit le statut **[!UICONTROL En retard]**.

>[!NOTE]
>
>L’onglet **[!UICONTROL Historique]** contient le log de téléchargement et de mise à jour de la ressource. Le bouton **[!UICONTROL Détails]** permet de visualiser la version sélectionnée.
>
>L’onglet **[!UICONTROL Audit]** permet de su les actions effectuées sur la ressource : validations, refus de validation, commentaires associés ou publications.

### Verrouiller/déverrouiller une ressource {#locking-unlocking-a-resource}

Une fois créées, les ressources sont disponibles dans le tableau de bord des ressources marketing et les opérateurs et opératrices peuvent les éditer et les modifier.

Lorsqu’un opérateur ou une opératrice commence à travailler sur une ressource, il est recommandé de la verrouiller afin d’empêcher d’autres opérateurs ou opératrices de la modifier en même temps. La ressource est alors réservée : elle reste accessible, mais ne peut pas être publiée ou mise à jour sur le serveur par un autre opérateur ou une autre opératrice.

Une ressource marketing ne peut être verrouillée que si elle n’a pas été validée.

Pour verrouiller une ressource, vous devez cliquer sur le bouton **[!UICONTROL Verrouiller]** de la ressource dans le tableau de bord de la ressource.

![Tableau de bord des ressources marketing avec une flèche pointant vers le bouton Verrouiller.](assets/lock-a-resource.png)


Une fois la ressource mise à jour, cliquez sur le bouton **[!UICONTROL Verrouiller]** dans le tableau de bord de la ressource pour la rendre à nouveau accessible à tous les opérateurs et opératrices.

Un message spécifique vient avertir l&#39;opérateur qui souhaite y accéder :

![Message de l&#39;onglet Modifier indiquant que le fichier se trouve sur le serveur et est en cours de modification par un autre opérateur.](assets/mkt-resource-locked.png)

L’onglet **[!UICONTROL Tracking]** indique le nom de l’opérateur ou de l’opératrice qui a verrouillé la ressource.

![Onglet Audit d&#39;une ressource marketing avec le relecteur, la date de disponibilité, le propriétaire et l&#39;entrée de verrouillage dans le journal.](assets/mkt-resource-audit-tab.png)


>[!NOTE]
>
>Seul l’opérateur ou l’opératrice ayant verrouillé la ressource et les opérateurs et opératrices ayant des droits Administrateur sont autorisés à déverrouiller une ressource verrouillée.

### Forums de discussion {#discussion-forums}

Pour chaque ressource, l’onglet **[!UICONTROL Forum]** permet aux participant(e)s de partager des informations.

![Boîte de dialogue de forum de discussion sur une ressource marketing avec l’objet, le message et l’opérateur pour informer les champs.](assets/mkt-resource-forum.png)

En savoir plus dans la section [Forums de discussion](discussion-forums.md).

### Processus de validation {#approval-process}

La date de disponibilité prévue est affichée dans les détails de la ressource, si elle a été spécifiée dans l’onglet **[!UICONTROL Tracking]**. Une fois cette date atteinte, vous pouvez exécuter le processus de validation à l’aide du bouton **[!UICONTROL Soumettre à validation]** du tableau de bord de la ressource. La ressource adopte alors le statut **[!UICONTROL Validation en cours]**.

Pour valider une ressource, cliquez sur le bouton **[!UICONTROL Valider la ressource]** sur son tableau de bord.

![Tableau de bord des ressources marketing avec une flèche pointant vers le bouton Approuver la ressource.](assets/mkt-resouce-approve.png)

Les opérateurs ou opératrices habilités peuvent alors accepter ou refuser l’approbation. Cette action est à la fois possible à partir de l’e-mail envoyé (en cliquant sur le lien inclus dans le message de notification ) ou de la console cliente (en cliquant sur le bouton **[!UICONTROL Approuver]**).

La fenêtre de validation permet de saisir un commentaire.

![Action dans la boîte de dialogue Ressource avec les options Accepter et Rejeter, un champ Commentaire et le bouton Approbation.](assets/mkt-resource-approval-confirmation.png)

Accédez à l’onglet **[!UICONTROL Tracking]** pour consulter les validations.

>[!NOTE]
>
>En plus de l&#39;opérateur validant désigné au niveau de chaque ressource marketing, les opérateurs ayant les droits d&#39;administration et le responsable de la ressource sont habilités à valider une ressource marketing.

### Publier une ressource {#publishing-a-resource}

Une fois approuvée, la ressource marketing doit être publiée. Le processus de publication doit faire l’objet d’une mise en œuvre spécifique en fonction des exigences de l’entreprise. Ainsi, les ressources peuvent être publiées sur un extranet ou tout autre serveur, une information spécifique peut être transmise à un prestataire externe, etc.

Pour publier une ressource, cliquez sur le bouton **[!UICONTROL Publier]** situé dans sa zone d&#39;édition dans le tableau de bord des ressources marketing.

![Tableau de bord de la ressource marketing approuvée avec une flèche pointant vers le bouton Publier.](assets/mkt-resource-publish.png)

Vous pouvez également automatiser la publication d&#39;une ressource via un workflow.

Publier une ressource signifie la rendre disponible pour une utilisation (par exemple, dans une autre tâche). La publication proprement dite varie suivant la nature de votre ressource : pour un flyer, la publication peut consister à envoyer le fichier à un imprimeur, pour une page web, à la publier sur un site…

Pour qu’Adobe Campaign puisse effectuer la publication, vous devez créer un workflow adéquat et le lier à la ressource. Pour ce faire, ouvrez la boîte de dialogue **[!UICONTROL Paramètres avancés…]** de la ressource, puis sélectionnez le workflow de votre choix dans le champ **[!UICONTROL Post-traitement]**.

![Boîte de dialogue des paramètres avancés avec le champ Workflow de post-traitement sous Publication des ressources.](assets/mkt-resource-post-processing-wf.png)

Le workflow est lancé :

* Lorsque le validant de publication cliquera sur **[!UICONTROL Publier la ressource]** (ou, si aucun validant de publication n&#39;a été défini, le responsable de la ressource).
* Si la ressource est gérée via une tâche de création de ressource marketing, elle sera exécutée lorsque la tâche sera définie sur **[!UICONTROL Terminé]** à condition que la case **[!UICONTROL Publier la ressource marketing]** ait été cochée dans la tâche. [En savoir plus](creating-and-managing-tasks.md#marketing-resource-creation-task))

Si un workflow n’est pas lancé immédiatement (par exemple, si le workflow est arrêté), le statut de la ressource passe à **[!UICONTROL En attente de publication]**. Une fois le workflow démarré, le statut de la ressource passe à **[!UICONTROL Publié]**. Ce statut ne prend pas en compte les éventuelles erreurs dans le processus de publication. Vérifiez le statut de votre workflow pour vous assurer qu’il se soit exécuté correctement.

## Associer une ressource à une campagne {#linking-a-resource-to-a-campaign}

### Référencer une ressource marketing {#referencing-a-marketing-resource}

Les ressources marketing peuvent être associées aux campagnes, sous réserve que cette fonctionnalité ait été sélectionnée au niveau du [modèle de la campagne](../campaigns/marketing-campaign-templates.md).

Accédez à l’onglet **[!UICONTROL Modifier > Documents > Ressources]** dans le tableau de bord de la campagne, puis cliquez sur **[!UICONTROL Ajouter]** pour sélectionner la ressource visée.

![Onglet Ressources d’une campagne avec le bouton Ajouter et la boîte de dialogue de sélection des ressources marketing.](assets/link-a-mkt-resource-to-a-campaign.png)

Vous pouvez filtrer les ressources par statut, par nature ou par type, ou appliquer un filtre personnalisé.

Utilisez le bouton **[!UICONTROL Détails]** pour modifier et prévisualiser la ressource.

### Ajouter une ressource marketing à une composition de diffusion {#adding-a-marketing-resource-to-a-delivery-outline}

Les ressources marketing peuvent être associées à des diffusions via les compositions.

En savoir plus sur les compositions de diffusion dans [Diffusions de campagnes marketing](../campaigns/marketing-campaign-deliveries.md).

Pour ce faire, cliquez avec le bouton droit sur une composition de diffusion et sélectionnez **Nouveau > Ressource**.

![Menu contextuel des compositions de diffusion avec Nouveau et l&#39;option Ressource sélectionnée.](assets/mkt-resource-add-in-del-outline.png)

Saisissez le nom de la ressource et sélectionnez-la dans la liste déroulante **Ressource marketing**.

![Liste déroulante des ressources marketing de la composition de diffusion présentant les ressources disponibles à sélectionner.](assets/mkt-resource-select-in-del-outline.png)


## Gestion des stocks {#stock-management}

Vous pouvez associer une ressource marketing à un ou plusieurs stocks afin de gérer l’approvisionnement et, au besoin, en cas de stock insuffisant, afficher une alerte dans le tableau de bord.


Pour associer une ressource marketing à un stock, procédez comme suit :

1. Modifiez ou créez un stock. En savoir plus sur les stocks dans la [Gestion des stocks](../campaigns/providers-stocks-and-budgets.md#stock-management).

1. Ajoutez une ligne de stock et sélectionnez la ressource marketing correspondante.

   ![Boîte de dialogue de ligne de stock avec le champ Ressource marketing, le niveau de stock initial et le niveau d’alerte.](assets/mkt-resource-in-a-stock-line.png)

   Vous pouvez modifier la ressource sélectionnée à partir de l’icône **[!UICONTROL Modifier le lien]**, située à droite de la ressource.

1. Indiquez le stock initial et le stock d&#39;alerte puis enregistrez.

Le stock est indiqué dans l’onglet **Stocks** de la ressource marketing.
