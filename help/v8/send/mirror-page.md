---
title: Ajouter un lien vers la page miroir
description: Découvrez comment ajouter et configurer un lien vers la page miroir.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 7bf3937c-484d-4404-8a9b-de7a10f5455a
TQID: 'https://experienceleague.adobe.com/IhK-z4Uj1G3O90YyCAlqdy39qACE6jcMvpjv875OhLc'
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
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '558'
ht-degree: 76%
---
# Lien vers la page miroir {#mirror-page}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter un lien à la page miroir, gérer sa génération et vérifier qu’elle correspond à un destinataire, afin de permettre aux utilisateurs d’afficher votre e-mail en ligne s’ils rencontrent des problèmes de rendu ou des images endommagées dans leur boîte de réception.

>[!ENDSHADEBOX]

## À propos de la page miroir {#about-mirror-page}

La page miroir est une version en ligne de votre e-mail.

La plupart des clients de messagerie affichent les images sans problème. Toutefois, certains préréglages peuvent empêcher le rendu des images, notamment pour des raisons de sécurité. Les utilisateurs et utilisatrices consultent la page miroir d’un e-mail en cas de problème d’affichage des images dans leur boîte de réception ou lorsque ces dernières sont endommagées. Il est également recommandé de fournir une version en ligne pour des raisons d’accessibilité ou pour faciliter le partage sur les réseaux sociaux.

La page miroir générée par Adobe Campaign contient toutes les données de personnalisation.

![exemple de lien miroir](assets/mirror-page-link.png){width="600"}

## Ajouter un lien vers la page miroir {#link-to-mirror-page}

Il est recommandé d’insérer un lien vers la page miroir. Vous pouvez nommer le lien « Afficher cet e-mail dans votre navigateur » ou « Lire ceci en ligne », par exemple. Il se trouve généralement dans l’en-tête ou le pied de page de l’e-mail.

Dans Adobe Campaign, vous pouvez insérer un lien vers la page miroir dans le contenu de l’e-mail à l’aide du **bloc de personnalisation** dédié. Le bloc de personnalisation intégré **Lien vers la page miroir** insère le code suivant dans le contenu de votre e-mail : `<%@ include view='MirrorPage' %>`.

![Menu de personnalisation de l’éditeur d’e-mail avec l’option Inclure, puis Lien vers la page miroir sélectionnée](assets/mirror-page-insert.png){width="800"}


Pour plus d’informations sur l’insertion de blocs de contenu de personnalisation, reportez-vous aux [blocs de personnalisation](personalization-blocks.md).

## Gérer la génération des pages miroir {#mirror-page-generation}

Par défaut, la page miroir est automatiquement générée par Adobe Campaign si le contenu de l’e-mail n’est pas vide et s’il comporte un lien vers la page miroir (ou lien miroir).

Vous pouvez choisir le mode de génération de la page miroir de l’e-mail. Plusieurs options s’offrent à vous dans les propriétés de la diffusion. Pour accéder à ces options, procédez comme suit :

1. Accédez à l’onglet **[!UICONTROL Validité]** des propriétés de l’e-mail.
1. Dans la section **Gestion de la page miroir**, consultez la liste déroulante **[!UICONTROL Mode]** pour découvrir toutes les options.

![Onglet Validité avec le menu déroulant Mode de gestion de la page miroir répertoriant quatre options de génération](assets/mirror-page-generation.png){width="800"}

Outre le mode par défaut, les options suivantes sont disponibles :

* **[!UICONTROL Forcer la génération de la page miroir]** : ce mode permet de générer la page miroir même si aucun lien vers la page miroir n’est inséré dans la diffusion.
* **[!UICONTROL Ne pas générer de page miroir]** : ce mode permet d’éviter de générer une page miroir, même si le lien est présent dans la diffusion.
* **[!UICONTROL Générer une page miroir accessible depuis l’identifiant du message]** : ce mode permet d’accéder au contenu de la page miroir, dans la fenêtre du log de diffusion, lorsque l’e-mail ne contient pas de lien vers celle-ci, comme indiqué ci-dessous.

## Vérifier la page miroir pour un ou une destinataire {#mirror-page-access}

Vous pouvez accéder au contenu de la page miroir telle qu’elle s’affiche pour un ou une destinataire spécifique d’une diffusion et renseignée avec les données de personnalisation de cette personne.

Pour accéder à cette page miroir, procédez comme suit :

1. Une fois la diffusion envoyée, ouvrez-la et accédez à l’onglet **[!UICONTROL Diffusion]**.

1. Sélectionnez un ou une destinataire, puis cliquez sur le lien **[!UICONTROL Afficher la page miroir de ce message...]**.

   ![Logs de diffusion avec un journal sélectionné et le lien Afficher la page miroir de ce message en bas à gauche](assets/mirror-page-display.png){width="800"}

   La page miroir s’affiche dans un écran dédié, avec les données de personnalisation du ou de la destinataire sélectionné(e).
