---
product: campaign
title: Diffusions de campagnes marketing
description: En savoir plus sur les diffusions d'opérations marketing
feature: Campaigns, Resource Management, Cross Channel Orchestration
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 1d9638cb-0fc9-4d04-a9c5-bcab8f4ebe95
TQID: 'https://experienceleague.adobe.com/2qo8UUeTbMxMJse13-8HOB0dJXoSk0AKpNJamGTaqxs'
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
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '943'
ht-degree: 78%
---
# Diffusions de campagnes marketing {#marketing-campaign-deliveries}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter des diffusions à une campagne, démarrer des diffusions par e-mail ou mobile et démarrer des diffusions par publipostage direct afin de pouvoir les envoyer une fois les validations accordées.

>[!ENDSHADEBOX]

Orchestrer vos diffusions cross-canal dans vos campagnes : rationalisez vos communications avec Adobe Campaign par le biais d&#39;e-mails personnalisés, de SMS, de notifications push et de messages in-app. Vous pouvez utiliser des médias riches tels que des vidéos, des émoticônes ou des GIF et les intégrer directement.

Les diffusions peuvent être créées depuis le tableau de bord d&#39;une opération, un workflow d&#39;opération ou directement à partir de la vue d&#39;ensemble des diffusions. Une fois créées à partir d’une campagne, les diffusions y sont liées et sont consolidées au niveau de cette campagne.

## Création de diffusions {#create-deliveries}

Vous pouvez ajouter des diffusions à vos campagnes marketing de deux façons :

* À partir du lien **[!UICONTROL Ajouter une diffusion]** dans le tableau de bord de la campagne.

  ![Tableau de bord de la campagne avec le lien Ajouter une diffusion et la nouvelle fenêtre de diffusion pour sélectionner un modèle et un libellé.](assets/campaign_op_add_delivery.png)

  Une fois enregistrée, la diffusion est ajoutée dans le tableau de bord de la campagne.

* À partir d&#39;un workflow de campagne, sous l&#39;onglet **[!UICONTROL Ciblage et workflows]** en ajoutant la diffusion.

  ![Onglet Ciblage et workflows avec la palette Diffusions et un workflow se terminant par une activité de diffusion.](assets/campaign-wf-delivery.png)

  Une fois le workflow démarré, la diffusion est ajoutée dans le tableau de bord de la campagne.

Découvrez comment configurer et exécuter le flux de validation de diffusion [dans cette page](marketing-campaign-approval.md).

## Démarrage dʼune diffusion {#start-a-delivery}

Une diffusion peut être envoyée une fois toutes les validations accordées. Le processus d&#39;exécution de la diffusion dépend du canal.

* Pour les diffusions par e-mail ou canal mobile, voir [Démarrer une diffusion par e-mail ou mobile](#start-an-online-delivery)

* Pour les diffusions par publipostage direct, voir [Démarrer une diffusion par publipostage direct](#start-an-offline-delivery)

### Démarrer une diffusion e-mail ou mobile {#start-an-online-delivery}

Une fois toutes les demandes de validation approuvées, la diffusion passe au statut **[!UICONTROL Confirmation en attente]** et peut être démarrée. Les réviseurs pouvant démarrer la diffusion reçoivent une notification signifiant qu&#39;une diffusion est prête à être démarrée.

![Le résumé de la diffusion avec le bouton Confirmer la diffusion s&#39;affiche une fois toutes les validations accordées et le statut est En attente.](assets/confirm-delivery.png)

Les informations s’affichent également dans le tableau de bord de la campagne. Le lien **[!UICONTROL Confirmer la diffusion]** permet de lancer la diffusion.

![Tableau de bord de la campagne avec le lien Confirmer la diffusion sur une diffusion dont la confirmation est en attente.](assets/confirm-delivery-from-dashboard.png)

La confirmation de la diffusion est réservée aux administrateurs, ainsi qu&#39;à l&#39;opérateur ou au groupe d&#39;opérateurs explicitement mentionnés dans les propriétés de la diffusion ou de la campagne. Si aucun opérateur n&#39;est désigné, les administrateurs et le propriétaire de la campagne peuvent valider.

![Onglet Validations des propriétés de la diffusion affichant les validants pour chaque validation et pour le démarrage de la diffusion.](assets/select-delivery-reviewers.png)

Cependant, vous pouvez également permettre au propriétaire de la campagne de confirmer l&#39;envoi, même si des réviseurs spécifiques ont été définis dans les propriétés de la diffusion ou de la campagne. Pour ce faire, en tant qu&#39;administrateur, créez l&#39;option **NmsCampaign_Activate_OwnerConfirmation** et définissez la valeur sur **1**. Les options se trouvent dans le dossier **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]** de l’explorateur Campaign.


### Démarrer une diffusion par publipostage direct {#start-an-offline-delivery}

Une fois toutes les validations accordées, le statut de la diffusion passe à **[!UICONTROL En attente d&#39;extraction]**. Les fichiers d&#39;extraction sont créés via un [workflow technique](../workflow/technical-workflows.md) spécifique qui, selon sa configuration par défaut, démarre automatiquement lorsqu&#39;une diffusion par publipostage direct est en attente d&#39;extraction. Lorsqu&#39;un processus est en cours, il est affiché dans le tableau de bord et peut être modifié à partir de son lien.

Une fois le workflow d&#39;extraction exécuté correctement, le fichier d&#39;extraction doit être validé (sous réserve que la validation du fichier d&#39;extraction ait été sélectionnée dans le paramétrage de la diffusion). [En savoir plus](marketing-campaign-approval.md#approve-an-extraction-file).

Suivez les étapes ci-dessous pour valider le contenu et envoyer le fichier au fournisseur :

1. Une fois le fichier d’extraction approuvé, vous pouvez générer le BAT de l’e-mail de notification au routeur. Ce message e-mail est construit à partir d’un modèle de diffusion. Il doit être approuvé.

   Cette étape n&#39;est disponible que si l&#39;option **[!UICONTROL Activer l&#39;envoi et la validation des BAT (publipostage direct)]** est activée sous l&#39;onglet **[!UICONTROL Validations]** des paramètres avancés de la campagne.

   ![Fenêtre de validation des BAT avec Activer l&#39;envoi et la validation des BAT (publipostage direct) sélectionné et un groupe de BAT.](assets/enable-proof-validation.png)

1. Cliquez sur le bouton **[!UICONTROL Envoyer un BAT]** pour lancer la création des BAT.

   La cible des BAT doit avoir été préalablement définie.

   Vous pouvez créer autant de BAT que nécessaire. Ces derniers sont accessibles via le lien **[!UICONTROL Courrier...]** dans le détail de la diffusion.

1. Le statut de la diffusion passe alors à **[!UICONTROL À envoyer]**. Cliquez sur le bouton **[!UICONTROL Soumettre les BAT]** pour lancer le processus de validation.

1. La diffusion passe à l&#39;état **[!UICONTROL BAT à valider]** et un bouton permet d&#39;accepter ou refuser la validation.

   Vous pouvez alors accepter ou refuser cette validation, ou revenir à l&#39;étape d&#39;extraction

1. Une fois le BAT validé, le fichier d&#39;extraction est envoyé au routeur et la diffusion est terminée.

### Calcul des budgets et des coûts {#compute-costs-and-stocks}

L&#39;extraction du fichier lance deux processus : le calcul du budget et celui du stock. Les entrées de budget sont mises à jour.

* L&#39;onglet **[!UICONTROL Budget]** vous permet de gérer les budgets de la campagne. Le total des postes de coût est affiché dans le champ **[!UICONTROL Coût calculé]** de l&#39;onglet principal de la campagne et du programme auquel elle appartient. Les montants sont également répercutés dans le budget de la campagne.

  ![Onglet Budget de la campagne affichant le budget associé, le coût calculé et la liste des lignes de coût par diffusion.](assets/campaign-budget-tab.png)

  Le coût réel sera calculé au final en fonction des informations fournies par le routeur. Seuls les messages réellement envoyés sont facturés.

* Les stocks sont définis à partir du nœud **[!UICONTROL Administration > Gestion de campagnes > Stocks]** de l&#39;arborescence.

  ![Nœud Stocks de l&#39;explorateur Campaign avec le tableau de bord des stocks des prospectus de ventes et ses lignes de stock.](assets/campaign-stocks.png)

  Structures de coûts dans le nœud **[!UICONTROL Administration > Gestion de campagnes > Fournisseurs]**.

  ![Nœud Fournisseurs dans l&#39;explorateur Campaign avec le fournisseur de plans directeurs et sa liste de services.](assets/campaign-service-providers.png)

  Les lignes de stock sont visibles dans la section de stock. Pour définir le stock initial, ouvrez une ligne de stock. Le stock est réduit à chaque diffusion. Vous pouvez définir un niveau d’alerte et des notifications.


  >[!NOTE]
  >
  >Apprenez-en davantage sur les budgets [dans cette section](providers-stocks-and-budgets.md).
