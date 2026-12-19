---
title: Prévisualiser et tester votre e-mail
description: Découvrez comment valider la diffusion avant l’envoi
feature: Personalization
role: User
level: Beginner
exl-id: 5b9fa90c-c23e-47a7-b2ca-de75da4da2ab
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uVVmB-6U7nTrC0ypEHAINNtp5tcE0gr8ambKwDK56ls'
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
source-wordcount: '911'
ht-degree: 77%
---
# Prévisualiser et tester votre e-mail {#preview-test}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment prévisualiser le contenu de votre e-mail, définir les destinataires du BAT, envoyer des BAT et définir les propriétés du BAT afin de détecter d&#39;éventuelles erreurs dans le contenu du message ou les paramètres de personnalisation.

>[!ENDSHADEBOX]

Une fois le contenu du message défini, prévisualisez-le et testez-le à l’aide de profils de test. Si vous avez inséré du [contenu personnalisé](personalize.md), vous pouvez vérifier son contenu dans le message à l’aide des données de profil de test. De plus, pour détecter d’éventuelles erreurs dans le contenu du message ou les paramètres de personnalisation, envoyez des BAT aux profils de test. Un BAT doit être envoyé à chaque modification afin de valider le contenu le plus récent.

## Prévisualiser le contenu {#preview-content}

Avant d’envoyer des BAT, il est recommandé de vérifier le contenu du message dans la section de prévisualisation de la fenêtre de diffusion.

Pour prévisualiser le contenu du message, procédez comme suit :

1. Accédez à l’onglet **Prévisualisation** de la diffusion.
1. Cliquez sur le bouton **[!UICONTROL Tester la personnalisation]** pour sélectionner un profil et remplir les données de personnalisation. Vous pouvez choisir un ou une destinataire spécifique dans la base, une adresse de contrôle ou sélectionner un profil parmi la population cible, s’il a déjà été défini. Vous pouvez également vérifier le contenu sans la personnalisation.

   ![Tester le menu de personnalisation dans l&#39;onglet Aperçu : Destinataire, Adresse de contrôle, Cible de la diffusion, Aucune personnalisation](assets/test-personalization.png)

1. La prévisualisation s’affiche et vous pouvez vérifier le rendu du message. Dans la prévisualisation du message, les éléments personnalisés sont remplacés par les données du profil de test sélectionné.

   ![Aperçu de l&#39;e-mail avec l&#39;objet et l&#39;en-tête personnalisés avec le prénom du profil de test sélectionné](assets/test-personalization-with-a-recipient.png)

1. Sélectionnez d’autres profils de test pour prévisualiser le rendu des e-mails pour chaque variante de votre message.

## Envoi de BAT {#send-proofs}

Pour les diffusions e-mail, vous pouvez envoyer des BAT pour valider le contenu de votre message. L’envoi de BAT permet de vérifier le lien d’exclusion, la page miroir et d’autres liens, de valider le message, de vérifier le bon affichage des images, de détecter les erreurs possibles, etc. Vous souhaiterez peut-être également vérifier votre conception et le rendu sur différents appareils.

Le BAT est un message spécifique qui permet de tester un message avant son envoi à l’audience principale. Les destinataires du BAT procèdent ensuite à la validation du message : rendu, contenu, paramètres de personnalisation et configuration.

### Destinataires des BAT {#proofs-recipients}

La cible du BAT peut être définie dans le modèle de diffusion ou être spécifique à une diffusion. Dans les deux cas, accédez à l’écran de définition de la cible à partir du lien **[!UICONTROL À]** et cliquez sur l’onglet **[!UICONTROL Cible des BAT]**.

Boîte de dialogue Select Target, onglet Cible des BAT, avec la liste déroulante Mode de ciblage et le bouton Ajouter![&#128279;](assets/target-of-proofs.png)

Sélectionnez le type de cible du BAT dans la liste déroulante **[!UICONTROL Mode de ciblage]**.

* Utilisez l’option **[!UICONTROL Définition d’une cible de BAT spécifique]** pour sélectionner les destinataires cibles du BAT dans la base de données.
* Utilisez l’option **[!UICONTROL Substitution de l’adresse]** pour saisir les adresses e-mail et utiliser les données des destinataires cibles pour valider le contenu. Les adresses de substitution peuvent être saisies manuellement ou sélectionnées dans la liste déroulante. L’[énumération](../config/enumerations.md) associée est **Adresse de substitution (rcpAddress)**.

  Par défaut, la substitution est effectuée de manière aléatoire, mais vous pouvez sélectionner un destinataire spécifique dans la cible principale à l’aide de l’icône **[!UICONTROL Détail]**.

  ![Substitution du mode d&#39;adresse répertoriant les adresses de BAT, avec l&#39;icône Détail utilisée pour sélectionner un profil spécifique](assets/target-of-proofs-substitution-details.png){width="800"}

  Choisissez l’option **[!UICONTROL Sélectionner un profil (doit être inclus dans la cible)]** et sélectionnez un ou une destinataire.

  ![Boîte de dialogue de destinataire de BAT autonome avec l&#39;option de profil Select a et un destinataire choisi dans la liste](assets/target-of-proofs-substitution.png){width="800"}


* Utilisez l’option **[!UICONTROL Adresses de contrôle]** pour utiliser des adresses de contrôle en tant que cible du BAT. Ces adresses peuvent être importées à partir d’un fichier ou saisies manuellement.

  >[!NOTE]
  >
  >Les adresses de contrôle n’appartiennent pas à la table des destinataires par défaut (nms:recipient). Elles sont créées dans une table distincte. Si vous étendez le tableau des destinataires avec de nouvelles données, vous devez étendre le tableau des adresses de contrôle avec les mêmes données.

  En savoir plus sur les adresses de contrôle dans [Création de profils de test dans Campaign](../audiences/test-profiles.md).

* Utilisez l’option **[!UICONTROL Cible spécifique et Adresses de contrôle]** pour cumuler des adresses de contrôle et des adresses e-mail spécifiques. Les paramétrages correspondants sont alors définis dans deux sous-onglets distincts.

### Envoi d&#39;un BAT {#proofs-send}

Pour envoyer des BAT, procédez comme suit :

1. Dans l’écran de définition du message, cliquez sur le bouton **[!UICONTROL Envoyer un BAT]**.
1. Dans la fenêtre **[!UICONTROL Envoyer un BAT]**, vérifiez les destinataires du BAT.
1. Cliquez sur **[!UICONTROL Analyser]** pour lancer la préparation des messages de BAT.

   ![Envoyez une fenêtre de BAT avec des adresses de substitution et le log d’analyse de diffusion s’exécutant après avoir cliqué sur Analyser](assets/send-proof-analyze.png){width="800"}

1. Une fois la préparation de la diffusion terminée, cliquez sur le bouton **[!UICONTROL Confirmer l’envoi]** pour commencer à envoyer les messages de BAT.

Accédez à l’onglet **[!UICONTROL Audit]** de la diffusion pour vérifier la diffusion des copies de BAT.

Il est recommandé d’envoyer des BAT après chaque modification du contenu du message.

>[!NOTE]
>
>Dans le BAT envoyé, le lien vers la page miroir est inactif. Il n’est actif que dans les messages finaux.

### Propriétés du BAT {#proofs-properties}

Les propriétés du BAT sont définies dans l’onglet **[!UICONTROL Avancé]** de la fenêtre des propriétés de la diffusion. Accédez au lien **[!UICONTROL Propriétés du BAT...]** pour définir les paramètres et le libellé des BAT. Vous pouvez choisir de conserver les éléments suivants :

* les adresses du BAT en double
* les adresses du BAT placées sur la liste bloquée
* les adresses du BAT en quarantaine

Par défaut, les messages de BAT sont identifiés par la mention `Proof #N` dans l’objet, où `N` est le numéro du BAT. Ce nombre est incrémenté à chaque analyse de diffusion du BAT. Vous pouvez modifier le préfixe `proof`, le cas échéant.

![Boîte de dialogue Propriétés de l’épreuve à partir de l’onglet Avancé avec les options de l’épreuve et le champ Préfixe de libellé défini sur Épreuve](assets/proof-parameters.png){width="800"}


## Vidéo pratique {#video-proof}

Découvrez comment envoyer et valider un BAT pour une diffusion e-mail.

>[!VIDEO](https://video.tv.adobe.com/v/3447001?captions=fre_fr)
