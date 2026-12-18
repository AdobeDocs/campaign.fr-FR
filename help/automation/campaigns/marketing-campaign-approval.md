---
product: campaign
title: Configuration et gestion du processus de validation
description: Découvrez comment gérer les validations des campagnes marketing
feature: Approvals, Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 03be5058-436e-4de9-99a7-91d799aa17f6
TQID: 'https://experienceleague.adobe.com/YuwN3F1QHL4OR3KLaq2D2j-xxAGsuw4433TgKvMMzsI'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2825'
ht-degree: 85%
---
# Configuration et gestion du processus de validation {#approval-marketing-campaigns}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment activer les validations, sélectionner des réviseurs et passer en revue et valider les diffusions afin de pouvoir avertir les opérateurs lorsqu’une action est requise.

>[!ENDSHADEBOX]

Les méthodes et les personnes impliquées dans la création et la validation des campagnes marketing sont spécifiques à chaque organisation. Le processus de validation de la campagne implique la coordination de plusieurs parties prenantes à savoir des spécialistes marketing digital, des responsables de la diffusion, des gestionnaires de contenu et des propriétaires externes tels que des partenaires ou des fournisseurs.

Grâce à Adobe Campaign, vous pouvez configurer un flux de validation pour vos campagnes et notifier les opérateurs lorsqu&#39;une action est requise. Vous pouvez définir les validations pour chaque étape d&#39;une diffusion : ciblage, contenu, budget, extraction et envoi de BAT. Au fur et à mesure que vos diffusions de campagne passent par les différentes étapes de validation, Adobe Campaign compile un historique des modifications et d&#39;approbations, y compris les feedbacks, commentaires, demandes de modification et commentaires.

Des messages de notification sont envoyés aux opérateurs Adobe Campaign désignés comme réviseurs dans le but de les informer d&#39;une demande de validation.


Les opérateurs peuvent valider les demandes de plusieurs manières :

* À partir du message de notification. Le lien contenu dans l&#39;e-mail permet à l&#39;opérateur d&#39;accéder à Campaign à partir d&#39;un navigateur web. Une fois connecté, le réviseur peut choisir de valider ou non le contenu.
  ![E-mail de notification de validation du contenu avec le lien Approuver ou refuser le contenu de la diffusion et les détails de la diffusion.](assets/approval-content-email.png)

* À partir du tableau de bord de la campagne.
  ![Tableau de bord de Campaign dans la console Client avec le menu Validation ouvert et l’option Valider le ciblage mise en surbrillance.](assets/approval-from-dashboard.png)

* À partir du tableau de bord de la diffusion.
  ![Tableau de bord de la diffusion avec le menu Approbation ouvert, répertoriant le contenu Envoyer, Approuver le ciblage et Approuver le budget.](assets/approval-from-delivery-dashboard.png)

Les opérateurs peuvent accéder à la campagne ainsi qu&#39;à la diffusion à partir de la fenêtre de validation. Ils peuvent également saisir un commentaire.

![Action sur la fenêtre de diffusion avec les options Accepter ou Rejeter, un champ Commentaire et le bouton Validation de la cible.](assets/approval-target-confirm.png)

Une fois la validation effectuée par un opérateur, les informations sont affichées dans les tableaux de bord de la campagne et de la diffusion, ainsi que dans les logs.

![Section des approbations du tableau de bord de diffusion affichant le ciblage approuvé et le budget à approuver avec son échéance.](assets/approvals-from-delivery.png)

Les informations sont également disponibles dans les logs de validation de la diffusion, ainsi que dans le log de validation de la campagne. Ces logs sont accessibles à partir des onglets **[!UICONTROL Modifier > Audit > Validations]**.

![Onglet Validations du contrôle de la diffusion avec le planning des échéances de validation et une entrée de journal des validations pour le ciblage.](assets/approval-logs.png)


## Activer les validations{#enable-approvals}

Ces notifications de validation sont envoyées aux opérateurs spécifiés pour chaque traitement pour lequel la validation a été activée.

Elles peuvent être activées au niveau du modèle de campagne, au niveau de chaque campagne ou de la diffusion.

Tous les traitements qui doivent faire l&#39;objet d&#39;une validation sont sélectionnés dans le modèle de campagne, à partir de l&#39;onglet **[!UICONTROL Propriétés]** > **[!UICONTROL Paramètres avancés de la campagne...]** > **[!UICONTROL Validations]**. Les réviseurs ou groupes de réviseurs sont sélectionnés dans cet onglet. Ils reçoivent des notifications, sauf si cette option n&#39;est pas activée. [En savoir plus](#approving-processes).

Ces paramètres peuvent être remplacés pour chaque campagne créée à partir de ce modèle, et individuellement pour chaque diffusion. Parcourez le bouton **[!UICONTROL Propriétés]** de la diffusion, puis l&#39;onglet **[!UICONTROL Validations]**.

Dans l&#39;exemple ci-dessous, le contenu de cette diffusion courrier ne fera l&#39;objet d&#39;aucune validation :

![Onglet Validations des propriétés de la diffusion avec Activer la validation du contenu effacé tandis que les validations de la cible et du budget sont activées.](assets/approval-not-enabled.png)


>[!CAUTION]
>
>Vérifiez que les validants disposent des **autorisations appropriées** pour la validation et que leur zone de sécurité est correctement définie. [En savoir plus](#selecting-reviewers).

Le processus de validation des diffusions est détaillé dans la section [Vérification et validation des diffusions](#review-and-approve-deliveries).

## Sélection des validants {#select-reviewers}

Pour chaque type de validation, les opérateurs ou groupes d’opérateurs chargés de la validation sont sélectionnés dans la liste déroulante de la diffusion. Vous pouvez ajouter d’autres opérateurs à l’aide du lien **[!UICONTROL Modifier...]**. Cette fenêtre vous permet également de modifier la date limite de validation. Par défaut, les réviseurs disposent de trois jours à partir de la date de soumission pour valider un processus. Pour ajouter un rappel automatique, utilisez le lien **[!UICONTROL Ajouter un rappel]**.

![Onglet Approbations des paramètres avancés et fenêtre Modifier les réviseurs avec des réviseurs supplémentaires, retarder et Ajouter un rappel.](assets/add-reviewers.png)

Si aucun réviseur n&#39;est spécifié, le propriétaire de la campagne est responsable des validations et reçoit les notifications. Le propriétaire de la campagne est indiqué dans l&#39;onglet **[!UICONTROL Modifier > Propriétés]** de la campagne :

![Onglet Modifier la campagne avec le champ Affecté à mis en surbrillance pour définir le propriétaire de la campagne.](assets/campaign-owner.png)

Tous les autres opérateurs Adobe Campaign ayant des droits **[!UICONTROL Administrateur]** sont également habilités à valider les traitements. En revanche, ils ne reçoivent pas de notifications.

>[!NOTE]
>
>Par défaut, le propriétaire de la campagne ne peut pas effectuer de validation ni démarrer les diffusions si des opérateurs de validation ont été définis. En tant qu&#39;administrateur Adobe Campaign, vous pouvez modifier ce comportement et permettre aux propriétaires de campagnes de valider/démarrer des diffusions en créant l&#39;option **NmsCampaign_Activate_OwnerConfirmation**, définie sur **1**.


Si une liste de réviseurs est définie, un traitement est validé lorsqu&#39;un réviseur le valide. Le lien de validation n&#39;est alors plus disponible dans les tableaux de bord de la campagne et de la diffusion. Lorsque l’envoi de notifications est activé et qu’un autre validant clique sur le lien de validation du message de notification, il est alors averti qu’un autre opérateur a déjà validé le traitement.

![E-mail de notification confirmant que le ciblage de la diffusion a déjà été validé par un autre opérateur.](assets/delivery-target-already-approved.png)


## Révision et validation des diffusions {#review-and-approve-deliveries}

Pour chaque campagne, vous pouvez valider la cible de diffusion, le [contenu de diffusion](#approving-content) et les coûts. Les opérateurs et opératrices Adobe Campaign en charge de l’approbation peuvent être avertis par e-mail et accepter ou refuser l’approbation à partir de la console cliente ou via une connexion web. [En savoir plus](#approving-processes).

Pour les diffusions courrier, les opérateurs Adobe Campaign peuvent visualiser le fichier d&#39;extraction avant l&#39;envoi au routeur et, au besoin, modifier le format et relancer l&#39;extraction. [En savoir plus](#approve-an-extraction-file).

Une fois ces phases de validation achevées, la diffusion peut être lancée. [En savoir plus](marketing-campaign-deliveries.md#start-a-delivery).

>[!NOTE]
>
>Les processus qui nécessitent une validation sont sélectionnés dans le modèle de campagne. [En savoir plus](marketing-campaign-templates.md).
>

### Étapes de validation d’une diffusion {#approving-processes}

Les étapes qui doivent être approuvées apparaissent dans le tableau de bord de la campagne (dans la console cliente ou l’interface web). Elles apparaissent également dans la table de tracking des diffusions et dans le tableau de bord des diffusions.

![Résumé de diffusion avec le menu Validation répertoriant Soumettre du contenu, Valider le ciblage et Valider le budget.](assets/delivery-approval-actions.png)

Pour chaque diffusion de l&#39;opération, il est possible de valider les traitements suivants :

* **Valider le ciblage, le contenu, le budget**

  Lorsque les options **[!UICONTROL Activer la validation de la cible]**, **[!UICONTROL Activer la validation du contenu]** ou **[!UICONTROL Activer la validation du budget]** sont sélectionnées dans la fenêtre de paramétrage de la validation, les liens correspondants s&#39;affichent dans les tableaux de bord de la campagne et des diffusions.

  ![Onglet Validations des paramètres avancés avec les options Activer la validation du contenu, de la cible, du budget et de l&#39;extraction et leurs réviseurs.](assets/template-activate-6.png)

  >[!NOTE]
  >
  >La validation du budget n&#39;est disponible que si celle de la cible est activée dans la fenêtre de paramétrage de la validation. Le lien de la validation du budget ne s&#39;affiche qu&#39;une fois la cible analysée.

  Lorsque les options **[!UICONTROL Assigner l&#39;édition du contenu]** ou **[!UICONTROL Validation externe du contenu]** sont sélectionnées dans la fenêtre de paramétrage de la validation des traitements, le tableau de bord propose respectivement les liens **[!UICONTROL Contenu disponible]** et **[!UICONTROL Validation externe du contenu]**.

  La validation du contenu permet d&#39;accéder aux BAT envoyés.

* **Valider l&#39;extraction (diffusion courrier)**

  Lorsque l&#39;option **[!UICONTROL Activer la validation de l&#39;extraction]** est sélectionnée dans la fenêtre de paramétrage de la validation des traitements, le fichier extrait doit être validé avant que le routeur puisse être notifié.

  L&#39;option **[!UICONTROL Valider le fichier]** est disponible dans les tableaux de bord des campagnes et des diffusions.

  ![Page de diffusion web avec le bouton Approuver le fichier et la fenêtre Action sur la diffusion pour accepter ou rejeter le fichier.](assets/approve-file-preview.png)

  Vous pouvez prévisualiser le fichier de sortie avant la validation. La prévisualisation du fichier d&#39;extraction affiche uniquement un modèle de données. Le fichier entier n&#39;est pas chargé.

* **Valider les diffusions associées**

  L&#39;option **[!UICONTROL Activer la validation individuelle de chaque diffusion associée]** est utilisée pour une diffusion principale associée à des diffusions secondaires. Par défaut, cette option n&#39;est pas sélectionnée afin d&#39;effectuer une validation globale de la diffusion principale. Si cette option est sélectionnée, chaque diffusion doit être validée individuellement.

  ![Onglet Validations des paramètres avancés avec Activer la validation individuelle de chaque diffusion associée sélectionnée.](assets/enable-ind-approval.png)


>[!NOTE]
>
>Dans un workflow de ciblage, si une erreur liée à un problème de configuration se produit lors de la préparation du message, le lien **[!UICONTROL Redémarrer la préparation des messages]** s&#39;affiche sur le tableau de bord. Corrigez lerreur et utilisez ce lien pour redémarrer la préparation des messages tout en contournant létape de ciblage.


### Validation d’un contenu {#approve-content}

>[!CAUTION]
>
>Pour approuver un contenu, un cycle de BAT est obligatoire. Les BAT vous permettent d’approuver l’affichage des informations, les données de personnalisation et de vérifier que les liens fonctionnent.
>
>Les fonctionnalités de validation du contenu décrites ci-dessous se rapportent à la diffusion du BAT.

Il est possible de configurer un cycle de validation du contenu. Pour ce faire, sélectionnez l’option **[!UICONTROL Activer la validation du contenu]** dans la fenêtre des paramètres de validation. Les étapes principales du processus de validation de contenu sont les suivantes :

1. Après la création d&#39;une nouvelle diffusion, le responsable de l&#39;opération clique sur le lien **[!UICONTROL Soumettre le contenu]**, dans le tableau de bord de l&#39;opération, pour lancer le cycle de validation du contenu.

   >[!NOTE]
   >
   >Si vous avez sélectionné, dans la fenêtre de paramétrage de la validation des traitements, l&#39;option **[!UICONTROL Activer l&#39;envoi des BAT]** (pour une diffusion email) ou **[!UICONTROL Activer l&#39;envoi et la validation des BAT]** (pour une diffusion courrier), l&#39;envoi des BAT se fait automatiquement.

1. Un email de notification est envoyé au responsable du contenu. Celui-ci choisit alors de valider ou non le contenu :

   * à travers l&#39;e-mail de notification : l&#39;e-mail de notification contient un lien vers les BAT déjà envoyés, et éventuellement vers un rendu du message dans les différents webmails, si l&#39;option **Délivrabilité** est activée pour cette instance.

   * à partir de la console cliente ou de l’interface web, du tracking des diffusions, du tableau de bord de la diffusion ou du tableau de bord de la campagne. Ce tableau de bord de la campagne permet de visualiser la liste des BAT envoyés, en cliquant sur le lien **[!UICONTROL Inbox rendering…]**. Pour afficher leur contenu, cliquez sur l’icône **[!UICONTROL Détail]** situé à droite de la liste.

1. Un email de notification est envoyé au responsable de la campagne pour l’informer de la validation ou de la non-validation du contenu. La personne responsable de la campagne peut à tout moment relancer le cycle de validation du contenu. Pour ce faire, cliquez sur le lien de la ligne **[!UICONTROL Statut du contenu]** du tableau de bord de la campagne (au niveau de la diffusion), puis cliquez sur **[!UICONTROL Réinitialiser la validation du contenu pour la soumettre à nouveau]**.

#### Assigner l’édition du contenu {#assign-content-editing}

Cette option vous permet de définir une personne responsable de l’édition du contenu, par exemple un ou une webmaster. Si l’option **[!UICONTROL Assigner l’édition du contenu]** est sélectionnée dans la fenêtre de paramétrage de la validation, plusieurs étapes de validation sont ajoutées entre la création de la diffusion et la diffusion de l’e-mail de notification à la personne responsable du contenu :

1. Après la création d&#39;une nouvelle diffusion, le responsable de l&#39;opération clique sur le lien **[!UICONTROL Soumettre l&#39;édition du contenu]**, dans le tableau de bord de l&#39;opération, pour lancer le cycle d&#39;édition du contenu.

1. Le responsable de l&#39;édition du contenu reçoit un email l&#39;informant de la mise à disposition du contenu.

1. Il se connecte à la console cliente, ouvre la diffusion et la modifie via un assistant simplifié, qui lui permet de modifier l’objet, le contenu HTML et texte, ainsi que d’envoyer des BAT.

   >[!NOTE]
   >
   >Si vous avez sélectionné, dans la fenêtre de paramétrage de la validation des traitements, l&#39;option **[!UICONTROL Activer l&#39;envoi des BAT]** (pour une diffusion email) ou **[!UICONTROL Activer l&#39;envoi et la validation des BAT]** (pour une diffusion courrier), l&#39;envoi des BAT se fait automatiquement.

1. Lorsqu&#39;il a terminé l&#39;édition du contenu de la diffusion, le responsable de l&#39;édition du contenu peut mettre le contenu à disposition.

   Pour cela, ils peuvent :

   * le lien **[!UICONTROL Contenu disponible]** dans la console cliente Adobe Campaign.
   * le lien contenu dans le message de notification.
     L&#39;opérateur peut ajouter un commentaire avant de soumettre le contenu au responsable de l&#39;opération.
     Le message de notification permet au réviseur de valider ou refuser le contenu qui lui a été soumis.

#### Validation externe du contenu {#external-content-approval}

Cette option vous permet de définir un opérateur ou une opératrice externe en charge de la validation du rendu de la diffusion, par exemple la cohérence de la communication de la marque, les taux, etc. Lorsque l’option **[!UICONTROL Validation externe du contenu]** est sélectionnée dans la fenêtre des paramètres de validation, plusieurs étapes de validation sont ajoutées entre la validation du contenu et la diffusion de la notification à la personne en charge de la campagne :

1. Le responsable externe du contenu reçoit un email de notification l&#39;informant que le contenu a été validé et que la validation externe doit être effectuée.
1. L&#39;email de notification propose des liens vers les BAT envoyés, lui permettant de visualiser le rendu de la diffusion, et un bouton pour valider ou refuser le contenu de la diffusion.

Ces liens ne sont disponibles que si un ou plusieurs BAT ont été envoyés. Dans le cas contraire, le rendu de la diffusion n’est disponible que via la console cliente ou l’interface web.

### Validation d’un fichier d’extraction {#approve-an-extraction-file}

Pour les diffusions hors ligne, Adobe Campaign génère un fichier d’extraction qui, selon la configuration, est envoyé au routeur. Son contenu dépend du modèle d’export utilisé.

Une fois le contenu, le ciblage et le budget validés, la diffusion passe à l&#39;état **[!UICONTROL Extraction en attente]**, en attendant le lancement du workflow d&#39;extraction pour les opérations.

A la date de la demande d&#39;extraction, le fichier d&#39;extraction est créé et la diffusion passe à l&#39;état **[!UICONTROL Fichier à valider]**.

Vous pouvez visualiser le contenu du fichier extrait (en cliquant sur son nom), le valider, ou, au besoin, modifier le format et relancer l&#39;extraction, via les liens proposés dans le tableau de bord.

Une fois le fichier validé, vous pouvez envoyer l’e-mail de notification au routeur. [En savoir plus](marketing-campaign-deliveries.md#start-an-offline-delivery).

## Modes de validation {#approval-modes}

Les traitements peuvent être validés dans le tableau de bord de la campagne, dans l&#39;onglet Tracking des diffusions, dans le tableau de bord de la diffusion ou dans l&#39;e-mail de notification envoyé aux réviseurs.

### Valider dans le tableau de bord {#approval-via-the-dashboard}

Pour approuver un traitement à partir de la console cliente ou de l’interface web, cliquez sur le lien adéquat dans le tableau de bord de la campagne.

Par exemple, une fois l&#39;analyse de diffusion exécutée :

1. Sélectionnez **[!UICONTROL Valider le ciblage]**.

![Tableau de bord de la campagne avec le menu déroulant Validation ouvert et les options Approuver le contenu et Approuver le ciblage.](assets/target-validation-from-console.png)

1. Dans la fenêtre contextuelle, vérifiez les informations à valider.
1. Sélectionnez **[!UICONTROL Accepter]** ou **[!UICONTROL Refuser]** et saisissez éventuellement un commentaire. Ce commentaire s&#39;affiche dans les logs de validation.
1. Confirmez votre choix en utilisant le bouton **[!UICONTROL Validation de la cible]**.

![Action sur la fenêtre de diffusion avec l&#39;option Accepter sélectionnée, un commentaire saisi et le bouton Validation de la cible mis en surbrillance.](assets/confirm-validation-from-console.png)


Lorsqu&#39;un traitement a déjà été validé par un opérateur, le lien de validation n&#39;est pas proposé.

Si un traitement a été rejeté, les informations sont affichées dans le tableau de bord de la diffusion de la manière suivante :

![Le tableau de bord de la diffusion affichant la validation de la cible a été rejeté avec le bouton Valider le ciblage et le statut Ciblage rejeté .](assets/target-approval-rejected.png)


### Valider depuis les messages de notification {#approval-via-notification-messages}

Pour approuver un traitement à partir d&#39;un [message de notification](#notifications) :

1. Cliquez sur le lien dans la notification.
1. Connectez-vous à Adobe Campaign.
1. Vérifiez les informations à approuver.
1. Sélectionnez **[!UICONTROL Accepter]** ou **[!UICONTROL Refuser]** et saisissez éventuellement un commentaire.
1. Validez. Votre choix et votre commentaire s&#39;affichent dans les logs de validation.

>[!NOTE]
>
>Si des alertes ont été générées par le traitement, un message d&#39;avertissement est affiché dans la notification.

### Suivre la validation{#approval-tracking}

Les logs de validation sont disponibles dans l&#39;interface utilisateur :

* Dans le log des validations de la campagne, sous-onglet **[!UICONTROL Validations]** de l&#39;onglet **[!UICONTROL Modifier > Audit]** :

  ![Modification de la campagne > Audit > Sous-onglet Validations répertoriant le journal des validations avec la diffusion, l’action, le type et l’approbateur.](assets/approval-tracking-from-campaign.png)

* Dans le log des diffusions de la campagne, sous-onglet **[!UICONTROL Diffusions]** de l&#39;onglet **[!UICONTROL Modifier > Audit]** :

  ![Sous-onglet Modification de la campagne > Audit > Diffusions répertoriant chaque diffusion avec ses statuts de ciblage et de contenu.](assets/approval-tracking-from-campaign-deliveries.png)

* Au niveau de chaque diffusion, le statut des validations peut être consulté en cliquant sur l&#39;option **[!UICONTROL Afficher/cacher le log]** de l&#39;onglet **[!UICONTROL Résumé]** :

  ![Onglet Résumé de la diffusion avec le lien Masquer/afficher les journaux en surbrillance et les journaux d’approbation affichés ci-dessous Approbations.](assets/approval-tracking-delivery-dashboard.png)

* Ces informations sont également accessibles depuis l&#39;onglet **[!UICONTROL Audit > Validations]** de chaque diffusion :

  ![Audit de la diffusion > Onglet Validations répertoriant le journal des validations avec la date, l&#39;action, le type, l&#39;approbateur et le commentaire.](assets/approval-tracking-delivery-tab.png)

>[!NOTE]
>
>Une fois qu&#39;un opérateur a validé ou refusé un traitement, les autres réviseurs ne peuvent plus le modifier.

### Validations automatiques/manuelles {#automatic-and-manual-approval}

Lors de la création d’un workflow de ciblage, lorsque la validation est automatique (mode par défaut), Adobe Campaign propose le lien de validation ou envoie une notification dès qu’un ciblage est à valider.

Pour sélectionner le mode de validation (manuelle ou automatique), cliquez sur l&#39;onglet **[!UICONTROL Modifier > Propriétés]** de la campagne ou du modèle de campagne, puis sur l&#39;option **[!UICONTROL Paramètres avancés de campagne...]**, et enfin sur l&#39;onglet **[!UICONTROL Validations]**.
par
![Onglet Approbations des paramètres avancés avec le menu déroulant Mode d&#39;approbation ouvert, affichant Automatique et Manuel.](assets/approval-mode.png)

>[!NOTE]
>
>Le mode de validation sélectionné sera appliqué à toutes les diffusions de la campagne.

Lorsqu’un workflow de ciblage est en cours de construction, la validation manuelle permet d’éviter de créer des liens de validation ou d’envoyer automatiquement des notifications. Le tableau de bord de la campagne propose alors un lien **[!UICONTROL Soumettre le ciblage pour validation]** afin de lancer manuellement le processus de validation.

Un message de confirmation permet d&#39;autoriser les validations sur les traitements sélectionnés pour cette diffusion.

Les boutons de validation sont alors affichés dans le tableau de bord de la campagne (au niveau de cette diffusion), dans le tableau de bord de la diffusion et dans le tracking des diffusions. Si les notifications sont activées, elles seront parallèlement envoyées.

Ce mode d&#39;activation des validations permet de travailler sur des recherches de ciblage sans notifier les opérateurs validants de façon intempestive.

## Notifications {#notifications}

Les notifications sont des e-mails spécifiques envoyés aux réviseurs et réviseuses pour les informer qu’un processus est en attente de validation. Lorsque l’opérateur ou l’opératrice clique sur le lien contenu dans le message, une page d’authentification s’affiche. Après connexion, l’opérateur ou l’opératrice peut consulter les informations et approuver ou rejeter le traitement. Un commentaire peut également être saisi dans la fenêtre de validation.

Le contenu des emails de notification peut être personnalisé. Voir [Contenu des notifications](#notification-content).

### Activation/désactivation de la notification {#enabling-disabling-notification}

Par défaut, les messages de notification sont envoyés si l’approbation du traitement correspondant est activée dans le modèle de campagne, la campagne ou la diffusion. Toutefois, les notifications peuvent être désactivées afin d’autoriser les approbations à partir de la console cliente uniquement.

Pour cela, modifiez la fenêtre de validation de la campagne ou du modèle de campagne concerné (onglet **[!UICONTROL Modifier > Propriétés]** > **[!UICONTROL Paramètres avancés de la campagne...]** > **[!UICONTROL Validations]**) et cochez l&#39;option **[!UICONTROL Ne pas activer l&#39;envoi des notifications]**.

![Onglet Approbations des paramètres avancés avec l&#39;option Ne pas activer l&#39;envoi de notifications sélectionnée.](assets/enable-disable-notifications.png)

### Contenu des messages de notification {#notification-content}

Le contenu des notifications est défini dans un modèle spécifique : **[!UICONTROL Notification des validations pour la campagne marketing]**. Ce modèle est enregistré dans le dossier **[!UICONTROL Administration > Gestion de campagne > Modèles des diffusions techniques]** de l’arborescence Adobe Campaign.
