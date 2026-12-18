---
title: Créer et publier votre modèle pour les messages transactionnels
description: Découvrez comment créer et publier votre modèle pour les messages transactionnels.
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 858c9216-c5a0-4bf9-b4b0-91e403293f73
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uHf2o7h-iEwuPhNgjT-sAOES0A-uzpye9UGgZkgxdOA'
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
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1586'
ht-degree: 74%
---
# Créer et publier votre modèle pour les messages transactionnels{#template-transactional-messages}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un modèle et son contenu, le tester avec des adresses de contrôle, un aperçu et des BAT, puis le publier afin de pouvoir envoyer des messages liés à des événements temps réel et par lots.

>[!ENDSHADEBOX]

Chaque événement peut déclencher un message personnalisé. Pour ce faire, vous devez créer un modèle de message correspondant à chaque type d&#39;événement. Les modèles contiennent les informations nécessaires à la personnalisation du message transactionnel. Vous pouvez également utiliser des modèles pour tester la prévisualisation des messages et envoyer des BAT à l&#39;aide d&#39;adresses de contrôle avant de les diffuser à la cible finale.

## Création du modèle{#create-message-template}

Pour créer un modèle de message, procédez comme suit :

1. Positionnez-vous au niveau du dossier **[!UICONTROL Message Center > Modèles de messages transactionnels]** dans l&#39;arborescence Adobe Campaign.
1. Dans la liste des modèles de messages transactionnels, cliquez avec le bouton droit de la souris et sélectionnez **[!UICONTROL Nouveau]** dans le menu contextuel ou cliquez sur le bouton **[!UICONTROL Nouveau]** situé au-dessus de la liste des modèles de messages transactionnels.

   ![Nouveau bouton dans la liste Modèles de messages transactionnels, utilisé pour créer un modèle de message](assets/messagecenter_create_model_001.png)

1. Dans la fenêtre de diffusion, sélectionnez le modèle de diffusion propre au canal que vous souhaitez utiliser.

   ![Liste des modèles de diffusion avec Android, publipostage direct, e-mail, iOS et modèles de messages transactionnels mobiles](assets/messagecenter_create_model_002.png)

1. Modifiez le libellé si nécessaire.
1. Sélectionnez le type d&#39;événement correspondant au message que vous souhaitez envoyer. Les types d&#39;événements destinés à être traités par Adobe Campaign doivent être créés au préalable. [En savoir plus](../send/transactional.md#create-event-types)

   ![Liste déroulante Type d&#39;événement dans la nouvelle fenêtre de diffusion des messages transactionnels, répertoriant les types d&#39;événements d&#39;achat et de commande](assets/messagecenter_create_model_003.png)

   >[!CAUTION]
   >
   >Un type d&#39;événement ne doit jamais être lié à plusieurs modèles.

1. Renseignez la nature et la description selon vos besoins, puis cliquez sur **[!UICONTROL Continuer]** pour créer le corps du message.

## Création du contenu{#create-message-content}

La définition du contenu du message transactionnel est la même que pour toutes les diffusions dans Adobe Campaign. Par exemple, pour une diffusion e-mail, vous pouvez créer du contenu au format HTML ou texte, ajouter des pièces jointes ou personnaliser l&#39;objet de diffusion. [En savoir plus](../start/create-message.md).

>[!CAUTION]
>
>Les images incluses dans le message doivent être accessibles publiquement. Adobe Campaign ne fournit pas de mécanisme de chargement des images pour les messages transactionnels.\
>Contrairement à JSSP ou webApp, `<%=` n’a pas de séquence d’échappement par défaut.
>
>Vous devez appliquer une séquence d’échappement correcte à chaque élément de données provenant de l’événement. Cette séquence d&#39;échappement dépend de l&#39;utilisation de ce champ. Par exemple, dans une URL, utilisez encodeURIComponent. Pour un affichage dans le code HTML, vous pouvez utiliser escapeXMLString.

Lorsque vous avez défini le contenu de votre message, vous pouvez intégrer les informations sur l’événement dans le corps du message et les personnaliser. Les informations sur l’événement sont insérées dans le corps du texte à l’aide de balises de personnalisation.

![Éditeur de contenu HTML avec le menu Message ouvert pour insérer des champs de personnalisation dans un message transactionnel](assets/messagecenter_create_content.png)

* Tous les champs de personnalisation proviennent de la payload.
* Il est possible de référencer un ou plusieurs blocs de personnalisation dans un message transactionnel. <!--The block content will be added to the delivery content during the publication to the execution instance.-->

Pour insérer des balises de personnalisation dans le corps d&#39;un message email, procédez comme suit :

1. Dans le modèle de message, cliquez sur l&#39;onglet correspondant au format de l&#39;e-mail (HTML ou texte).
1. Rédigez le corps du message.
1. Dans le corps du texte, insérez la balise à l&#39;aide des menus **[!UICONTROL Evénement temps réel>XML de l&#39;événement]**.

   ![Menu d’événements en temps réel avec XML d’événement sélectionné pour insérer une balise de personnalisation d’événement dans le contenu HTML](assets/messagecenter_create_custo_1.png)

1. Renseignez la balise en utilisant la syntaxe suivante : **nom de l’élément**.@**nom de l’attribut** comme illustré ci-dessous.

   ![Balises de personnalisation d&#39;événement dans le contenu HTML à l&#39;aide du nom d&#39;élément et de la syntaxe d&#39;attribut, une balise soulignée](assets/messagecenter_create_custo_2.png)

## Test du modèle de message transactionnel {#test-message-template}

### Ajout d’adresses de contrôle{#add-seeds}

Une adresse de contrôle vous permet d&#39;afficher une prévisualisation de votre message, d&#39;envoyer un BAT et de tester la personnalisation du message avant l&#39;envoi. Les adresses de contrôle sont liées à la diffusion et ne peuvent pas être utilisées pour d&#39;autres diffusions.

1. Dans le modèle de message transactionnel, cliquez sur l&#39;onglet **[!UICONTROL Adresses de contrôle]**, puis sur le bouton **[!UICONTROL Ajouter]**.

   ![Onglet Adresses de contrôle du modèle avec le bouton Ajouter en surbrillance](assets/messagecenter_create_seed_1.png)

1. Attribuez-lui un libellé afin de faciliter la sélection ultérieurement, puis saisissez l&#39;adresse de contrôle (e-mail ou téléphone portable selon le canal de communication).

1. Saisissez l’identifiant externe : ce champ facultatif vous permet de saisir une clé métier (ID unique, nom + adresse e-mail, etc.) commune à toutes les applications de votre site web, utilisée pour identifier vos profils. Si ce champ est également présent dans la base de données marketing Adobe Campaign, vous pouvez ensuite réconcilier un événement avec un profil dans la base de données.

   ![Boîte de dialogue Adresse de contrôle avec champs Libellé, E-mail et Identifiant externe renseignés](assets/messagecenter_create_seed_2.png)

1. Insérez les données de test. [En savoir plus sur les données de personnalisation dans la documentation de Campaign Classic v7](https://experienceleague.adobe.com/en/docs/campaign-classic/using/transactional-messaging/testing-message-templates#personalization-datal){target="_blank"}

   ![Boîte de dialogue d’adresse de contrôle avec des données de test dans la section Contenu, écrite au format XML pour le contexte d’événement](assets/messagecenter_create_custo_3.png)

1. Cliquez sur **[!UICONTROL OK]** pour valider la création de l&#39;adresse de contrôle.

1. Répétez l&#39;opération pour créer le nombre d&#39;adresses voulu.

   ![Onglet Adresses de contrôle répertoriant trois adresses de contrôle créées pour le modèle de diffusion Achat](assets/messagecenter_create_seed_6.png)

Une fois les adresses créées, vous pouvez accéder à la prévisualisation et à la personnalisation.

<!--
### Add personalization data{#personalization-data}

You can add data in the message template to test transactional message personalization. This will allow you to generate a preview or send a proof. If you install the **Deliverability** module, this data allows you to display a rendering of the messages for various desktop, web or mobile clients.

The purpose of this data is to test your messages before their final delivery. These messages do not coincide with actual data to be processed by Message Center.

However, the XML structure must be identical to that of the event stored in the execution instance, as shown below.

![](assets/messagecenter_create_custo_4.png)

This information enables you to personalize message content using personalization tags.

1. In the message template, click the **[!UICONTROL Seed addresses]** tab.
1. In the event content, enter the test information in XML format.

   ![](assets/messagecenter_create_custo_3.png)
-->

### Prévisualisation de vos messages transactionnels{#transactional-message-preview}

Lorsque vous avez créé une ou plusieurs adresses de contrôle, ainsi que le corps du message, vous pouvez afficher l&#39;aperçu de votre message et vérifier la personnalisation de ce dernier.

1. Dans le modèle de message, cliquez sur l&#39;onglet **[!UICONTROL Aperçu]**, puis sélectionnez **[!UICONTROL Une adresse de contrôle]** dans la liste déroulante.

   ![Onglet Aperçu avec le menu Tester la personnalisation ouvert et Une adresse de contrôle sélectionnée](assets/messagecenter_preview_1.png)

1. Sélectionnez l&#39;adresse de contrôle préalablement créée afin d&#39;afficher le message personnalisé.

   ![Boîte de dialogue de sélection des adresses de contrôle et aperçu affichant le contenu du message personnalisé](assets/messagecenter_create_seed_7.png)

### Envoyer un BAT {#send-proof}

Vous pouvez tester la diffusion du message en envoyant un BAT vers une adresse de contrôle créée précédemment.

L&#39;envoi d&#39;un BAT engage le même processus que pour toute diffusion.

En savoir plus sur les BAT dans [Envoyer un BAT](../send/preview-and-proof.md#proofs-send).

Toutefois, pour envoyer un BAT de message transactionnel, il vous faut exécuter les opérations suivantes :

* Création d&#39;une ou plusieurs [adresses de contrôle](#add-seeds) avec des données de test de personnalisation
* Création du contenu du message

Pour effectuer l&#39;envoi :

1. Cliquez sur bouton **[!UICONTROL Envoyer un BAT]** dans la fenêtre de diffusion.
1. Analysez la diffusion.
1. Corrigez les erreurs et validez la diffusion.

   ![Envoyez une boîte de dialogue de BAT affichant la préparation de la diffusion terminée avec les messages à envoyer et le bouton Confirmer la diffusion](assets/messagecenter_send_proof_001.png)

1. Vérifiez que le message est bien parvenu à l&#39;adresse de contrôle et que son contenu est conforme à ce que vous aviez paramétré.

   ![E-mail de BAT reçu avec les valeurs de personnalisation des données d&#39;adresse de contrôle soulignées](assets/messagecenter_send_proof_002.png)

Les BAT sont accessibles au niveau de chaque modèle, depuis l&#39;onglet **[!UICONTROL Suivi.]**

![Onglet Audit du modèle répertoriant les BAT envoyés, avec leurs messages à envoyer, traités et le nombre de succès](assets/messagecenter_send_proof_003.png)

#### Transition à partir de [!DNL Campaign Classic] v7 {#transition-from-v7}

Si vous [effectuez une transition à partir de Campaign Classic v7](../start/v7-to-v8.md), toutes les diffusions passent par le serveur de midsourcing (MID).

Cependant, lors de la création d’un modèle de message transactionnel, le routage nécessaire pour que le modèle soit utilisé avec succès est **diffusion e-mail interne**. Ce routage vous empêche d’envoyer des BAT.

Par conséquent, pour envoyer un BAT pour votre modèle de message transactionnel, vous devez modifier le routage de la diffusion e-mail interne vers le **compte de routage en midsourcing**.

![Onglet Général des propriétés de la diffusion avec le champ Routage et le compte de mid-sourcing Routage des e-mails sélectionné](assets/messagecenter_send_proof_004.png)

Une fois les BAT envoyés, vous devez redéfinir le routage sur la diffusion e-mail interne avant de publier le modèle de message transactionnel.

## Publier le modèle {#publish-message-template}

Lorsque le modèle de message créé<!-- on the control instance--> est terminé, vous pouvez le publier, ce qui vous permettra d’envoyer des messages liés à des événements temps réel et par lots.

<!--
This process will also publish it on all execution instances.

NOTE: When publishing transactional message templates, typology rules are also automatically published on the execution instances.

Publication lets you automatically create two message templates on the execution instances, which will allow you to send messages linked to real-time and batch events.
-->

>[!CAUTION]
>
>Chaque fois que vous apportez des modifications à un modèle, veillez à le republier pour que ces modifications soient effectives pendant la diffusion du message transactionnel.

1. Accédez au dossier **[!UICONTROL Message Center > Modèles de messages transactionnels]** de l’arborescence.
1. Sélectionnez le modèle que vous souhaitez publier<!--on your execution instances-->.
1. Cliquez sur **[!UICONTROL Publier]**.

   ![Publication de la boîte de dialogue de modèle avec Processus terminé et journal de la publication, après avoir cliqué sur Publier](assets/messagecenter_publish_template.png)

Lorsque la publication est terminée, les deux modèles de messages destinés à être appliqués aux types d&#39;événements temps réel et par lots sont créés dans le dossier **[!UICONTROL Administration > Exploitation > Exécution Message Center > Défaut > Modèles de messages transactionnels]**.

![Modèle publié dans la liste et ses deux modèles déployés dans le dossier Exécution Message Center](assets/messagecenter_deployed_model.png)

Une fois qu’un modèle est publié, si l’événement correspondant est déclenché, Adobe Campaign<!--execution instance-->reçoit l’événement, le lie au modèle transactionnel et envoie le message transactionnel correspondant à chaque destinataire.

<!--
>[!NOTE]
>
>If you replace an existing field of the transactional message template, such as the sender address, with an empty value, the corresponding field on the execution instance(s) will not be updated once the transactional message is published again. It will still contain the previous value.
>
>However, if you add a non-empty value, the corresponding field will be updated as usual after the next publication.
-->

## Dépublication d&#39;un modèle

Une fois qu’un modèle de message est publié <!--on the execution instances-->, il peut être dépublié.

* En effet, un modèle publié peut toujours être appelé si l&#39;événement correspondant est déclenché : si vous n’utilisez plus de modèle de message, il est recommandé de le dépublier. Vous éviterez ainsi d&#39;envoyer par erreur un message transactionnel indésirable.

  Par exemple, vous avez publié un modèle de message utilisé uniquement pour les campagnes de Noël. Vous pouvez le dépublier une fois la période de Noël terminée et le publier de nouveau l&#39;année suivante.

* En outre, vous ne pouvez pas supprimer un modèle de message transactionnel dont le statut est **[!UICONTROL Publié]**. Vous devez d&#39;abord le dépublier.

Pour dépublier un modèle de message transactionnel, procédez comme décrit ci-dessous.

1. Accédez au dossier **[!UICONTROL Message Center > Modèles de messages transactionnels]**.
1. Sélectionnez le modèle que vous souhaitez dépublier.
1. Cliquez sur **[!UICONTROL Dépublier]**.
1. Cliquez sur **[!UICONTROL Démarrer]**.

![Dépublication de la boîte de dialogue de modèle à l&#39;aide du bouton Démarrer, ouverte à partir du bouton Dépublier d&#39;un modèle publié](assets/message-center-unpublish.png)

Le statut du modèle de message transactionnel passe de **[!UICONTROL Publié]** à **[!UICONTROL En édition]**.

Une fois la publication annulée :

* Les deux modèles de message (appliqués aux types d’événements par lots et temps réel) sont supprimés<!-- from each execution instance-->.

  Ils n&#39;apparaissent plus dans le dossier **[!UICONTROL Administration > Exploitation > Exécution Message Center > Défaut > Modèles de messages transactionnels]**.

* Une fois la dépublication d’un modèle effectuée, vous pouvez le supprimer<!-- from the control instance-->.

  Pour ce faire, sélectionnez-le dans la liste et cliquez sur le bouton **[!UICONTROL Supprimer]** en haut à droite de l&#39;écran.
