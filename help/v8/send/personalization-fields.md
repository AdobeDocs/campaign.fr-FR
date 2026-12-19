---
title: ajouter des champs de personnalisation,
description: Découvrez comment insérer des données de personnalisation dans le contenu de votre message.
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 14a741dd-794e-4760-bfa3-bafbe993a3f7
TQID: 'https://experienceleague.adobe.com/9TZEv5GZwgyl5SJkod5GRaWGgMJMls3iNSVqE09BT7M'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '373'
ht-degree: 90%
---
# ajouter des champs de personnalisation,{#personalization-fields}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment écrire la syntaxe de la balise de personnalisation, insérer un champ de personnalisation et personnaliser l’objet et le corps d’un e-mail afin de pouvoir diffuser du contenu personnalisé individuellement.

>[!ENDSHADEBOX]

Utilisez des champs de personnalisation pour diffuser du contenu personnalisé adapté à chaque destinataire, selon les règles que vous avez définies pour cette personne.

Un champ de personnalisation est une référence de champ de données unique utilisée lors de la personnalisation d’une diffusion pour un destinataire spécifique. La valeur réelle des données est insérée lors de la phase d’analyse de la diffusion.

![exemple de personnalisation des messages](assets/perso-name-sample.png)

## Syntaxe

Une balise de personnalisation utilise toujours la syntaxe suivante : `<%=table.field%>`.

Par exemple, pour insérer le nom du ou de la destinataire, stocké dans le tableau des destinataires, le champ de personnalisation utilise la syntaxe `<%= recipient.lastName %>`.

>[!CAUTION]
>
>Le contenu des champs de personnalisation ne peut pas dépasser 1 024 caractères.

## Insérer un champ de personnalisation {#insert-a-personalization-field}

Pour insérer des champs de personnalisation, cliquez sur l’icône déroulante accessible à partir d’un champ d’en-tête, d’objet ou de corps principal du message.

![insérer un champ de personnalisation](assets/perso-field-insert.png)

Les champs de personnalisation sont insérés et peuvent être interprétés par Adobe Campaign : lors de la préparation du message, les champs sont remplacés par la valeur associée à un ou une destinataire donné(e).

![champs de personnalisation d’un e-mail](assets/perso-fields-in-msg.png)

Vous pouvez ensuite tester le remplacement des champs dans l’onglet **[!UICONTROL Prévisualisation]**.

<!--Learn more about message preview in [this page]().-->

## Cas d’utilisation : personnaliser l’objet d’un e-mail {#personalization-fields-uc}

Dans le cas d’utilisation ci-dessous, apprenez à personnaliser l’objet et le corps d’un e-mail avec les données du destinataire :

1. Créez une nouvelle diffusion ou ouvrez une diffusion existante d’e-mail.
1. Accédez au lien **[!UICONTROL Objet]** pour modifier l’objet du message.
1. Saisissez le texte « **Offre spéciale pour** » et utilisez le dernier bouton de la barre d’outils pour insérer un champ de personnalisation. Choisissez **[!UICONTROL Destinataire>Prénom]**.
1. Répétez l’opération pour insérer le nom de la personne destinataire. Insérez des espaces entre chacun des champs de personnalisation.
1. Cliquez sur **[!UICONTROL OK]** pour valider.
1. Insérez la personnalisation dans le corps du message. Pour cela, cliquez dans le contenu du message et cliquez sur le bouton d’insertion de champ.
1. Choisissez **[!UICONTROL Destinataire > Autre...]**.
1. Sélectionnez le champ contenant l&#39;information à afficher et cliquez sur **[!UICONTROL Ok]**.
1. Cliquez sur l’onglet **[!UICONTROL Prévisualisation]** pour visualiser le résultat de la personnalisation. Vous devez sélectionner une personne destinataire pour afficher son message.



## Tutoriel vidéo {#personalization-field-video}

Dans la vidéo suivante, découvrez comment ajouter un champ de personnalisation à la ligne d’objet et au contenu d’une diffusion e-mail.

>[!VIDEO](https://video.tv.adobe.com/v/30950?captions=fre_fr&quality=12)
