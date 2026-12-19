---
product: campaign
title: Configurer les règles de contrôle
description: Découvrez comment configurer des règles de contrôle.
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 79e442ea-f856-41bf-b065-25cb2ad2c65b
TQID: 'https://experienceleague.adobe.com/xluD-4nygREOMWZyFT6OrenJvfvFVWTVf7i6-ZoYfTI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 73%
---
# Règles de contrôle{#control-rules}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment effectuer les vérifications habituelles avec les règles d&#39;usine, créer une règle de contrôle et saisir la formule de contrôle dans SQL afin de garantir la validité et la qualité des messages avant leur diffusion.

>[!ENDSHADEBOX]

Les règles de contrôle permettent de s&#39;assurer de la validité et la qualité des messages avant leur diffusion : bon affichage des caractères, taille des SMS, format des adresses, etc.

Un ensemble de règles d’usine vous permet d’effectuer les vérifications habituelles. Ces vérifications (affichées en gras dans l’interface) sont les suivantes :

* **[!UICONTROL Validation du sujet]** (email) : vérifie que le sujet et l&#39;adresse de l&#39;expéditeur du message ne contiennent pas de caractères spéciaux, susceptibles de poser des problèmes sur certains agents mail.
* **[!UICONTROL Validation des libellés d&#39;URL]** (email) : vérifie la présence d&#39;un libellé pour chaque URL de tracking.
* **[!UICONTROL Validation des URL]** (email) : vérifie les URL de tracking (présence du caractère &quot;&amp;&quot;).
* **[!UICONTROL Validation de la taille du message]** (mobile) : vérifie la taille des messages SMS.
* **[!UICONTROL Vérification de la durée de validité]** (email) : vérifie que la durée de validité de la diffusion est suffisante pour l&#39;envoi de tous les messages.
* **[!UICONTROL Vérification de la taille des BAT]** (tous les canaux) : génère un message d&#39;erreur si la population cible d&#39;un BAT dépasse 100 destinataires.
* **[!UICONTROL Vérification de la planification des vagues]** (email) : vérifie que la dernière vague d&#39;envoi est planifiée avant la fin de validité de la diffusion, lorsque la diffusion est envoyée en plusieurs vagues.
* **[!UICONTROL Validation du lien de désinscription]** (email) : vérifie la présence d&#39;au moins une URL de désinscription (URL de type opt-out) dans chacun des contenus (HTML et Texte).

## Créer une règle de contrôle {#create-a-control-rule}

Afin de répondre à vos besoins, vous pouvez définir de nouvelles règles de contrôle. Pour cela, créez une règle de typologie de type **[!UICONTROL Contrôle]** et saisissez la formule de contrôle en SQL dans l&#39;onglet **[!UICONTROL Code]**.

**Exemple:**

Dans l’exemple suivant, nous allons créer une règle afin de ne pas diffuser une offre par SMS à plus de 100 personnes destinataires. Cette règle sera liée à une typologie de campagne qui sera associée aux diffusions par SMS proposant l’offre concernée.

Les étapes sont les suivantes :

1. Créez une règle de typologie de type **[!UICONTROL Contrôle]**. Sélectionnez un niveau d&#39;alerte de type Avertissement (**[!UICONTROL Warning]**).

   ![Boîte de dialogue de création de règle de typologie, onglet Général : type de règle de contrôle, canal SMS, liste déroulante Niveau avec Avertissement en surbrillance.](assets/campaign_opt_create_control_01.png)

1. Dans l&#39;onglet **[!UICONTROL Code]**, saisissez le script permettant d&#39;appliquer la limite souhaitée, comme dans l&#39;exemple suivant :

   ![Onglet Code de règle de typologie avec le script qui consigne un avertissement lorsque la cible de diffusion dépasse 100 contacts.](assets/campaign_opt_create_control_02.png)

   Ce script permet de générer un avertissement lorsque la cible de la diffusion excède 100 contacts :

   ```
   if( delivery.FCP == false && delivery.properties.toDeliver > 100 ) { logWarning("Significant number of SMS to deliver (" + delivery.properties.toDeliver + "). Please make sure the target is correct.") return false; } return true
   ```

1. Associez cette règle à une typologie de campagne et référencez cette typologie dans la diffusion SMS concernée.

   ![Propriétés de la diffusion, onglet Typologie : liste déroulante Typologie répertoriant Mobile (max. 100) parmi les typologies disponibles.](assets/campaign_opt_create_control_03.png)

1. Lors de la phase d&#39;analyse de la diffusion, la règle est appliquée et un avertissement est généré, s&#39;il y a lieu.

   ![Le journal d&#39;analyse de la diffusion affiche un avertissement indiquant que la règle +100 messages a détecté un problème. Confirmer la diffusion est disponible.](assets/campaign_opt_create_control_04.png)

   La diffusion est toutefois prête à être envoyée.

   Si vous augmentez le niveau d&#39;alerte, la diffusion ne pourra pas être démarrée.

   ![Onglet Général de la règle de typologie avec le menu déroulant Niveau ouvert et Erreur sélectionnée au lieu d&#39;Avertissement.](assets/campaign_opt_create_control_05.png)

   A la fin de l&#39;analyse, le bouton **[!UICONTROL Confirmer l&#39;envoi]** ne sera pas disponible.

   ![Le log d&#39;analyse de la diffusion se termine par une erreur, avec le bouton Confirmer la diffusion désactivé.](assets/campaign_opt_create_control_06.png)
