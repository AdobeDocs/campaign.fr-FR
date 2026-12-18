---
title: Analyse des diffusions
description: Découvrez comment préparer et vérifier la diffusion.
feature: Personalization
role: User
level: Beginner
exl-id: 1526048d-9f02-4853-948f-8fb618670dbd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/A1EyDmVc2Y7okJFeFT7lsckZm8-IFDD-XFIqpb-Q7v8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '840'
ht-degree: 83%
---
# Analyse des diffusions {#analyze-delivery}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment démarrer l’analyse de la diffusion, lire ses résultats et configurer les paramètres d’analyse et les modes de validation afin de démarrer ou d’annuler l’analyse sans risque.

>[!ENDSHADEBOX]

L’analyse est l’étape de préparation de la diffusion. Lancez l’analyse une fois que l’audience cible est définie et que le contenu du message est rédigé et testé. L’analyse effectue le calcul de la population cible et prépare le contenu de la diffusion. Une fois la diffusion terminée, elle est prête à être envoyée.

## Lancer l’analyse {#start-the-analysis}

Pour préparer la diffusion, vérifiez que le contenu et la cible de la diffusion ont été définis, puis procédez comme suit :

1. Dans la fenêtre de la diffusion, cliquez sur le bouton **[!UICONTROL Envoyer]**.
1. Sélectionnez **[!UICONTROL Diffuser dès que possible]** pour effectuer le calcul de l’audience et la préparation du contenu en vue d’un envoi immédiat. Vous pouvez également reporter la diffusion à une date ultérieure ou obtenir une estimation de la population sans préparer le contenu.

   ![Envoyer à la boîte de dialogue principale de la cible de la diffusion avec l&#39;option Diffuser dès que possible sélectionnée, plus le bouton Analyser](assets/delivery-analysis-start.png)

1. Cliquez sur **[!UICONTROL Analyser]** pour lancer l’analyse manuellement. La barre de progression indique la progression de l’analyse.

   Un ensemble de règles de vérification est appliqué lors de l’analyse de la diffusion. Ces règles sont définies dans une **typologie**, accessible sous l’onglet **[!UICONTROL Typologie]** des propriétés de la diffusion. En savoir plus sur les typologies dans [Prise en main des typologies de campagne](../../automation/campaign-opt/campaign-typologies.md).

   Par défaut pour les e-mails, l’analyse exécute les tâches suivantes :

   * validation de l&#39;objet,
   * validation des URL et des images,
   * validation des libellés des URL,
   * validation du lien de désinscription,
   * vérification de la taille des BAT,
   * vérification de la durée de validité,
   * vérification de la planification des vagues.


1. Vous pouvez arrêter à tout moment l’analyse par le biais du bouton **[!UICONTROL Arrêter]**.

   Aucun message n’est envoyé pendant la phase de préparation. Vous pouvez donc démarrer ou annuler l’analyse sans risque.

   >[!IMPORTANT]
   >
   >Lors de l’exécution, l’analyse gèle la diffusion (ou le BAT). Toute modification apportée à la diffusion (ou au BAT) doit être suivie d’une autre analyse pour devenir applicable.

   Une fois l’analyse terminée, la section supérieure de la fenêtre indique si la préparation de la diffusion est terminée ou si des erreurs se sont produites. Toutes les étapes de validation, les avertissements et les erreurs sont répertoriés. Les icônes colorées indiquent le type de message :

   * L’icône bleue indique un message informatif.
   * L’icône jaune indique une erreur de traitement non critique.
   * L’icône rouge indique une erreur critique qui empêche l’envoi de la diffusion.

   ![Résultats de l&#39;analyse : préparation terminée, 22 messages à envoyer, consigner avec un avertissement et le bouton Confirmer la diffusion](assets/delivery-analysis-results.png){width="800"}

1. Cliquez sur **[!UICONTROL Fermer]** pour corriger les erreurs, le cas échéant. Après avoir effectué les modifications, redémarrez l’analyse en cliquant sur **[!UICONTROL Analyser]**.

   >[!NOTE]
   >
   >Cliquez sur le lien **[!UICONTROL Modifier la cible principale de la diffusion]** si le nombre de messages à envoyer ne correspond pas à vos attentes. Cette option permet de modifier la définition de la population cible et de relancer l’analyse.
   >

1. Vérifiez le résultat de l’analyse, puis cliquez sur **[!UICONTROL Confirmer la diffusion]** pour envoyer le message à la cible principale.


## Paramètres d’analyse {#analysis-settings}

Accédez à l’onglet **[!UICONTROL Analyse]** des propriétés de la diffusion pour définir les paramètres de préparation du message lors de la phase d’analyse.

![Onglet Analyse des propriétés de la diffusion avec les options de libellé et de code, le mode de validation défini sur Manuel et les paramètres FFDA](assets/delivery-properties-analysis-tab.png){width="800"}

Cet onglet permet d&#39;accéder aux options suivantes :

* **[!UICONTROL Libellé et code de diffusion]** : les options de cette section sont utilisées pour calculer les valeurs de ces champs pendant la phase d’analyse de diffusion. Le champ **[!UICONTROL Calculer le dossier d’exécution lors de l’analyse de la diffusion]** calcule le nom du dossier qui contiendra cette action de diffusion pendant la phase d’analyse.

* **[!UICONTROL Mode d’approbation]** : ce champ permet de définir une diffusion manuelle ou automatique, une fois l’analyse terminée.

  Si l’analyse génère des avertissements, (par exemple, si certains caractères sont accentués dans l’objet de la diffusion, etc.), vous pouvez choisir de continuer son exécution ou non dans les paramètres de la diffusion. Par défaut, l’utilisateur ou l’utilisatrice doit confirmer l’envoi des messages à la fin de la phase d’analyse : il s’agit d’une validation **manuelle**.

  Vous pouvez choisir un autre mode de validation dans la liste déroulante du champ correspondant.

  Les modes de validation possibles sont les suivants :

  * **[!UICONTROL Manuel]** : à la fin de la phase d’analyse, l’utilisateur doit confirmer la diffusion pour commencer l’envoi. Pour cela, cliquez sur le bouton **[!UICONTROL Démarrer]** afin de lancer la diffusion.
  * **[!UICONTROL Semi-automatique]** : les envois démarrent automatiquement si la phase d’analyse ne génère aucun message d’avertissement.
  * **[!UICONTROL Automatique]** : les envois démarrent automatiquement à la fin de la phase d’analyse, quel qu’en soit le résultat.

* **[!UICONTROL Lancer le traitement dans un processus détaché]** : cette option permet de lancer l’analyse de la diffusion dans un processus à part. Par défaut, la fonction d’analyse utilise le processus du serveur applicatif d&#39;Adobe Campaign (nlserver web). En cochant cette option, vous garantissez que l’analyse sera menée à son terme même en cas de défaillance du serveur applicatif.
* **[!UICONTROL Enregistrer les requêtes SQL pendant l’analyse dans le journal]** : cette option permet d’ajouter les logs des requêtes SQL dans le log de la diffusion lors de la phase d&#39;analyse.
* **[!UICONTROL Ignorer les scripts de personnalisation lors de l&#39;envoi]** : cette option permet de contourner l&#39;interprétation des directives JavaScript présentes dans le contenu HTML. Elles seront affichées telles quelles dans le contenu diffusé. Ces directives sont introduites par la balise `<%=`.
