---
title: Configurer des e-mails avec Adobe Campaign
description: Découvrez comment configurer des e-mails dans Adobe Campaign.
feature: Email
role: User
level: Beginner
exl-id: 36033255-1e75-41c1-9816-126777f7330a
version: Campaign v8, Campaign Classic v7
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1563'
ht-degree: 76%
---
# Configurer et envoyer la diffusion {#configure-delivery}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment définir la priorité de diffusion, envoyer en plusieurs vagues, confirmer la diffusion et planifier l’envoi afin d’équilibrer la charge et d’éviter la sur-sollicitation d’une population.

>[!ENDSHADEBOX]

Accédez aux paramètres de diffusion pour configurer d’autres paramètres et définir comment envoyer vos messages. Vous pouvez définir une [priorité](#delivery-priority) de diffusion, configurer des [vagues](#sending-using-multiple-waves) et tester l’envoi de votre diffusion. Une fois cette configuration terminée, vous pouvez confirmer l’envoi comme décrit dans [Confirmer la diffusion](#confirm-delivery). Les messages sont alors envoyés immédiatement ou selon le [planning](#schedule-delivery-sending) de diffusion.

## Configurer des paramètres supplémentaires {#delivery-additional-parameters}

Avant d’envoyer la diffusion, vous pouvez définir les paramètres d’envoi dans les propriétés de la diffusion, via l’onglet **[!UICONTROL Diffusion]**.

![Onglet Diffusion des propriétés avec les paramètres de priorité, vagues, reprises, personnalisation et format du mail](assets/delivery-properties-delivery.png)

### Priorité de diffusion {#delivery-priority}

Utilisez l’option **[!UICONTROL Priorité de diffusion]** pour modifier l’ordre d’envoi de vos diffusions en configurant leur niveau de priorité, de **[!UICONTROL Très basse]** à **[!UICONTROL Très haute]** (la valeur par défaut étant **[!UICONTROL Normale]**).

### Nombre de lots {#delivery-batch-quantity}

Utilisez l’option **[!UICONTROL Nombre de messages groupés]** pour définir le nombre de messages regroupés dans un même package de diffusion XML. Si le paramètre est défini sur 0, les messages sont automatiquement regroupés. La taille du paquet est définie par le calcul `<delivery size>/1024`, avec un minimum de 8 messages et un maximum de 256 messages par package.

>[!IMPORTANT]
>
>Lorsque vous créez la diffusion en dupliquant une diffusion existante, vous réinitialisez également ce paramètre.

### Tester lʼenvoi de votre diffusion

Utilisez l’option **[!UICONTROL Tester la diffusion par SMTP]** pour tester la diffusion via SMTP. La diffusion est traitée jusqu’à la connexion au serveur SMTP mais n’est pas envoyée : pour chaque destinataire de la diffusion, Campaign se connecte au serveur du fournisseur SMTP, exécute la commande SMTP RCPT TO et ferme la connexion avant la commande SMTP DATA.

>[!NOTE]
>
>* Cette option ne doit pas être définie en midsourcing.
>
>* En savoir plus sur la configuration du serveur SMTP dans la [documentation de Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/additional-configurations/configure-delivery-settings.html?lang=fr#smtp-relay){target="_blank"}.

## Envoi en plusieurs vagues {#sending-using-multiple-waves}

Pour équilibrer la charge, vous pouvez diviser les diffusions en plusieurs lots. Configurez le nombre de lots et leur proportion par rapport à l’ensemble de la diffusion.

### Activer les vagues {#enable-waves}

Pour définir le vagues, procédez comme suit :

1. Ouvrez les propriétés de la diffusion, puis cliquez sur l’onglet **[!UICONTROL Diffusion]**.
1. Sélectionnez l’option **[!UICONTROL Envoyer en plusieurs vagues]**, puis cliquez sur le lien **[!UICONTROL Définition des vagues...]**.

   ![Onglet Diffusion avec Envoi à l’aide de plusieurs vagues sélectionnées et le lien Définir des vagues mis en surbrillance](assets/delivery-define-waves.png)

### Configurer des vagues {#config-waves}

>[!NOTE]
>
>Vous ne pouvez définir la taille et le délai qu’entre deux vagues consécutives. Le critère de sélection des personnes destinataires pour chaque vague ne peut pas être configuré.

Vous pouvez définir la taille de chaque vague ou les ajouter à un calendrier.

* **Définissez la taille de chaque vague**. Par exemple, si vous saisissez **[!UICONTROL 30 %]** dans le champ correspondant, chaque vague représentera 30 % des messages inclus dans l’envoi, à l’exception de la dernière vague qui représentera 10 % des messages.

  Dans le champ **[!UICONTROL Période]**, définissez le délai entre le démarrage de deux vagues consécutives. Par exemple, si vous saisissez **[!UICONTROL 2 j]**, la première vague démarre immédiatement, la deuxième démarre dans deux jours, la troisième dans quatre jours, etc.

  ![Boîte de dialogue de définition des vagues avec des vagues de taille égale définies sur 30 % et une période 2d entre les vagues](assets/delivery-waves-size.png)

* **Définissez un calendrier pour l’envoi de chaque vague**.  Par exemple, la première vague représente 25 % du nombre total de messages inclus dans la diffusion et démarre immédiatement. Les deux vagues suivantes terminent la diffusion et sont définies pour commencer à six heures d’intervalle.

  Dans la colonne **[!UICONTROL Début]**, indiquez le délai entre le démarrage de deux vagues consécutives. Dans la colonne **[!UICONTROL Taille]**, saisissez un nombre fixe ou un pourcentage.

  ![Boîte de dialogue de définition des vagues avec un calendrier de trois vagues : 25 % à 0 s, 50 % à 6 h et 25 % à 6 h](assets/delivery-waves-calendar.png)

### Vérification de la planification des vagues {#check-waves}

Une règle de typologie spécifique, la **[!UICONTROL Vérification de la planification des vagues]**, garantit que la dernière vague est planifiée avant la limite de validité de la diffusion. Les typologies de campagne et leurs règles, configurées dans l’onglet **[!UICONTROL Typologie]** des propriétés de diffusion, sont présentées dans [Règles de typologie et typologies](../../automation/campaign-opt/campaign-typologies.md#typology-rules)<!--ref TBC-->.

>[!IMPORTANT]
>
>* Veillez à ce que les dernières vagues ne dépassent pas la date limite de la diffusion qui est définie dans l’onglet **[!UICONTROL Validité]**. Sinon, certains messages peuvent ne pas être envoyés. En savoir plus sur la période de validité d&#39;une diffusion dans [Période de validité](delivery-failures.md#valid-period).
>
>* Lors de la configuration des dernières vagues, veillez également à définir assez de temps pour les reprises. En savoir plus sur les reprises dans [Gestion des reprises](delivery-failures.md#retries).
>
>* Les vagues sont planifiées à partir de la date de contact de la diffusion. Si la diffusion démarre après l’heure prévue d’une ou de plusieurs vagues, ces vagues en retard sont toutes envoyées ensemble au lieu d’être espacées.

### Surveiller les vagues {#monitor-waves}

Pour su vos envois, accédez aux logs de diffusion. Voir [Envoyer et surveiller vos emails](send.md).

Vous pouvez visualiser les diffusions qui ont déjà été envoyées dans les vagues traitées (statut **[!UICONTROL Envoyé]**) et celles à envoyer dans les vagues restantes (statut **[!UICONTROL En attente]**).


### Exemples de vagues {#samples-waves}

Les deux exemples ci-dessous constituent les cas d&#39;utilisation les plus fréquents de plusieurs vagues.

* **Lors de la phase de démarrage**

  Lorsque vous envoyez des e-mails à l’aide d’une nouvelle plateforme, rien n’est plus suspect pour un FAI (fournisseur d’accès internet) que les adresses IP qui ne sont pas reconnues. Si des e-mails sont subitement envoyés en masse, le FAI les range souvent dans le courrier indésirable.

  Pour éviter que les e-mails soient marqués comme spam, vous pouvez augmenter progressivement le volume d’envoi à l’aide de vagues. Cela permet d’entamer la phase de démarrage en douceur et de réduire le nombre total d’adresses invalides.

  Pour ce faire, utilisez l’option **[!UICONTROL Planifier les vagues selon un calendrier]**. Par exemple, définissez la première vague sur 10 %, la deuxième sur 15 %, etc.

  ![Calendrier de définition des vagues avec cinq vagues de taille croissante, de 10 % à 30 %, à 12 h d&#39;intervalle](assets/delivery-waves-ex-ramp-up.png)

* **Campagnes avec un centre d’appel**

  Lorsque vous gérez une campagne de fidélisation par téléphone, votre organisation a une capacité de traitement des appels limitée pour contacter les personnes abonnées.

  Grâce aux vagues, vous pouvez limiter le nombre de messages à 20 par jour, par exemple, ce qui correspond à la capacité de traitement quotidienne d’un centre d’appel.

  Pour ce faire, sélectionnez l’option **[!UICONTROL Planification de plusieurs vagues de même taille]**. Saisissez **[!UICONTROL 20]** comme taille de vague et **[!UICONTROL 1 j]** dans le champ **[!UICONTROL Période]**.

  ![Boîte de dialogue de définition des vagues avec des vagues de taille égale de 20 messages et une période 1j](assets/delivery-waves-ex-call-center.png)

## Confirmer la diffusion {#confirm-delivery}

Une fois la diffusion configurée et prête à être envoyée, vérifiez que vous avez exécuté l’analyse de la diffusion avant de confirmer l’envoi.

Pour ce faire, suivez les étapes ci-après.

1. Cliquez sur **[!UICONTROL Envoyer]**, puis sélectionnez l’action souhaitée.

   * Pour envoyer immédiatement la diffusion, sélectionnez **[!UICONTROL Diffuser dès que possible]**.
   * Pour planifier l’envoi à une date ultérieure, sélectionnez **[!UICONTROL Différer la diffusion]**. [En savoir plus](#schedule-delivery-sending)

1. Cliquez sur **[!UICONTROL Analyser]**. Pour plus d&#39;informations, consultez la section [Analyse de la diffusion](delivery-analysis.md).

   ![Envoyer à la boîte de dialogue principale de la cible de la diffusion avec l&#39;option Diffuser dès que possible sélectionnée et le bouton Analyser mis en surbrillance](assets/delivery-send-analyze.png)

1. Une fois que vous avez terminé, cliquez sur **[!UICONTROL Confirmer l’envoi]** pour lancer la diffusion des messages.

   ![Envoyer à la boîte de dialogue cible de diffusion principale après analyse, avec le bouton Confirmer la diffusion en surbrillance](assets/delivery-send-confirm.png)

1. Vous pouvez ensuite fermer l’assistant de diffusion et suivre l’exécution de la diffusion depuis l’onglet **[!UICONTROL Diffusion]** accessible à partir du détail de cette diffusion ou depuis la liste des diffusions.

   Pour plus de détails, reportez-vous à la section ci-dessous :

   * [Surveiller une diffusion](send.md)
   * [Comprendre les échecs de diffusion](delivery-failures.md)

<!--About message tracking-->

## Planification de lʼenvoi de la diffusion {#schedule-delivery-sending}

Vous pouvez différer la diffusion des messages pour planifier l&#39;envoi ou pour gérer la pression commerciale afin de ne pas sur-solliciter une population.

1. Cliquez sur le bouton **[!UICONTROL Envoyer]** et sélectionnez l’option **[!UICONTROL Différer la diffusion]**.

1. Indiquez une date de début dans le champ **[!UICONTROL Date de contact]**.

   ![Envoyez à la boîte de dialogue cible de la diffusion principale avec Différer la diffusion sélectionnée et une date de contact saisie](assets/delivery-send-postpone.png)

1. Lancez l’analyse de la diffusion et confirmez l&#39;envoi de celle-ci. Toutefois, cet envoi ne démarrera pas avant la date indiquée dans le champ **[!UICONTROL Date de contact]**.

   >[!IMPORTANT]
   >
   >Une fois l’analyse lancée, la date de contact que vous avez définie est fixe. Si vous modifiez cette date, vous devrez relancer l’analyse afin que vos modifications soient prises en compte.

   ![Message indiquant la date de fin de la préparation de la diffusion et le bouton Confirmer la diffusion](assets/delivery-send-scheduled.png)

Dans la liste des diffusions, la diffusion apparaît avec le statut **[!UICONTROL En attente]**.

La planification peut aussi être paramétrée en amont via le bouton **[!UICONTROL Planification]** de la diffusion.

![Boîte de dialogue de planification ouverte à partir du bouton Planification avec Planification de la diffusion (pas d&#39;exécution automatique) sélectionnée](assets/delivery-scheduling-button.png)

Elle vous permet de différer la diffusion à une date ultérieure ou enregistrer la diffusion dans le calendrier prévisionnel.

* L&#39;option **[!UICONTROL Planifier la diffusion (pas d&#39;exécution automatique)]** permet de planifier une analyse prévisionnelle de la diffusion.

  Lorsque cette configuration est enregistrée, la diffusion passe au statut **[!UICONTROL Ciblage en attente]**. L’analyse sera lancée à la date indiquée.

* L&#39;option **[!UICONTROL Planifier la diffusion (exécution automatique à la date prévue)]** permet d&#39;indiquer la date de contact.

  Cliquez sur **[!UICONTROL Envoyer]** et sélectionnez **[!UICONTROL Différer la diffusion]**, puis lancez l’analyse et confirmez la diffusion. Une fois l’analyse terminée, la cible de la diffusion est prête et les messages seront automatiquement envoyés à la date indiquée.

Les dates et heures sont entendues dans le fuseau horaire de l&#39;opérateur courant. La liste déroulante **[!UICONTROL Fuseau horaire]** située sous la zone de saisie de la date de contact permet d&#39;adapter automatiquement la date et l&#39;heure saisie dans le fuseau horaire sélectionné.

Ainsi, si vous planifiez une diffusion pour qu&#39;elle s&#39;exécute automatiquement à 8h heure de Londres, l&#39;heure est automatiquement convertie dans le fuseau sélectionné :

![Boîte de dialogue Planification avec la liste déroulante Fuseau horaire ouverte pour convertir la date de contact en un autre fuseau horaire](assets/delivery-schedule-time-zone.png)

<!--
## Adjust delivery failure management {#delivery-failure-management}

### Configure retries {#configure-retries}

Temporarily undelivered messages due to a **Soft** or **Ignored** error are subject to an automatic retry. The delivery failure types and reasons are presented in this [section](../../delivery/using/understanding-delivery-failures.md#delivery-failure-types-and-reasons).

>[!IMPORTANT]
>
>For hosted or hybrid installations, if you have upgraded to the [Enhanced MTA](../../delivery/using/sending-with-enhanced-mta.md), the retry settings in the delivery are no longer used by Campaign. Soft bounce retries and the length of time between them are determined by the Enhanced MTA based on the type and severity of the bounce responses coming back from the message's email domain.

For on-premise installations and hosted/hybrid installations using the legacy Campaign MTA, the central section of the **[!UICONTROL Delivery]** tab for delivery parameters indicates how many retries should be performed the day after the delivery and the minimum delay between retries.

![](assets/s_ncs_user_wizard_retry_param.png)

By default, five retries are scheduled for the first day of the delivery with a minimum interval of one hour spread out over the 24 hours of the day. One retry per day is programmed after that and until the delivery deadline, which is defined in the **[!UICONTROL Validity]** tab (see [Defining validity period](#defining-validity-period)).

### Define the validity period {#define-validity-period}

When the delivery has been launched, the messages (and any retries) can be sent until the delivery deadline. This is indicated in the delivery properties, via the **[!UICONTROL Validity]** tab.

![](assets/s_ncs_user_email_del_valid_period.png)

* The **[!UICONTROL Delivery duration]** field lets you enter the limit for global delivery retries. This means that Adobe Campaign sends the messages beginning on the start date, and then, for messages returning an error only, regular, configurable retries are performed until the validity limit is reached.

  You can also choose to specify dates. To do this, select **[!UICONTROL Explicitly set validity dates]**. In this case, the delivery and validity limit dates also let you specify the time. The current time is used by default, but you can modify this directly in the input field.

  >[!IMPORTANT]
  >
  >For hosted or hybrid installations, if you have upgraded to the [Enhanced MTA](../../delivery/using/sending-with-enhanced-mta.md), the **[!UICONTROL Delivery duration]** setting in your Campaign email deliveries will be used only if set to **3.5 days or less**. If you define a value higher than 3.5 days, it will not be taken into account.

* **Validity limit of resources**: The **[!UICONTROL Validity limit]** field is used for uploaded resources, mainly for the mirror page and images. The resources on this page are valid for a limited time (to save disk space).

  The values in this field can be expressed in the units listed in [this section](../../platform/using/adobe-campaign-workspace.md#default-units).
-->
