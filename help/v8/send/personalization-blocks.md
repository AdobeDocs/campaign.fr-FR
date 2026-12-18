---
title: Utiliser les blocs de personnalisation
description: Découvrez comment utiliser des blocs de personnalisation intégrés dans le contenu de votre message.
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 214ad693-d456-47ec-a9c8-199ba23c3d9c
TQID: 'https://experienceleague.adobe.com/741rGWSBuFksbOfXbuszEXq56DOI-Pfg8tEiHQLhQf8'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '802'
ht-degree: 77%
---
# Utiliser les blocs de personnalisation{#personalization-blocks}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment insérer des blocs de personnalisation intégrés et en créer des personnalisés afin de pouvoir ajouter du contenu dynamique avec un rendu spécifique à vos diffusions.

>[!ENDSHADEBOX]

Les blocs de personnalisation sont du contenu dynamique, qui contiennent un rendu spécifique que vous pouvez insérer dans vos diffusions. Vous pouvez par exemple ajouter un logo, un message de salutations ou un lien vers une page miroir.

Pour accéder aux blocs de contenu personnalisés, accédez au nœud **[!UICONTROL Ressources > Gestion de campagne > Blocs de personnalisation]** de l’explorateur Campaign. Les blocs de personnalisation intégrés sont répertoriés dans [blocs de personnalisation intégrés](#ootb-personalization-blocks).

Vous pouvez également définir de nouveaux blocs pour optimiser la personnalisation de vos diffusions. [En savoir plus](#create-custom-personalization-blocks).

## Insertion de blocs de personnalisation {#insert-personalization-blocks}

Pour insérer un bloc de personnalisation dans un message, procédez comme suit :

1. Dans l’éditeur de contenu de l’assistant de diffusion, cliquez sur l’icône de personnalisation et sélectionnez le menu **[!UICONTROL Inclure]**.
1. Sélectionnez un bloc de personnalisation dans la liste ou cliquez sur le menu **[!UICONTROL Autre...]** pour accéder à la liste complète.

   ![Incluez le sous-menu dans le menu de personnalisation répertoriant les blocs tels que Lien vers la page miroir, avec Autre... à la fin](assets/perso-content-block.png)

1. Le bloc de personnalisation est alors inséré sous forme de script. Il est automatiquement adapté au profil de la personne destinataire lors de la génération de la personnalisation.
1. Accédez à l’onglet **[!UICONTROL Prévisualisation]**, puis sélectionnez un destinataire pour visualiser le contenu de ce bloc en fonction de ce dernier.

Vous pouvez inclure le code source d’un bloc de personnalisation dans le contenu de la diffusion. Pour cela, cochez l&#39;option **[!UICONTROL Inclure le code source HTML du bloc]** lorsque vous le sélectionnez.

## Blocs de personnalisation intégrés {#ootb-personalization-blocks}

Les blocs de personnalisation intégrés sont les suivants :

* **[!UICONTROL Enabled by Adobe Campaign]** : insère le logo « Enabled by Adobe Campaign ».
* **[!UICONTROL Fonction de formatage d’un nom propre]** : génère la fonction JavaScript **[!UICONTROL toSmartCase]** qui convertit la première lettre de chaque mot en majuscule.
* **[!UICONTROL Salutations]** : permet d’insérer des salutations avec le nom complet du ou de la destinataire, suivi d’une virgule. Exemple : « Bonjour Pierre Martin, ».
* **[!UICONTROL Insérer le logo]** : insère un logo défini dans les paramètres de l&#39;instance.
* **[!UICONTROL Lien vers la page miroir]** : insère un lien vers la [page miroir](mirror-page.md). Le format par défaut est : « Si vous ne parvenez pas à voir correctement ce message, cliquez ici »
* **[!UICONTROL URL de page miroir]** : insère l’URL de page miroir qui permet aux concepteurs et conceptrices de diffusion de vérifier le lien.
* **[!UICONTROL URL d’acceptation d’une offre en mode unitaire]** : insère une URL permettant de définir une offre sur **[!UICONTROL Acceptée]**. (Ce bloc est disponible si le module Interaction est activé).
* **[!UICONTROL Confirmation de votre inscription]** : insère un lien permettant de confirmer l’abonnement.
* **[!UICONTROL Lien d’inscription]** : insère un lien d’abonnement. Ce lien est défini dans les paramètres de l’instance. Le contenu par défaut est le suivant : « Pour vous inscrire, cliquez ici. ».
* **[!UICONTROL Lien d’inscription (avec parrain)]** : insère un lien d’abonnement permettant d’identifier le visiteur ou la visiteuse et la diffusion. Ce lien est défini dans les paramètres de l’instance.
* **[!UICONTROL URL de la page d’inscription]** : insère une URL d’abonnement.
* **[!UICONTROL Style des e-mails de contenu]** et **[!UICONTROL Style de notification]** : génèrent un code qui formate un e-mail avec les styles HTML prédéfinis.
* **[!UICONTROL Lien de désinscription]** : insère un lien permettant de se désabonner de toutes les diffusions (liste bloquée). Le contenu associé par défaut est : « Vous recevez ce message car vous avez été en contact avec ***nom de votre organisation*** ou une entité associée. Pour ne plus recevoir de messages de ***nom de votre organisation***, cliquez ici. »

## Créer des blocs de personnalisation personnalisés {#create-custom-personalization-blocks}

>[!IMPORTANT]
>
>La version 8.9.3 d’comprend une mise à jour de la liste autorisée URL externe. Si un bloc de personnalisation personnalisé fait référence à une URL externe (par exemple, une image hébergée en externe), assurez-vous que le domaine est ajouté à la liste autorisée approuvée de votre instance afin que la ressource continue à se charger sans interruption. En tant qu’administrateur ou administratrice de Campaign, utilisez le panneau de contrôle pour ajouter et gérer des URL placées sur la liste autorisée. Pour connaître la procédure, consultez [Ajouter des autorisations d’URL](https://experienceleague.adobe.com/fr/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}.

Vous pouvez définir de nouveaux blocs de contenu personnalisés à insérer à partir de l’icône de personnalisation.

Pour créer un bloc de personnalisation, procédez comme suit :

1. Accédez au dossier **[!UICONTROL Ressources > Gestion de campagne > Blocs de personnalisation]** de l’explorateur Campaign.
1. Au-dessus de la liste des blocs intégrés, cliquez sur **[!UICONTROL Nouveau]**.

   ![Liste des blocs de personnalisation dans l&#39;explorateur Campaign avec une flèche sur le bouton Nouveau](assets/perso-new-block.png)

1. Renseignez le paramétrage du bloc de personnalisation :

   ![Nouveau formulaire de bloc de personnalisation avec libellé, nom interne, type de contenu et contenu de script pour un lien de désinscription](assets/perso-custom-block.png)

   * Saisissez le libellé du bloc. Ce libellé est affiché dans la fenêtre d’insertion du champ de personnalisation.
   * Sélectionnez un type de contenu de **Diffusion**.
   * Sélectionnez l’option **[!UICONTROL Afficher dans les menus de personnalisation]** pour pouvoir accéder à ce bloc à partir de l’icône d’insertion de champs de personnalisation.
   * Le cas échéant, activez l&#39;option **[!UICONTROL Le contenu du bloc de personnalisation dépend du format]** afin de définir deux blocs différents pour les emails HTML et Texte.
   * Saisissez le contenu (en HTML, texte, JavaScript, etc.) du bloc de personnalisation et cliquez sur **[!UICONTROL Enregistrer]**.

Une fois enregistré, le nouveau bloc de personnalisation est disponible dans l’éditeur de diffusion.

## Tutoriel vidéo {#personalization-blocks-video}

Dans la vidéo suivante, découvrez comment créer des blocs de contenu dynamiques et apprenez à les utiliser pour personnaliser le contenu de votre diffusion e-mail.

>[!VIDEO](https://video.tv.adobe.com/v/3449008?captions=fre_fr&quality=12)
