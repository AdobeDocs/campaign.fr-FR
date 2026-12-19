---
title: Utilisation de Campaign et Adobe Target
description: Découvrez comment utiliser Campaign et Adobe Target
feature: Target Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 891a9a87-f3a4-405a-87ed-a7703be90a67
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/d5k2eJVXkyK0buudvJfqokZ5q9dPJhcDyiNcKImz-KE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 73%
---
# Utilisation de Campaign et Adobe Target

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment insérer une image dynamique depuis Adobe Target, créer des offres de redirection et des audiences, et créer une activité de ciblage d&#39;expérience afin de pouvoir afficher une version dynamique du contenu lorsqu&#39;un destinataire ouvre un e-mail.

>[!ENDSHADEBOX]

Connectez Campaign et Target pour inclure une offre provenant d&#39;Adobe Target dans une diffusion e-mail Adobe Campaign.

Cette intégration vous aide à implémenter les cas d&#39;utilisation comme suit : lorsqu&#39;un destinataire ouvre un e-mail envoyé via Adobe Campaign, un appel à Adobe Target vous permet d&#39;afficher une version dynamique du contenu. Cette version dynamique est calculée en fonction des règles définies en amont, lors de la création de l&#39;e-mail.

>[!NOTE]
>* L&#39;intégration prend uniquement en charge les images statiques. Les autres types de contenu ne peuvent pas être personnalisés.
>
>* En tant qu’utilisateur ou utilisatrice Managed Cloud Services, [contactez Adobe](../start/campaign-faq-comprehensive.md#support) pour implémenter des déclencheurs Experience Cloud dans Campaign.

Adobe Target peut utiliser les types de données suivants :

* Données issues de la base de données Adobe Campaign ;
* Segments associés à l&#39;identifiant visiteur dans Adobe Target, si les données utilisées ne sont pas soumises à des limitations légales ;
* données d&#39;Adobe Target : user agent, adresse IP, données de géolocalisation.

## Insertion de contenu dynamique

Dans l&#39;exemple ci-dessous, vous apprendrez comment intégrer **une offre dynamique** provenant d&#39;Adobe Target dans un e-mail Adobe Campaign.

Nous souhaitons créer un message contenant une image qui change dynamiquement en fonction du pays du destinataire. Les données sont envoyées avec chaque demande de mbox et dépendent de l&#39;adresse IP du visiteur.

Dans cet e-mail, nous souhaitons que les images changent dynamiquement en fonction des expériences utilisateur suivantes :

* L&#39;e-mail est ouvert en France.
* L&#39;e-mail est ouvert aux États-Unis.
* Si aucune de ces conditions n&#39;est remplie, une image par défaut s&#39;affiche.

![Variantes d&#39;e-mail par audience : par défaut, un avion, la Tour Eiffel française, la Statue de la Liberté américaine.](assets/target_4.png)

Les étapes suivantes doivent être réalisées dans Adobe Campaign et Adobe Target :

1. [Insertion de l&#39;offre dynamique dans un e-mail](#inserting-dynamic-offer)
1. [Créer des offres de redirection](#create-redirect-offers)
1. [Création d’audiences](#audiences-target)
1. [Création d&#39;une activité de ciblage d&#39;expérience](#creating-targeting-activity)
1. [Prévisualisation et envoi du message](#preview-send-email)

### Insertion de l&#39;offre dynamique dans un e-mail {#inserting-dynamic-offer}

Dans Adobe Campaign, définissez la cible et le contenu de votre e-mail. Vous pouvez insérer une image dynamique à partir d’Adobe Target.

Pour ce faire, spécifiez l’URL de l’image par défaut, le nom de l’emplacement et les champs que vous souhaitez transférer à Adobe Target.

Dans Adobe Campaign, vous pouvez insérer une image dynamique de Target dans un email de deux manières différentes :

* Si vous utilisez l&#39;éditeur Digital Content Editor, choisissez une image existante, puis sélectionnez **[!UICONTROL Insérer]** > **[!UICONTROL Image dynamique servie par Adobe Target]** depuis la barre d&#39;outils.

  ![Éditeur de contenu numérique avec image dynamique servie par Adobe Target sélectionné dans le menu de la barre d&#39;outils image](assets/target_5.png)

* Si vous utilisez l&#39;éditeur standard, placez le curseur à l&#39;endroit où vous souhaitez insérer l&#39;image et sélectionnez **[!UICONTROL Inclure]** > **[!UICONTROL Image dynamique servie par Adobe Target...]** dans le menu déroulant de personnalisation.

  ![Éditeur standard avec Inclure puis Image dynamique servie par Adobe Target sélectionné dans le menu de personnalisation](assets/target_12.png)

Vous pouvez ensuite définir les paramètres de l&#39;image :

* L&#39;URL de l&#39;**[!UICONTROL image par défaut]** correspond à l&#39;image affichée lorsqu&#39;aucune des conditions n&#39;est remplie. Vous pouvez également sélectionner une image dans votre bibliothèque Assets.
* L&#39;**[!UICONTROL emplacement de la cible]** correspond au nom de l&#39;emplacement de votre offre dynamique. Vous devrez sélectionner cet emplacement dans votre activité Adobe Target.
* La **[!UICONTROL landing page]** vous permet de rediriger l&#39;image par défaut vers une landing page par défaut. Cette URL s&#39;applique uniquement lorsque l&#39;image par défaut est affichée dans l&#39;e-mail final. Elle est facultative.
* Les **[!UICONTROL paramètres de décision additionnels]** définissent le mappage entre les champs définis dans les segments d&#39;Adobe Target et les champs d&#39;Adobe Campaign. Les champs d’Adobe Campaign utilisés doivent avoir été spécifiés au niveau du « rawbox ». Dans notre exemple, nous avons ajouté le champ Pays.

Dans Adobe Target, si vous utilisez les autorisations Enterprise, ajoutez la propriété correspondante dans ce champ. En savoir plus sur les autorisations Target Enterprise dans la [documentation Adobe Target](https://experienceleague.adobe.com/fr/docs/target/using/administer/manage-users/enterprise/properties-overview#administer){target="_blank"}.

![Insérer une image servie par la boîte de dialogue Adobe Target avec l’image par défaut, l’emplacement cible, la page de destination et les paramètres de décision](assets/target_13.png)

### Créer des offres de redirection {#create-redirect-offers}

Dans Adobe Target, vous pouvez créer différentes versions de votre offre. Selon chaque expérience utilisateur, vous pouvez créer une offre de redirection et spécifier l&#39;image qui sera affichée.

Dans notre cas, nous avons besoin de deux offres de redirection, la troisième (celle par défaut) étant définie dans Adobe Campaign.

1. Pour créer une offre de redirection dans Target Standard, cliquez sur **[!UICONTROL Offres (code)]** dans l’onglet **[!UICONTROL Contenu]**.

1. Cliquez sur **[!UICONTROL Créer]**, puis sur **[!UICONTROL Offre de redirection]**.

   ![Onglet Offres Adobe Target, Offres de code, avec le menu Créer ouvert et Offre de redirection en surbrillance](assets/target_9.png)

1. Saisissez le nom de votre offre et l&#39;URL de votre image.

   ![Formulaire de création d’offre de redirection Adobe Target avec le champ Nom défini sur Audience française et le champ URL de redirection](assets/target_6.png)

1. Suivez la même procédure pour l&#39;offre de redirection restante. Pour en savoir plus à ce sujet, consultez cette [documentation Adobe Target](https://experienceleague.adobe.com/docs/target/using/experiences/offers/offer-redirect.html?lang=fr#experiences){target="_blank"}.

### Création d’audiences {#audiences-target}

Dans Adobe Target, vous devez créer les deux audiences dans lesquelles les visiteurs de votre offre seront classés selon les différents contenus à diffuser. Pour chaque audience, ajoutez une règle pour définir qui pourra visualiser l’offre.

1. Pour créer une audience avec Target, dans l’onglet **[!UICONTROL Audiences]**, cliquez sur **[!UICONTROL Créer une audience]**.

   ![Onglet Audiences Adobe Target avec le bouton Créer une audience en surbrillance](assets/audiences_1.png)

1. Ajoutez un nom à l&#39;audience.

   ![Boîte de dialogue Nouvelle audience Adobe Target avec le champ Nom de l’audience et le bouton Ajouter une règle](assets/audiences_2.png)

1. Cliquez sur **[!UICONTROL Ajouter une règle]** et sélectionnez une catégorie. La règle utilise des critères spécifiques pour cibler les visiteurs et visiteuses. Vous pouvez affiner les règles en ajoutant des conditions ou en créant des règles dans d’autres catégories.

1. Suivez la même procédure pour les audiences restantes.

### Création d&#39;une activité de ciblage d&#39;expérience {#creating-targeting-activity}

Dans Adobe Target, il est nécessaire de créer une activité de ciblage d’expérience, définir les différentes expériences et les associer aux offres correspondantes.

Vous devez d&#39;abord définir l&#39;audience :

1. Pour créer une activité de ciblage d&#39;expérience, dans l&#39;onglet **[!UICONTROL Activités]**, cliquez sur **[!UICONTROL Créer une activité]**, puis sur **[!UICONTROL Ciblage d&#39;expérience]**.

   ![Onglet Activités Adobe Target avec le menu Créer une activité ouvert et le ciblage d’expérience mis en surbrillance](assets/target_10.png)

1. Sélectionnez **[!UICONTROL Formulaire]** comme **[!UICONTROL compositeur d&#39;expérience]**.

1. Choisissez une audience en cliquant sur le bouton **[!UICONTROL Changer l&#39;audience]**.

   ![Nouvelle étape Expériences d’activité avec l’option Modifier l’audience sélectionnée dans le menu Audience Tous les visiteurs](assets/target_10_2.png)

1. Sélectionnez l&#39;audience créée aux étapes précédentes.

   ![Boîte de dialogue Choisir une audience répertoriant la bibliothèque d’audiences avec tous les visiteurs et autres audiences](assets/target_10_3.png)

1. Créez une autre expérience en cliquant sur **[!UICONTROL Ajouter le ciblage d&#39;expérience]**.

Ajoutez ensuite le contenu pour chaque audience :

1. Sélectionnez le nom de l’emplacement choisi lors de l’insertion de l’offre dynamique dans Adobe Campaign.

   ![Activité de ciblage d’expérience avec l’emplacement v_rawbox sélectionné dans la liste Emplacement Select](assets/target_15.png)

1. Cliquez sur le bouton de liste déroulante et sélectionnez **[!UICONTROL Modifier l&#39;offre de redirection]**.

   ![Menu Contenu de l’activité avec l’option Modifier l’offre de redirection mise en surbrillance](assets/target_content.png)

1. Sélectionnez l&#39;offre de redirection précédemment créée.

   ![Boîte de dialogue d’offre de redirection Select avec l’offre d’audience en français sélectionnée et le bouton Enregistrer](assets/target_content_2.png)

1. Suivez la même procédure pour la deuxième expérience.

La fenêtre **[!UICONTROL Target]** résume votre activité. Si nécessaire, vous pouvez ajouter d’autres expériences.

![Étape Cible répertoriant l’audience française comme expérience A et l’audience américaine comme expérience B avec Ajouter une expérience](assets/target_experience.png)

La fenêtre **[!UICONTROL Objectif et paramètres]** permet de personnaliser votre activité en définissant une priorité, un objectif ou une durée.

La section **[!UICONTROL Paramètres de création de rapports]** permet de sélectionner une action et d&#39;éditer les paramètres qui déterminent à quel moment votre objectif est atteint.

![Étape Objectifs et paramètres avec la mesure d’objectif définie sur Conversion et Affichage d’une mbox pour v6_rawbox](assets/target_experience_2.png)

## Prévisualisation et envoi du message {#preview-send-email}

Dans Adobe Campaign, vous pouvez désormais prévisualiser votre e-mail et en tester le rendu pour différents destinataires.

Vous pouvez constater que l&#39;image change selon les différentes expériences créées.

Votre e-mail comprenant une offre dynamique provenant de Target peut maintenant être envoyé.

![Aperçu de l&#39;email de Marie Dupont montrant l&#39;image de la Tour Eiffel diffusée par Adobe Target pour le public français](assets/target_20.png)
