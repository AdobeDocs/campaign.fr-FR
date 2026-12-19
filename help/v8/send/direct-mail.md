---
title: Envoi de courriers avec Adobe Campaign
description: Prise en main du courrier dans Campaign
feature: Direct Mail
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: ff2be012-72f3-428d-a973-196fea7ec4ab
TQID: 'https://experienceleague.adobe.com/CDfK2RCVNzKde8WiEBdkq8ZB2JlPSjnFmP3cr9Nyox0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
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
source-wordcount: '1063'
ht-degree: 73%
---
# Création de diffusions courrier

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une diffusion courrier, définir son audience et son contenu de fichier, et valider ce dernier afin de partager un fichier d&#39;extraction avec le fournisseur qui diffusera les messages aux populations cibles.

>[!ENDSHADEBOX]

Les diffusions courrier permettent de générer un fichier d&#39;extraction contenant les données relatives à la population cible. Vous pouvez ensuite partager ce fichier avec le fournisseur qui enverra les messages aux populations cibles.

Les étapes de génération du fichier sont les suivantes :

1. [Création de la diffusion](#creating-a-direct-mail-delivery)
1. [Définition de l’audience](#defining-the-direct-mail-audience)
1. [Définition du contenu du fichier](#defining-the-direct-mail-content)
1. [Validation de la diffusion](#validating)
1. [Lancement de la diffusion](#start-delivery)

## Création de la diffusion{#creating-a-direct-mail-delivery}

Créez une diffusion courrier à partir du modèle. Vous pouvez dupliquer et configurer le modèle intégré **[!UICONTROL Diffuser par courrier (papier)]**.

Pour créer une diffusion courrier, procédez comme suit :

>[!NOTE]
>
>Les concepts globaux relatifs à la création d&#39;une diffusion sont présentés dans la section [Créer votre première diffusion](../start/create-message.md).

1. Créez une diffusion, par exemple depuis le tableau de bord des diffusions.
1. Sélectionnez le modèle de diffusion **Diffuser par courrier (papier)**.

   ![Nouvelle boîte de dialogue de diffusion avec le modèle Diffuser par courrier (papier) sélectionné dans la liste](assets/direct_mail.png)

1. Identifiez votre diffusion avec un libellé, un code et une description. Voir à ce sujet la section [Créer la diffusion](../start/create-message.md#create-the-delivery).
1. Cliquez sur **Continuer** pour valider ces informations et afficher la fenêtre de configuration du message.

## Définition de l’audience{#defining-the-direct-mail-audience}

Les profils des destinataires doivent contenir au minimum leurs noms et adresses postales.

Les adresses postales sont des champs calculés. Par défaut, une adresse peut contenir jusqu’à six lignes : la première contient le prénom et le nom, les suivantes contiennent les coordonnées postales (rue et compléments), et la dernière contient le code postal et la ville. La définition du champ postalAddress calculé par défaut peut être consultée dans le schéma nms:recipient.

Une adresse est considérée comme complète si les champs relatifs au nom, au code postal et à la ville ne sont pas vides. Les personnes destinataires dont les adresses sont incomplètes seront exclues des diffusions par courrier.

En savoir plus dans [Définir l&#39;audience cible](../start/create-message.md#target-population).

## Définition du contenu du fichier{#defining-the-direct-mail-content}

Utilisez l&#39;assistant d&#39;extraction pour définir les informations (colonnes) à exporter dans le fichier de sortie.

Le nom du fichier contenant les données extraites est défini dans le champ **[!UICONTROL Fichier]**. Le bouton situé à droite du champ vous permet d’utiliser des champs de personnalisation pour créer le nom du fichier.

Par défaut, le fichier d’extraction est créé et stocké sur le serveur. Vous pouvez l’enregistrer sur votre ordinateur. Pour cela, cochez l&#39;option **[!UICONTROL Rapatrier en local le fichier généré après l&#39;export]**. Dans ce cas, vous devez indiquer le chemin d&#39;accès au répertoire de stockage local et le nom du fichier.

![Onglet Extraction avec l’option Télécharger le fichier généré cochée et un chemin d’accès au fichier local saisi](assets/s_ncs_user_mail_delivery_local_file.png)

Pour une diffusion par courrier, le contenu de l’extraction est défini à partir du lien **[!UICONTROL Éditer le format du fichier d’extraction...]**.

![Onglet Extraction avec le lien Modifier le format du fichier d’extraction mis en surbrillance](assets/s_ncs_user_mail_delivery_format_link.png)

Ce lien permet d’accéder à l’assistant d’extraction afin de définir les informations (colonnes) à exporter dans le fichier de sortie.

![Assistant Données à extraire avec des champs déplacés des champs disponibles vers les colonnes de sortie](assets/s_ncs_user_mail_delivery_format_wz.png)

Vous pouvez insérer une URL personnalisée dans le fichier d’extraction. Pour plus d&#39;informations, consultez la section [Publier un formulaire web](../dev/web/publishing-a-web-form.md).

>[!NOTE]
>
>Cet assistant comprend les étapes de l&#39;assistant d&#39;exportation présentées dans la section [Utiliser les assistants d&#39;importation et d&#39;exportation](../start/import.md).

## Validation de la diffusion{#validating}

Vérifiez le résultat de l&#39;analyse et le contenu du fichier de sortie.

Dans le cadre d&#39;une opération marketing, à la date d&#39;extraction, le fichier d&#39;extraction est créé. Vous pouvez visualiser le contenu du fichier extrait, le valider ou modifier le format et relancer l&#39;extraction en cas de besoin. Une fois le fichier validé, vous pouvez envoyer l’e-mail de notification au routeur. En savoir plus à ce propos sur [cette page](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/marketing-campaign-approval.html?lang=fr){target="_blank"}.

Les concepts généraux lors de la validation d’une diffusion sont présentés dans [Préparer et valider votre diffusion](../start/create-message.md#validate-the-delivery).

Le fichier de sortie d&#39;une diffusion par courrier est généré pendant l&#39;analyse de la diffusion. Le contenu du fichier dépend des colonnes de sortie sélectionnées (consultez ce [fichier de section](#defining-the-direct-mail-content)).

>[!NOTE]
>
>La phase d&#39;analyse est présentée dans cette [section](delivery-analysis.md).

Pendant la phase d’analyse, le fichier est généré mais aucune information concernant les destinataires (à savoir les logs de diffusion) n’est mise à jour. Vous pouvez donc annuler ce traitement sans courir de risque.

Vérifiez le résultat de l’analyse et le contenu du fichier de sortie avant de cliquer sur le bouton **[!UICONTROL Confirmer la diffusion]**. Un message de confirmation permet de lancer la diffusion.

La confirmation de l&#39;envoi lance l&#39;extraction des données dans le fichier spécifié.

![Lancez la boîte de dialogue de confirmation de diffusion avec OK et Annulez pour une diffusion Courrier dont le statut est En attente](assets/s_ncs_user_postal_del_send_confirm_postal.png)

Vous pouvez ensuite fermer l’assistant et consulter les logs de diffusion depuis l’onglet **[!UICONTROL Diffusion]** accessible à partir du détail de cette diffusion.

Vous pouvez paramétrer le mode de récupération des logs de diffusion à partir de l&#39;onglet **[!UICONTROL Analyse]** des Propriétés de la diffusion.

Deux modes sont proposés :

* **[!UICONTROL Les messages sont considérés envoyés suite à la validation]** (mode par défaut) : dans ce mode de fonctionnement, tous les broadlogs sont mis à jour lorsque l&#39;opérateur confirme l&#39;envoi (leur statut passe de &#39;En attente de diffusion&#39; à &#39;Envoyé&#39;) et le statut de la diffusion devient automatiquement **[!UICONTROL Terminé]**.
* **[!UICONTROL Un fichier de résultats détermine les messages envoyés et en échec]** : ce mode permet de mettre à jour les broadlogs via un fichier externe transmis par le prestataire. Dans ce cas, un workflow pour traiter ces informations doit être utilisé afin de mettre à jour le statut du broadlog.

  >[!NOTE]
  >
  >Dans ce cas, l&#39;utilisateur doit aussi modifier l&#39;état de la diffusion en **[!UICONTROL Terminé]** dès que les broadlogs sont mis à jour.

## Lancement de la diffusion{#start-delivery}

Une fois le fichier d’extraction validé, cliquez sur **Confirmer la diffusion**. Un message de confirmation permet de lancer la diffusion.

La confirmation démarre l&#39;extraction des données dans le fichier spécifié.

Dans le cadre d’une campagne marketing, lorsque toutes les validations ont été accordées, les fichiers d’extraction sont créés via un workflow spécifique qui, dans une configuration par défaut, démarre automatiquement lorsqu’une diffusion de publipostage direct est en attente d’extraction. En savoir plus dans [cette section](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/marketing-campaign-deliveries.html?lang=fr){target="_blank"}.

>[!NOTE]
>
>Lorsque vous utilisez une activité **[!UICONTROL Publipostage direct]** dans un workflow, sa transition sortante transmet la population ciblée, et non le fichier d’extraction généré. Pour envoyer le fichier à un serveur, ajoutez une activité **[!UICONTROL Extraction de données]** après l’activité **[!UICONTROL Publipostage direct]**, puis une activité **[!UICONTROL Transfert de fichier]**.
