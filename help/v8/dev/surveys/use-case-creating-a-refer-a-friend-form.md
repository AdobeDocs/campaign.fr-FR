---
product: campaign
title: Créer un questionnaire de parrainage d'un ami
description: Découvrez les étapes de création d'un formulaire de parrainage d'un ami
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: bd94c41a-813a-4ddb-a2bd-c3deab022482
TQID: 'https://experienceleague.adobe.com/n0qp8Q0p18fMbRYxAOu5Qj-0TCf8YgL5vF71F-ZGjbM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '867'
ht-degree: 70%
---
# Cas d’utilisation : création d’un formulaire de référence{#use-case-creating-a-refer-a-friend-form}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un formulaire Web avec un bloc de parrainage, lier le parrain au parrain dans un script et envoyer un message au parrain afin que vous puissiez permettre aux destinataires de recommander un ami par adresse électronique.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Les questionnaires ne sont pas disponibles pour les [déploiements de Campaign FFDA](../../architecture/enterprise-deployment.md).



Dans cet exemple, nous allons proposer un jeu-concours aux destinataires de la base de données. Le formulaire web de participation inclura une section permettant d’indiquer des réponses, et une autre permettant de parrainer un ami ou une amie en communiquant son adresse e-mail.

![Formulaire de concours avec zone d&#39;identification, zone de quiz avec questions aléatoires et zone d&#39;invitation pour recommander un ami](assets/s_ncs_admin_survey_viral_sample_0.png)

Les blocs d&#39;identification et de jeu sont construits selon les procédures décrites ci-avant, dans ce document.

Les étapes de paramétrage et de réalisation du bloc de parrainage sont les suivantes :

1. Créez un formulaire Web de jeu-concours, avec des questions et une zone de saisie des coordonnées d&#39;un ami, comme dans l&#39;exemple ci-dessous :

   ![Structure de formulaire de concours avec une section Identification, Jeu et Parrainage avec des champs de contact d&#39;ami](assets/s_ncs_admin_survey_viral_sample_2.png)

   Le champ **Votre message** permet de saisir un message à l’intention du filleul ou de la filleule. Le parrain ou la marraine doit également saisir ses **Nom**, **Prénom** et **E-mail**.

   Les informations saisies dans les champs sont stockées dans une table spécifique : la table des visiteurs.

   >[!NOTE]
   >
   >Tant que le destinataire n&#39;a pas exprimé son consentement, vous ne pouvez pas le stocker parmi les destinataires la base de données. Il sera donc provisoirement stocké dans la table des **visiteurs et visiteuses** (**nms:visitor**) conçue pour les campagnes de marketing viral. Cette table est régulièrement purgée de son contenu par les opérations de **cleansing**.
   >
   >Dans notre exemple, nous allons en cibler les destinataires pour leur proposer de participer à ce concours, sur les conseils de leur parrain ou marraine. Cependant, dans ce message, nous souhaitons également leur proposer un abonnement à l’un de nos services d’information. Si ces personnes s’abonnent, elles peuvent être stockés dans la base de données.

   ![Structure de formulaire avec le champ Son nom dans la section Référencer un ami sélectionnée](assets/s_ncs_admin_survey_viral_sample_5.png)

   Le contenu des champs relatifs au filleul sera utilisé dans le script de création de son profil ainsi que dans le message qui lui sera adressé.

1. Créez un premier script afin d&#39;associer le parrain à son filleul.

   Il contient les instructions suivantes :

   ![Diagramme de formulaire avec la zone de script d&#39;informations du parrain ouverte, définissant les champs d&#39;identifiant visiteur, d&#39;URL de transfert et de parrain](assets/s_ncs_admin_survey_viral_sample_4.png)

   ```javascript
   ctx.recipient.visitor.@id = xtk.session.GetNewIds(1)
   ctx.recipient.visitor.@forwardUrl = "APP5"
   ctx.recipient.visitor.@referrerEmail = ctx.recipient.@email
   ctx.recipient.visitor.@referrerFirstName = ctx.recipient.@firstName
   ctx.recipient.visitor.@referrerLastName = ctx.recipient.@lastName
   ```

   Le nom, le prénom et l’adresse e-mail renseignés dans le bloc d’identification de la page sont identifiés comme les nom, prénom et adresse e-mail du parrain ou de la marraine. Ces champs seront réinjectés dans le corps du message envoyé au filleul ou à la filleule.

   La valeur APP5 correspond au nom interne du formulaire Web : cette information permet de connaître l&#39;origine du filleul, c&#39;est-à-dire d&#39;associer le visiteur au formulaire Web à partir duquel il a été créé.

1. La boîte d&#39;enregistrement permet de collecter les informations et les stocker dans la base de données.

   ![Boîte de dialogue de stockage avec l&#39;élément Visiteur sélectionné dans les options de réconciliation pour stocker le filleul](assets/s_ncs_admin_survey_viral_sample_4b.png)

1. Créez ensuite le modèle de diffusion associé au service d&#39;information créé lors de l&#39;étape 1. Il sera sélectionné dans le champ **[!UICONTROL Choix du scénario]** du service d&#39;information.

   Le modèle de diffusion utilisé pour créer le message de proposition de parrainage contient les informations suivantes :

   ![Inviter un modèle de diffusion ami avec un objet et du contenu HTML qui utilise des champs de personnalisation](assets/s_ncs_admin_survey_viral_sample_7.png)

   Les caractéristiques de ce modèle sont les suivantes :

   * Vous devez sélectionner la table des visiteurs comme mapping de ciblage.

     ![Boîte de dialogue Select target avec les visiteurs (nms:visitor) sélectionnée comme mapping de ciblage de la diffusion](assets/s_ncs_admin_survey_viral_sample_7b.png)

   * Les coordonnées du filleul ou de la filleule, ainsi que les informations relatives au parrain ou à la marraine, proviennent de la table des visiteurs et visiteuses. Elles sont insérées à l’aide du bouton de personnalisation.

     ![Menu Personalization dans le contenu de la diffusion, sous-menu Visiteur répertoriant les champs Nom, Prénom, E-mail et Référent](assets/s_ncs_admin_survey_viral_sample_7a.png)

   * Ce modèle contient un lien vers le formulaire du jeu-concours et le lien d&#39;inscription pour que le filleul puisse s&#39;abonner à la newsletter.

     Le lien d&#39;inscription est inséré au travers d&#39;un bloc de personnalisation. Par défaut, il permet d&#39;abonner les profils au service **newsletter**. Ce bloc de personnalisation peut être modifié en fonction de vos besoins, par exemple pour abonner le destinataire à un autre service.

   * Le nom interne (ici, « referrer ») sera utilisé dans le script de diffusion du message, à l’étape suivante.

   >[!NOTE]
   >
   >Consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/send/create-templates.html?lang=fr){target="_blank"} pour plus d’informations sur les modèles de diffusion.

1. Créez le second script qui permet de procéder à l’envoi des messages d’abonnement.

   ![Stockage du filleul de la boîte de script et envoi du message, avec un code qui met en file d&#39;attente la notification par e-mail au filleul](assets/s_ncs_admin_survey_viral_sample_7c.png)

   ```javascript
   // Updtate visitor to have a link to the referrer recipient
   ctx.recipient.visitor.@referrerId = ctx.recipient.@id
   ctx.recipient.visitor.@xtkschema = "nms:visitor"
   ctx.recipient.visitor.@_operation = "update" 
   ctx.recipient.visitor.@_key = "@id" 
   xtk.session.Write(ctx.recipient.visitor)
   
   // Send email to friend
   nms.delivery.QueueNotification("referrer",
   <delivery>
   <targets>
     <deliveryTarget>
       <targetPart type='query' exclusion='false' ignoreDeleteStatus='false'>
         <where>
           <condition expr={'@id IN ('+ ctx.recipient.visitor.@id +')' }/>
         </where>
       </targetPart>
      </deliveryTarget>
     </targets>
    </delivery>)
   ```

1. Publiez le formulaire du jeu-concours et envoyez une proposition de participation aux destinataires de la cible initiale. Lorsque l&#39;un d&#39;entre eux souhaite inviter un ami à participer, une diffusion basée sur le modèle **Offre de parrainage** est créée.

   ![Page du quiz terminée avec une section Inviter un ami et la liste des diffusions indiquant que la diffusion est en cours](assets/s_ncs_admin_survey_viral_sample_8.png)

   Le filleul est ajouté dans le dossier des visiteurs, sous le noeud **[!UICONTROL Administration > Visiteurs]** :

   ![Dossier des visiteurs répertoriant le filleul, avec l’onglet Général du visiteur indiquant le nom, l’adresse électronique et le référent](assets/s_ncs_admin_survey_viral_sample_9.png)

   Leur profil contient les informations saisies par leur parrain ou marraine. Il est stocké en fonction des paramétrages renseignés dans le script du formulaire. Si ces personnes décident de s’abonner à la newsletter, elles seront enregistrées dans la table des destinataires.
