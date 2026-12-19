---
title: Statuts de diffusion
description: En savoir plus sur les statuts disponibles sur votre tableau de bord de diffusion
feature: Monitoring, Deliverability
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 90f2b7b2-db9e-42aa-aef2-e90aee5d208e
TQID: 'https://experienceleague.adobe.com/raVVeGP6V9mukXOtwg84UsZWpPpQsP3v9jpluSpQ6ZY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '610'
ht-degree: 46%
---
# Statuts de diffusion {#delivery-statuses}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire les statuts de diffusion et pourquoi une diffusion reste dans le statut En attente afin de pouvoir vérifier si l&#39;envoi a réussi.

>[!ENDSHADEBOX]

Une fois qu’une diffusion a été envoyée, le tableau de bord de diffusion affiche un statut qui vous permet de surveiller si l’envoi a réussi. Les statuts possibles sont détaillés dans la section ci-dessous.

![Résumé du tableau de bord de la diffusion avec le champ Statut en surbrillance, affichant Terminé et la date de fin](assets/delivery-status.png)

Pour plus d&#39;informations sur les différents échecs de diffusion que vous pouvez rencontrer et sur la manière de les résoudre, consultez [Comprendre les échecs de diffusion](delivery-failures.md).

**Rubriques connexes :**

* [Envoyer et surveiller vos e-mails](send.md)
* [Présentation des diffusions en échec](delivery-failures.md)
* [Prise en main de la délivrabilité](about-deliverability.md)

## Liste des statuts de diffusion {#list-delivery-statuses}

<table> 
 <thead> 
  <tr> 
   <th> Status<br /> </th> 
   <th> Définition et solution<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Envoyés<br /> </td> 
   <td> La diffusion a été correctement transmise au fournisseur de messagerie (mais le destinataire ne l'a pas nécessairement reçu).<br /> </td> 
  </tr> 
  <tr> 
   <td> Ignoré<br /> </td> 
   <td> La diffusion n’a pas été envoyée au destinataire en raison d’une erreur liée à son adresse. Il était sur la liste bloquée, en quarantaine, non fourni ou en double. <br /> </td> 
  </tr> 
  <tr> 
   <td> En échec<br /> </td> 
   <td> La diffusion n’a pas pu atteindre le destinataire en raison d’une adresse non valide ou d’une boîte de réception pleine, par exemple. Elle peut également être liée à un problème lié aux blocs de personnalisation, car ils peuvent générer des erreurs lorsque les schémas ne correspondent pas au mapping de diffusion. Voir <a href="delivery-failures.md" target="_blank">Comprendre les diffusions en échec</a><br /> </td> 
  </tr>
  <tr> 
   <td> En attente<br /> </td> 
   <td> La diffusion est prête à être envoyée.Elle sera traitée par le serveur de diffusion (MTA). Pour plus d'informations, consultez la section <a href="#pending-status" target="_blank">Statut En attente</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> Non applicable<br /> </td> 
   <td> La diffusion a été prise en compte par le serveur (MTA), mais ce dernier ne l'a pas traitée.<br /> </td> 
  </tr>  
  <tr> 
   <td> Diffusion annulée<br /> </td> 
   <td> La diffusion a été annulée par un opérateur.<br /> </td> 
  </tr> 
  <tr> 
   <td> Pris en compte par le fournisseur de services<br /> </td> 
   <td> Pour les diffusions SMS, le fournisseur de services SMS a reçu la diffusion.<br /> Pour les diffusions e-mail, le message a été relayé avec succès de Campaign au MTA (Mail Transfer Agent).</td> 
  </tr> 
  <tr> 
   <td> Reçu sur le mobile<br /> </td> 
   <td> Le destinataire a reçu le SMS sur son appareil mobile.<br /> </td> 
  </tr>
  <tr> 
   <td> Transmis au prestataire<br /> </td> 
   <td> La diffusion a été envoyée au fournisseur de services SMS, mais n’a pas encore été reçue.<br />
   </td> 
  </tr> 
  <tr> 
   <td> Préparé<br /> </td> 
   <td> Statut intermédiaire utilisé uniquement pour les connecteurs externes tels que le canal mobile. Il succède à l'état 'En attente' et c'est le connecteur externe qui déterminera le statut suivant.<br /> </td> 
  </tr> 
 </tbody> 
</table>

Pour savoir comment optimiser la délivrabilité de vos emails Adobe Campaign, consultez la section [Prise en main de la délivrabilité dans Campaign](about-deliverability.md). Pour un examen plus approfondi de la délivrabilité, consultez le [Guide des bonnes pratiques relatives à la délivrabilité d’Adobe](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/introduction.html?lang=fr).

## Statut En attente {#pending-status}

Après avoir confirmé votre diffusion, vous pouvez constater que le statut de votre diffusion est **[!UICONTROL En attente]**. Ce statut signifie que le processus d&#39;exécution attend la disponibilité de certaines ressources.

Le statut **[!UICONTROL En attente]** peut d&#39;abord signifier que votre diffusion a été planifiée et qu&#39;elle est en attente jusqu&#39;à la date spécifiée. Pour plus d&#39;informations, consultez la section [Planifier l&#39;envoi de diffusions](configure-and-send.md#schedule-delivery-sending).

Si votre diffusion n&#39;est pas envoyée et reste dans un état **[!UICONTROL En attente]**, la raison peut en être la suivante :

* **Trop de campagnes s’exécutant simultanément**

  La limite des campagnes simultanées est définie dans l’option **[!UICONTROL NmsOperation_LimitConcurrency]**. La valeur par défaut est 10.

  En tant qu’utilisateur ou utilisatrice de Managed Cloud Services, vous pouvez collaborer avec Adobe pour ajuster cette limite si nécessaire. En savoir plus sur les options dans la [documentation de Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=fr){target="_blank"}.

* **Problèmes de disponibilité des ressources**

  Le MTA (Message Transfer Agent) peut attendre que les ressources soient disponibles avant de traiter votre diffusion.

>[!NOTE]
>
>En tant qu’utilisateur ou utilisatrice de Campaign v8 Managed Cloud Services, l’infrastructure MTA est surveillée et gérée par Adobe. Si vous rencontrez des problèmes persistants avec des diffusions en attente, contactez l’Assistance clientèle d’Adobe.

**Rubriques connexes :**

* [Envoyer et surveiller vos e-mails](send.md#email-monitoring)
* [Présentation des diffusions en échec](delivery-failures.md)
* [Surveillance de votre environnement Campaign](../start/monitor.md#monitor-deliveries)
