---
title: Envoyer des e-mails avec Adobe Campaign
description: Commencez à utiliser les e-mails dans Adobe Campaign. Envoyez des e-mails personnalisés à une population cible.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '753'
ht-degree: 69%
---
# Concevoir et envoyer des e-mails

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une diffusion e-mail avec des données personnalisées, un lien suivi et une page miroir, puis tester et valider la diffusion afin de pouvoir envoyer des e-mails personnalisés à la population cible.

>[!ENDSHADEBOX]

Avec Adobe Campaign, créez des diffusions e-mail pour envoyer des e-mails personnalisés à la population cible. [En savoir plus](../send/send.md)

>[!NOTE]
>
>Pour créer des e-mails captivants et personnalisés, accédez à l’[interface d’utilisation web](../start/campaign-ui.md#ac-web-ui). Adobe Campaign est fourni avec le concepteur d’e-mail, une interface intuitive par glisser-déposer, qui vous permet de concevoir et d’affiner le contenu de chaque e-mail.


Découvrez les étapes clés de création et de configuration d’une diffusion dans [Créez votre première diffusion](../start/create-message.md).

## Création d’une diffusion par e-mail

Créez des e-mails personnalisés et pertinents qui sont également conformes au reste de l&#39;expérience client.

![Éditeur de diffusion d&#39;email avec un objet, du contenu HTML et la liste des URL trackées affichée ci-dessous](assets/new-email-content.png)


Dans l&#39;exemple suivant, vous découvrirez les étapes de conception d&#39;une diffusion e-mail dans Adobe Campaign contenant des données personnalisées, des liens vers une URL externe et un lien vers la page miroir.

1. **Création de la diffusion**

   Pour créer une nouvelle diffusion, accédez à l&#39;onglet **Campagnes**, cliquez sur **Diffusions**, puis sur le bouton **Créer** au-dessus de la liste des diffusions existantes.

   ![Liste des diffusions dans l&#39;onglet Campagnes avec le nœud Diffusions et le bouton Créer en surbrillance](assets/delivery_step_1.png)

1. **Sélection du modèle**

   Sélectionnez un modèle de diffusion et nommez votre diffusion. Ce nom sera visible uniquement par les utilisateurs et utilisatrices de la console Adobe Campaign et non par vos destinataires, mais cet intitulé s’affichera dans la liste de vos diffusions. Cliquez sur **[!UICONTROL Continuer]**.

   ![Nouvelle boîte de dialogue de diffusion avec le modèle de diffusion E-mail sélectionné et un libellé saisi, puis Continuer](assets/dce_delivery_model.png)

1. **Importation de votre contenu**

   Cliquez sur l&#39;onglet **Source** pour coller votre contenu HTML.

   ![Éditeur de diffusion d’e-mail avec l’onglet Source ouvert affichant le code HTML à coller](assets/paste-content.png)

   >[!NOTE]
   >
   >Pour éviter des problèmes de performances, les images incluses dans les e-mails ne doivent pas dépasser 100 Ko.

1. **Personnalisation de votre message**

   * Ajoutez les nom et prénom de vos destinataires

     Pour insérer les noms et prénoms des profils ciblés dans le contenu du message, placez le curseur à l&#39;endroit où vous souhaitez les insérer, cliquez sur la dernière icône de la barre d&#39;outils, puis cliquez sur **[!UICONTROL Inclure]** et sélectionnez **[!UICONTROL Salutations]**.

     ![Menu Personalization avec Inclure puis Salutations sélectionné dans le contenu de l’e-mail HTML](assets/include-greetings.png)

     Accédez à l’onglet Aperçu pour vérifier la personnalisation en sélectionnant un destinataire.

     ![Onglet Aperçu avec un destinataire sélectionné et le message d&#39;accueil personnalisé mis en surbrillance dans le texte de l&#39;e-mail](assets/perso-check.png)

     En savoir plus sur les options de personnalisation dans [Prise en main de la personnalisation](personalize.md).

   * Insertion d&#39;un lien tracké

     Pour amener les destinataires d&#39;une diffusion vers une adresse externe via une image ou un texte, sélectionnez-la et cliquez sur l&#39;icône **[!UICONTROL Ajouter un lien]** dans la barre d&#39;outils.

     Saisissez l&#39;URL pour le lien dans le champ **URL** à l&#39;aide du format suivant **https://www.monURL.com**, puis confirmez.

     ![Ajoutez une boîte de dialogue de lien hypertexte avec une URL saisie et le bouton Ajouter, sur le texte sélectionné](assets/add-a-link.png)

   * Ajouter une page miroir

     Pour permettre à vos destinataires d’accéder au contenu de votre diffusion dans un navigateur web, ajoutez un lien vers la [page miroir](mirror-page.md) de votre message.

     Placez le curseur à l’endroit où vous souhaitez insérer ce lien, cliquez sur la dernière icône de la barre d’outils, puis sur **[!UICONTROL Inclure]** et sélectionnez **[!UICONTROL Lien vers la page miroir]**.

     En savoir plus sur la gestion de la page miroir dans [Ajoutez un lien vers la page miroir](mirror-page.md#link-to-mirror-page).

1. Vous pouvez définir des paramètres supplémentaires pour votre e-mail, tels que l’envoi d’une copie de vos messages à une adresse en Cci, la modification du format du message, la définition d’un codage spécifique, etc. En savoir plus sur les [paramètres d’e-mail dans Adobe Campaign](email-parameters.md).

1. Une fois le contenu prêt, cliquez sur **Enregistrer** : elle s’affiche désormais dans votre liste de diffusions, sous l’onglet **[!UICONTROL Campagnes > Diffusions]**.

Votre première diffusion e-mail est prête. Vous devez maintenant définir l&#39;audience, valider la diffusion et l&#39;envoyer.

Découvrez comment créer un workflow pour importer le contenu d’un e-mail dans ce [cas d’utilisation](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=fr){target="_blank"}.

>[!MORELIKETHIS]
>
>* [Créer une diffusion](../start/create-message.md)
>* [Créer et utiliser un modèle d’e-mail](create-templates.md)
>* [Sélectionner l’audience de votre e-mail](../audiences/gs-audiences.md)
>* [Valider une diffusion et envoyer des BAT](preview-and-proof.md)
>* [Configurer et envoyer la diffusion](configure-and-send.md)
>* [Bonnes pratiques de diffusion](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/send/delivery-best-practices.html?lang=fr){target="_blank"}

## Tester et valider vos e-mails

Campaign propose plusieurs méthodes permettant de tester et valider vos e-mails avant de les envoyer à vos audiences. Découvrez comment prévisualiser et tester le contenu de votre e-mail dans [Prévisualiser et tester votre e-mail](../send/preview-and-proof.md).

Vous pouvez ainsi :

* [Envoi de BAT](preview-and-proof.md)
* [Ajout d’adresses de contrôle](../audiences/test-profiles.md)
* [Vérifier les logs d’analyses de diffusion](delivery-analysis.md)

