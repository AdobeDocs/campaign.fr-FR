---
title: Sélectionner l’audience SMS
description: Découvrir comment configurer l’audience d’une diffusion SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: e0603a4d-cde1-4199-a164-bf0c992ba937
TQID: 'https://experienceleague.adobe.com/4cHoMu9X1jYoyfbhCdwp5ecssubi-WDpzjXUzfyIq3I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '637'
ht-degree: 65%
---
# Sélectionner l’audience de votre diffusion SMS {#sms-audience}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment sélectionner une cible dans la base de données Adobe Campaign et ajouter des filtres de restriction, ou utilisez un fichier externe afin de pouvoir envoyer une diffusion sur une audience qui ne se trouve pas dans sa base de données.

>[!ENDSHADEBOX]

Avant de sélectionner votre audience, [apprenez-en plus sur l’audience ici](../../audiences/gs-audiences.md).

Dans la plupart des cas, la cible principale d&#39;une diffusion est extraite de la base de données Adobe Campaign (mode par défaut). Cependant, il est également possible de stocker l’audience dans un fichier externe. [En savoir plus dans cette section](#external-audience).

## Audience dans Adobe Campaign

Pour sélectionner l’audience d’une diffusion, procédez comme suit :

1. Dans l&#39;éditeur de diffusion, cliquez sur le lien **[!UICONTROL Vers]**. Une fenêtre **[!UICONTROL Sélectionner la cible]** s’ouvre.

1. L&#39;audience étant stockée dans la base de données Adobe Campaign, dans l&#39;onglet **[!UICONTROL Cible principale]**, choisissez l&#39;option **[!UICONTROL Définie dans la base de données]**.

   Boîte de dialogue de la cible ![Select avec l&#39;option Défini dans la base de données sélectionnée, ouverte à partir du lien À](assets/audience_to.png){zoomable="yes"}

1. Sélectionnez le **[!UICONTROL Mapping de ciblage]** dans la liste déroulante. Le mapping de ciblage par défaut d&#39;Adobe Campaign est Destinataire , selon le schéma **[!UICONTROL nms:recipient]**.

   D’autres mappings de ciblage sont disponibles et certains d’entre eux peuvent être liés à votre configuration spécifique. Pour plus d’informations sur les mappings de ciblage, voir la section [Utiliser des mappings de ciblage](../../audiences/target-mappings.md).

1. Cliquez sur le bouton **[!UICONTROL Ajouter]** pour définir les filtres de restriction.

   Vous pouvez alors sélectionner le type de filtrage à appliquer :

   Boîte de dialogue de l’élément cible ![Select répertoriant les types de cible et les filtres utilisateur parmi lesquels choisir](assets/audience_filters.png){zoomable="yes"}

   Pour utiliser un type de cible, sélectionnez-le et cliquez sur **[!UICONTROL Suivant]**.

   Voici les types de cibles proposés par défaut :

   * **[!UICONTROL Conditions de filtrage]** : cette option permet de définir une requête et d’en afficher le résultat.
   * **[!UICONTROL Liste de destinataires]** : vous permet de sélectionner une liste que vous avez préparée contenant votre audience.
   * **[!UICONTROL Destinataire]** : permet de sélectionner directement une personne destinataire dans le tableau.
   * **[!UICONTROL Personnes destinataires inclues dans un dossier]** : permet de sélectionner un dossier dans l’arborescence de navigation de l’explorateur.
   * **[!UICONTROL Destinataires d’une diffusion]** : permet de sélectionner l’audience d’une diffusion précédente.
   * **[!UICONTROL Destinataires des diffusions appartenant à un dossier]** : permet de sélectionner l’audience de toutes les diffusions d’un dossier donné.
   * **[!UICONTROL Personnes abonnées à un service d’information]** : cette option vous permet de sélectionner une newsletter à laquelle les personnes destinataires doivent être abonnées pour être ciblées par la diffusion en cours de création.
   * **[!UICONTROL Filtres utilisateurs et utilisatrices]** : permet d’utiliser les filtres prédéfinis.

   L’option **[!UICONTROL Exclure les destinataires correspondant à ce segment]** permet de cibler les personnes destinataires ne répondant pas aux critères de ciblage définis. Pour utiliser cette option, cochez la case correspondante puis opérez un ciblage, comme défini précédemment, pour exclure les profils en résultant.

1. Saisissez le nom de votre audience dans le champ libellé, puis cliquez sur le bouton **[!UICONTROL Terminer]** pour valider votre audience.

   ![La définition de l&#39;élément cible avec le libellé mobile n&#39;est pas vide, un filtre sur Mobile et Terminer mis en surbrillance](assets/audience_finish.png){zoomable="yes"}

   Vous pouvez ajouter autant de populations cibles que nécessaire en cliquant de nouveau sur le bouton **[!UICONTROL Ajouter]**. Vous pouvez également en supprimer certaines en cliquant sur la croix située après leur libellé.

## Audience dans un fichier externe {#external-audience}

Vous pouvez utiliser Adobe Campaign pour envoyer une diffusion sur une audience qui ne se trouve pas dans sa base de données, mais dans un fichier externe.

Pour cela, procédez comme suit :

1. Dans l’éditeur de diffusion, cliquez sur le lien **[!UICONTROL À]**. Une fenêtre **[!UICONTROL Sélectionner la cible]** s’ouvre.

1. Sélectionnez l’option **[!UICONTROL Définie dans un fichier externe]**.

   ![Boîte de dialogue de la cible Select avec l&#39;option Défini dans un fichier externe sélectionnée et lien de définition du format de fichier](assets/audience_externalfile.png){zoomable="yes"}

1. Par défaut, les personnes destinataires sont importées dans la base de données. Vous devez sélectionner le **[!UICONTROL mapping de ciblage]** dans ce cas. Pour plus d’informations sur les mappings de ciblage, voir la section [Utiliser un mapping de ciblage](../../audiences/target-mappings.md).

   Vous pouvez également sélectionner **[!UICONTROL Ne pas importer les destinataires dans la base de données]**.

1. Lors de l’import de votre fichier, cliquez sur le lien **[!UICONTROL Définition du format du fichier...]** pour sélectionner et configurer le fichier externe.

1. Cliquez sur le bouton **[!UICONTROL Terminer]** pour valider votre audience.
