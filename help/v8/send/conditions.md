---
title: Contenu conditionnel
description: Découvrez comment créer du contenu conditionnel.
feature: Personalization
version: Campaign v8, Campaign Classic v7
role: User
level: Beginner
exl-id: bcbf3101-d43c-4ed3-ab02-a9936ec55b71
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '470'
ht-degree: 89%
---
# Créer du contenu conditionnel{#conditional-content}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer du contenu conditionnel avec des expressions if, else et else if et comment créer un e-mail multilingue afin de pouvoir créer une personnalisation avancée.

>[!ENDSHADEBOX]

En configurant des champs de contenu conditionnel, vous pouvez créer une personnalisation avancée. Des blocs de texte complets et/ou des images sont remplacés lorsqu’une condition particulière est remplie.


## Utilisation de conditions dans un e-mail {#conditions-in-an-email}

Dans l’exemple ci-dessous, découvrez comment créer de manière dynamique un message personnalisé selon la ville et les centres d’intérêt du ou de la destinataire.

* Modifiez le message en fonction de la ville du ou de la destinataire,
* Personnalisez le contenu de l’offre selon les centres d’intérêt du ou de la destinataire.

Pour créer un contenu conditionnel en fonction de la valeur d&#39;un champ, respectez les étapes suivantes :

1. Ouvrez une diffusion existante ou créez une diffusion par e-mail.
1. Dans l’éditeur de contenu d’e-mail, cliquez sur l’icône de personnalisation et sélectionnez **[!UICONTROL Contenu conditionnel > Si]**.

   ![Insérer une condition](assets/condition-insert.png)

   Les éléments de personnalisation sont insérés dans le corps du message. Vous devez maintenant les configurer.

1. Renseignez les paramètres de l’expression **Si**.

   * Sélectionnez le premier élément de l’expression, **`<FIELD>`**, puis cliquez sur l’icône de personnalisation pour la remplacer par le champ de test.
   * Remplacez **`<VALUE>`** par la valeur du champ pour lequel la condition sera remplie. Cette valeur doit être entre guillemets.
   * Indiquez le contenu à insérer lorsque la condition est remplie. Il peut s’agir d’un texte, d’une image, d’un formulaire, d’un lien hypertexte, etc.

   ![Condition dans un e-mail](assets/condition-in-email.png)

1. Cliquez sur l’onglet **[!UICONTROL Prévisualisation]** pour visualiser le contenu du message en fonction du ou de la destinataire de la diffusion. Sélectionnez un ou une destinataire pour lequel/laquelle la condition est remplie et vérifiez le contenu. Sélectionnez ensuite un ou une autre destinataire pour lequel/laquelle la condition n’est pas remplie et vérifiez à nouveau.

Vous pouvez ajouter d’autres cas et définir un contenu différent en fonction des valeurs d’un ou plusieurs champs. Utilisez pour cela les options **[!UICONTROL Contenu conditionnel > Sinon]** et **[!UICONTROL Contenu conditionnel > Sinon si]**. La configuration de ces expressions est la même que pour l’expression **if**.

>[!CAUTION]
>
>Les caractères **%> &lt;%** doivent être supprimés après l’ajout des conditions **Sinon** et **Autrement si**.


## Cas d’utilisation : créer un e-mail multilingue {#creating-multilingual-email}

Découvrez dans l’exemple ci-dessous comment créer un e-mail multilingue. Le contenu s’affiche dans une langue ou une autre, selon la préférence linguistique du ou de la destinataire.

1. Créez un email et sélectionnez la population cible. Dans cet exemple, la condition d&#39;affichage d&#39;une version ou d&#39;une autre sera basée sur la valeur **Langue** du profil du destinataire. Ces valeurs sont définies sur **EN**, **FR**, **ES**.
1. Dans le contenu HTML de l&#39;email, cliquez sur l&#39;onglet **[!UICONTROL Source]** et collez le code suivant :

   ```html
   <% if (language == "EN" ) { %>
   <DIV id=en-version>Hello <%= recipient.firstName %>,</DIV>
   <DIV>Discover your new offers!</DIV>
   <DIV><a href="https://www.adobe.com/products/en">www.adobe.com/products/en</A></FONT></DIV><%
    } %>
   <% if (language == "FR" ) { %>
   <DIV id=fr-version>Bonjour <%= recipient.firstName %>,</DIV>
   <DIV>Découvrez nos nouvelles offres !</DIV>
   <DIV><a href="https://www.adobe.com/products/fr">www.adobe.com/products/fr</A></DIV><%
    } %>
    <% if (language == "ES" ) { %>
   <DIV id=es-version><FONT face=Arial>
   <DIV>Olà <%= recipient.firstName %>,</DIV>
   <DIV>Descubra nuestros nuevas ofertas !</DIV>
   <DIV><a href="https://www.adobe.com/products/es">www.adobe.com/products/es</A></DIV>
   <% } %>
   ```

1. Testez le contenu de l&#39;email dans l&#39;onglet **[!UICONTROL Aperçu]** en sélectionnant des destinataires avec des préférences linguistiques différentes.

   >[!NOTE]
   >
   >Comme aucune version alternative n’a été définie dans le contenu de l’e-mail, veillez à filtrer la population cible avant d’envoyer l’e-mail.

## Tutoriel vidéo {#conditionnal-content-video}

Découvrez comment ajouter du contenu conditionnel à une diffusion en prenant pour exemple une newsletter multilingue.

>[!VIDEO](https://video.tv.adobe.com/v/3446713?captions=fre_fr&quality=12)
