---
product: campaign
title: Utiliser des modèles de diffusion
description: Découvrez comment créer et utiliser des modèles de diffusion dans Campaign.
feature: Email, Push, SMS, Direct Mail, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3a4de36e-ba24-49ec-8113-f32f12c8ecdd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/bgnDExQAdWAsulXRjLGA46VthqPYWfNZRJ66C4ppF9M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1225'
ht-degree: 81%
---
# Utiliser des modèles de diffusion {#work-with-delivery-template}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment dupliquer un modèle intégré, convertir une diffusion, créer un modèle à partir de zéro et utiliser des modèles afin de réutiliser une configuration pour faciliter et normaliser votre implémentation.

>[!ENDSHADEBOX]

## Prise en main des modèles de diffusion

Chaque diffusion est créée à partir d’un modèle. Un modèle est une configuration qui peut être réutilisée pour faciliter et normaliser votre mise en œuvre. Vous pouvez utiliser un modèle intégré ou personnalisé.

Un modèle peut inclure des paramètres de configuration complets ou partiels, tels que :

* [Règles de typologie](../../automation/campaign-opt/campaign-typologies.md)
* Adresses d&#39;expéditeur et destinataire
* [Blocs de personnalisation](../send/personalization-blocks.md) de base
* Liens vers les [pages miroir](../send/mirror-page.md) et de désinscription
* Contenu, logo de la société ou signature
* Autres propriétés de diffusion, telles que la validité des ressources et les paramètres de reprise ou de mise en quarantaine.

![Icône de lecture pour le lien vidéo](assets/do-not-localize/how-to-video.png) [Découvrez cette fonctionnalité en vidéo](#delivery-template-video)

Les modèles de diffusion sont stockés dans le dossier **[!UICONTROL Ressources > Modèles > Modèles de diffusion]** de l’explorateur. Dans Adobe Campaign, vous pouvez utiliser deux types de modèles :

1. Modèles de diffusion **intégrés** d’Adobe Campaign - Des modèles intégrés sont disponibles pour chaque canal. Ils ne doivent être NI modifiés NI supprimés. Ils incluent une configuration de base pour chaque canal de diffusion. En tant qu’administrateur ou administratrice, vous pouvez définir des valeurs par défaut ou restreindre certaines fonctions pour les utilisateurs et utilisatrices, comme la modification des paramètres de suivi, des adresses e-mail d’expédition, etc. Les modèles intégrés apparaissent en gras dans la liste des modèles.

1. Modèles de diffusion **personnalisés** - En tant qu’administrateur ou administratrice Adobe Campaign, vous pouvez créer des modèles de diffusion. Il est conseillé de dupliquer et de mettre à jour un modèle intégré, plutôt que de créer un modèle entièrement nouveau. Vous pouvez par exemple configurer un modèle de diffusion par e-mail. Lorsque les utilisateurs et utilisatrices créeront une diffusion à partir de ce modèle, ils n’auront qu’à saisir le texte ou le contenu HTML. Tous les autres paramètres sont déjà définis.

>[!NOTE]
>
>Les modèles disponibles dépendent de vos droits d’accès, de la configuration de votre instance et du contexte. Par exemple, lorsque vous créez un service d&#39;information, vous pouvez associer un modèle de diffusion pour les messages de confirmation : vous ne pourrez alors accéder qu&#39;aux modèles dont le mapping de ciblage correspond au mapping d&#39;abonnement. Les autres modèles ne sont pas visibles dans ce contexte. Pour plus d&#39;informations, consultez les sections [Utiliser les mappings de ciblage](../audiences/target-mappings.md) et [Gérer les abonnements et les désabonnements](../start/subscriptions.md).


## Créer un modèle {#create-a-delivery-template}

Pour créer un modèle de diffusion, vous pouvez dupliquer un modèle intégré ou convertir une diffusion existante en modèle. Vous pouvez également créer un modèle de diffusion entièrement nouveau, mais cela n’est pas recommandé. Ces méthodes sont décrites ci-dessous.

### Dupliquer un modèle d&#39;offre existant{#copy-an-existing-template}

Un jeu de modèles intégrés pour chaque canal est inclus dans Campaign : e-mail, notification push, SMS, courrier, etc.

Le moyen le plus simple de créer un modèle de diffusion consiste à dupliquer et personnaliser un modèle intégré.

Pour dupliquer un modèle de diffusion, procédez comme suit :

1. Accédez à **[!UICONTROL Ressources > Modèles > Modèles de diffusion]** dans l’explorateur Adobe Campaign.
1. Sélectionnez un modèle de diffusion intégré. Les modèles intégrés sont affichés en gras dans la liste.
1. Cliquez avec le bouton droit et sélectionnez **[!UICONTROL Dupliquer]**.

   ![La liste des modèles de diffusion avec le menu contextuel ouvert et l&#39;option Dupliquer sélectionnée sur un modèle intégré](assets/duplicate-built-in-template.png)

1. Définissez les paramètres du nouveau modèle et enregistrez-le.

   ![Propriétés d&#39;un modèle d&#39;e-mail dupliqué avec son libellé, son adresse d&#39;expédition, son objet et son contenu HTML](assets/delivery-template-new.png)

Le modèle est alors ajouté dans la liste des modèles de diffusion. Vous pouvez désormais le sélectionner lors de la création d’une diffusion.

![Le modèle de diffusion répertorie dans une liste déroulante les modèles intégrés et le nouveau modèle personnalisé de diffusion Annonce par e-mail &#x200B;](assets/select-the-new-template.png)

### Conversion d’une diffusion existante en modèle {#convert-an-existing-delivery}

Une diffusion peut être convertie en modèle pour de nouvelles actions de diffusion répétées.

Pour convertir une diffusion en modèle, procédez comme suit :

1. Sélectionnez la diffusion dans la liste des diffusions, accessible à partir du nœud **[!UICONTROL Gestion de campagne]** de l’explorateur Campaign.

1. Cliquez avec le bouton droit et choisissez **[!UICONTROL Actions > Sauver comme modèle...]**.

   ![Menu contextuel de la liste de diffusion avec Actions et Enregistrer comme modèle sélectionnés](assets/save-as-template.png)

1. Modifiez les propriétés de la diffusion et sélectionnez le dossier dans lequel le nouveau modèle doit être enregistré (dans le champ **[!UICONTROL Dossier]**), ainsi que celui où les diffusions créées à partir de ce modèle doivent être créées (dans le champ **[!UICONTROL Dossier d’exécution]**).

   ![Propriétés de diffusion avec les champs Dossier d&#39;exécution, Dossier et Routage pour le nouveau modèle](assets/template-select-folders.png)

### Création d’un modèle {#create-a-new-template}

>[!NOTE]
>
>Afin d’éviter toute erreur de configuration, Adobe recommande de [dupliquer un modèle intégré](#copy-an-existing-template) et de personnaliser ses propriétés plutôt que de créer un modèle.

Pour configurer un modèle de diffusion à partir de zéro, procédez comme suit :

1. Accédez au dossier **Ressources** dans l’explorateur Campaign, puis sélectionnez **Modèles** et **Modèles de diffusion**.
1. Cliquez sur **Nouveau** dans la barre d’outils pour créer un modèle de diffusion.
1. Définissez le **Libellé** et le **Nom interne** du dossier.
1. Enregistrez le modèle et rouvrez-le.
1. Cliquez sur le bouton **Propriétés** pour adapter les paramètres.
1. Dans l&#39;onglet **Général**, validez ou modifiez les emplacements sélectionnés dans les menus déroulants **Dossier d&#39;exécution**, **Dossier** et **Routage**.
1. Remplissez la catégorie **Paramètres de l’e-mail** avec l’objet de l’e-mail et la population ciblée.
1. Ajoutez votre **contenu HTML** afin de personnaliser votre modèle. Vous pouvez afficher un [lien de page miroir](../send/mirror-page.md) et un lien de désinscription.
1. Sélectionnez l’onglet **Prévisualisation**. Dans le menu déroulant **Tester la personnalisation**, sélectionnez **Destinataire** pour obtenir un aperçu du modèle en tant que profil choisi.
1. Cliquez sur **Enregistrer**. Le modèle peut maintenant être utilisé dans une diffusion.


## Utilisation de modèles {#use-a-delivery-template}

### Création d’une diffusion depuis un modèle {#create-a-delivery-from-a-template}

Pour créer une diffusion basée sur un modèle existant, vous devez sélectionner le modèle dans la liste des modèles de diffusion proposés.

![Le modèle de diffusion répertorie dans une liste déroulante les modèles intégrés et le nouveau modèle personnalisé de diffusion Annonce par e-mail &#x200B;](assets/select-the-new-template.png)

Si le modèle ne s’affiche pas, cliquez sur le dossier **[!UICONTROL Choisir le lien]** situé à droite du champ permettant de parcourir les dossiers de Campaign.

![Boîte de dialogue de sélection du dossier affichant les modèles de diffusion, ouverte à partir du champ Modèle de diffusion](assets/browse-templates.png)

Sélectionnez le répertoire visé depuis le champ **[!UICONTROL Dossier]** ou cliquez sur l&#39;icône **[!UICONTROL Afficher les fils]** pour afficher le contenu des répertoires situés en sous-arborescence du répertoire courant.

Sélectionnez le modèle de diffusion à utiliser et cliquez sur **[!UICONTROL Ok]**.

### Exécution d’un modèle {#execute-a-template}

Vous pouvez lancer l&#39;exécution d&#39;un modèle directement depuis la liste des modèles, sans devoir créer de diffusion au préalable. Le modèle de diffusion peut être exécuté manuellement, comme décrit ci-dessous, ou déclenché par un événement (exécuté à un moment précis, lorsqu’un fichier est disponible sur le serveur, etc.), comme expliqué dans [cette section](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/action-activities/delivery).

Afin d’exécuter un modèle manuellement, voici la marche à suivre :

1. sélectionnez le modèle à exécuter et cliquez avec le bouton droit de la souris. Sélectionnez **[!UICONTROL Actions > Exécuter le modèle de diffusion...]**.

   Vous pouvez aussi utiliser le menu **[!UICONTROL Fichier > Actions > Exécuter le modèle de diffusion...]**.

   ![Liste des modèles de diffusion avec l&#39;option de menu Exécuter le modèle de diffusion sélectionnée](assets/execute-delivery-template.png)

1. Renseignez ensuite les paramètres de la diffusion et cliquez sur **[!UICONTROL Envoyer]**.

Cette action génère une diffusion dans le dossier associé au modèle. Le nom de cette diffusion est le nom du modèle de diffusion à partir duquel elle a été créée.

## Tutoriels vidéo {#delivery-template-video}

### Comment configurer un modèle de diffusion

La vidéo suivante montre comment configurer un modèle pour une diffusion ad hoc.

>[!VIDEO](https://video.tv.adobe.com/v/3409245?captions=fre_fr&quality=12)

### Comment configurer les propriétés des modèles de diffusion

La vidéo suivante montre comment définir les propriétés des modèles de diffusion et explique en détail chaque propriété.

>[!VIDEO](https://video.tv.adobe.com/v/3443403?captions=fre_fr&quality=12)

### Comment déployer un modèle de diffusion ad hoc

Cette vidéo montre comment déployer un modèle de diffusion email ad hoc. Elle explique aussi la différence entre une diffusion email et un workflow de diffusion.

>[!VIDEO](https://video.tv.adobe.com/v/3444959?captions=fre_fr&quality=12)

D’autres vidéos pratiques sur Campaign sont disponibles [ici](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=fr){target="_blank"}.
