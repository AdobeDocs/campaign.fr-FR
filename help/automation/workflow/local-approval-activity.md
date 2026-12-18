---
product: campaign
title: Utilisation de l’activité de validation en local
description: Découvrez comment utiliser l’activité Validation en local
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 31089026-3fc0-4491-8b70-0fb7fd1e3ac0
TQID: 'https://experienceleague.adobe.com/x9fk57YF-iS3FIPj8elQfwaB3UuDs5hzmo05zkYMhkQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1838'
ht-degree: 78%
---
# Utilisation de l’activité de validation en local{#using-the-local-approval-activity}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un modèle de répartition de données, créer le workflow de ciblage avec des activités Validation en local et Attente , et effectuer le suivi des tâches de validation afin de pouvoir configurer un processus de validation des destinataires avant l&#39;envoi de la diffusion.

>[!ENDSHADEBOX]

Intégrée à un workflow de ciblage, l&#39;activité **[!UICONTROL Validation en local]** permet de mettre en place un processus de validation des destinataires avant l&#39;envoi de la diffusion.

>[!CAUTION]
>
>Pour utiliser cette fonction, vous devez acheter le module Marketing distribué, qui est une option de Campaign. Veuillez vérifier votre contrat de licence.

Pour réaliser ce cas d&#39;utilisation, nous avons créé le workflow de ciblage suivant :

![Workflow de ciblage : deux requêtes, intersection, partage, notification de validation, diffusion, attente, notification de retour, fin](assets/local_validation_workflow.png)

Les étapes principales du processus de validation en local sont les suivantes :

1. La population issue du ciblage peut être limitée à partir d&#39;une activité de type **[!UICONTROL Partage]** utilisant un modèle de répartition de données.

   ![Liste de distribution de données à 10 % par domaine, ce qui limite la sortie de partage de 3 332 à 333 destinataires dans le workflow](assets/local_validation_intro_1.png)

1. L’activité **[!UICONTROL Validation en local]** prend ensuite le relais et envoie un e-mail de notification à chaque personne responsable locale. L’activité est ensuite mise en attente jusqu’à ce que chaque personne responsable locale approuve les personnes destinataires qui lui sont assignées.

1. Lorsque la date limite de validation est atteinte, le workflow reprend. Dans notre exemple, l&#39;activité **[!UICONTROL Diffusion]** démarre et la diffusion est envoyée aux cibles validées.

   >[!NOTE]
   >
   >Une fois le délai d&#39;attente passé, les destinataires qui n&#39;ont pas été validés ne sont pas pris en compte dans le ciblage.

   ![Workflow avec l’activité Diffusion mise en surbrillance après la notification de validation et avant l’activité Attente](assets/local_validation_intro_6.png)

1. Quelques jours plus tard, la seconde activité de type **[!UICONTROL Validation en local]** envoie un email de notification à chaque responsable local lui indiquant les actions effectuées par ses contacts (clics, ouvertures, etc.).

## Étape 1 : créer le modèle de répartition de données {#step-1--creating-the-data-distribution-template-}

Le modèle de répartition de données permet de limiter la population issue du ciblage selon un groupement de données, tout en permettant d&#39;affecter chaque valeur à un responsable local. Dans cet exemple, nous avons défini le champ **[!UICONTROL Domaine de l’adresse e-mail]** comme champ de répartition et affecté un domaine à chaque responsable local

Pour plus d’informations sur la création d’un modèle de distribution de données, voir [Limiter le nombre d&#39;enregistrements des sous-ensembles par répartition de données](split.md#limit-the-number-of-subset-records-per-data-distribution).

1. Pour créer le modèle de répartition de données, positionnez-vous sur le noeud **[!UICONTROL Ressources > Gestion de campagne > Répartition de données]**, et cliquez sur le bouton **[!UICONTROL Nouveau]**.

   ![Arborescence de l&#39;Explorateur sous Ressources > Gestion de campagne > Répartition de données avec le bouton Nouveau en surbrillance](assets/local_validation_data_distribution_1.png)

1. Sélectionnez l&#39;onglet **[!UICONTROL Général]**.

   ![Onglet Général de la distribution de données avec libellé, dimension de ciblage, champ et type de distribution et stockage des validations](assets/local_validation_data_distribution_2.png)

1. Renseignez le **[!UICONTROL Libellé]** et le **[!UICONTROL Contexte de répartition]**. Dans notre exemple, nous avons sélectionné le schéma de ciblage **[!UICONTROL Destinataire]** et le champ **[!UICONTROL Domaine de l&#39;email]** comme champ de répartition. La liste de destinataires sera répartie par domaine.
1. Dans le champ **[!UICONTROL Type de répartition]**, sélectionnez la manière dont sera exprimée la valeur de limitation de la cible dans l&#39;onglet **[!UICONTROL Distribution]**. Ici, nous avons choisi **[!UICONTROL Pourcentage]**.
1. Dans le champ **[!UICONTROL Stockage des validations]**, renseignez le schéma de stockage des validations correspondant au schéma de ciblage utilisé. Ici, nous allons utiliser le schéma de stockage par défaut : **[!UICONTROL Validation en local des destinataire]**.
1. Cliquez ensuite sur le lien **[!UICONTROL Paramètres avancés]**.

   ![Paramètres avancés : validation des messages ciblés, libellé de la diffusion, champ Regroupement et modification des messages ciblés](assets/local_validation_data_distribution_3.png)

1. Laissez cochée l&#39;option **[!UICONTROL Approuver les messages ciblés]** afin que tous les destinataires soient pré-sélectionnés dans la liste de destinataires à valider.
1. Dans le champ **[!UICONTROL Libellé de la diffusion]**, nous avons laissé l’expression par défaut (compute string de la diffusion). Le libellé standard de la diffusion sera utilisé dans la notification de commentaire.
1. Dans le champ **[!UICONTROL Champ de groupement]**, nous avons choisi le champ **[!UICONTROL Genre]** comme champ de regroupement pour l&#39;affichage des destinataires dans les notifications de validation et de retour.
1. Dans la section **[!UICONTROL Édition des messages ciblés]**, nous avons sélectionné l’application web **[!UICONTROL Édition des destinataires]** et le paramètre **[!UICONTROL recipientId]**. Dans les notifications de validation et de retour, les personnes destinataires seront cliquables et pointeront vers l’URL de l’application web. Le paramètre additionnel de l&#39;url sera **[!UICONTROL recipientId]**.
1. Cliquez ensuite sur l’onglet **[!UICONTROL Distribution]**. Pour chaque domaine, renseignez les champs suivants :

   ![Onglet Répartition répertoriant chaque domaine avec son pourcentage, son libellé et le groupe ou l&#39;opérateur qui lui est affecté](assets/local_validation_data_distribution_4.png)

   * **[!UICONTROL Valeur]** : saisissez la valeur du nom de domaine.
   * **[!UICONTROL Pourcentage / Fixe]** : pour chaque domaine, saisissez le nombre maximum de personnes destinataires auxquelles vous souhaitez envoyer la diffusion. Dans notre exemple, nous souhaitons limiter la diffusion à 10 % par domaine.
   * **[!UICONTROL Libellé]** : saisissez le libellé du domaine qui apparaîtra dans les notifications de validation et de retour.
   * **[!UICONTROL Groupe ou opérateur]** : sélectionnez l&#39;opérateur ou le groupe d&#39;opérateurs affecté au domaine.

     >[!CAUTION]
     >
     >Vérifiez que les opérateurs disposent des droits adéquats.

## Étape 2 : créer le workflow de ciblage {#step-2--creating-the-targeting-workflow}

Pour réaliser ce cas d&#39;utilisation, nous avons créé le workflow de ciblage suivant :

![Workflow de ciblage : deux requêtes, intersection, partage, notification de validation, diffusion, attente, notification de retour, fin](assets/local_validation_workflow.png)

Les activités suivantes ont été ajoutées :

* deux activités **[!UICONTROL Requête]**,
* une activité **[!UICONTROL Intersection]**,
* une activité **[!UICONTROL Partage]**,
* une activité **[!UICONTROL Validation en local]**,
* une activité **[!UICONTROL Diffusion]**,
* une activité **[!UICONTROL Attente]**,
* une seconde activité **[!UICONTROL Validation en local]**,
* une activité **[!UICONTROL Fin]**.

### Requêtes, Intersection et Partage {#queries--intersection-and-split}

Le ciblage en amont est composé de deux requêtes, une intersection et un partage. La population issue du ciblage peut être limitée à l&#39;aide de l&#39;activité **[!UICONTROL Partage]** utilisant un modèle de répartition de données.

Pour plus d’informations sur la configuration d’une activité de partage, voir [Partage](split.md). La création d’un modèle de distribution de données est détaillée dans [Limiter le nombre d&#39;enregistrements des sous-ensembles par répartition de données](split.md#limit-the-number-of-subset-records-per-data-distribution).

Si vous ne souhaitez pas limiter la population issue de la requête, il n&#39;est pas nécessaire d&#39;utiliser les activités **[!UICONTROL Requête]**, **[!UICONTROL Intersection]** et **[!UICONTROL Partage]**. Dans ce cas, renseignez le modèle de répartition de données dans la première activité de type **[!UICONTROL Validation en local]**.

1. Dans la section **[!UICONTROL Limitation du nombre d&#39;enregistrements]**, sélectionnez l&#39;option **[!UICONTROL Limiter les enregistrements sélectionnés]** et cliquez sur le lien **[!UICONTROL Editer]**.

   ![Onglet Fractionner les sous-ensembles avec l&#39;option Limiter les enregistrements sélectionnés sélectionnée et le lien Modifier dans la limitation du nombre d&#39;enregistrements](assets/local_validation_split_1.png)

1. Sélectionnez l&#39;option **[!UICONTROL Conserver les premiers suite à un tri]** et cliquez sur le bouton **[!UICONTROL Suivant]**.

   ![Type d&#39;étape de limitation avec Conserver les premiers enregistrements sélectionnés après tri](assets/local_validation_split_1bis.png)

1. Dans la section **[!UICONTROL Colonnes de tri]**, ajoutez le champ sur lequel le tri est effectué. Dans notre exemple, nous avons choisi le champ **[!UICONTROL Email]**. Cliquez sur **[!UICONTROL Suivant]**.

   ![Étape de tri avec la colonne E-mail ajoutée dans Colonnes de tri et le bouton Suivant](assets/local_validation_split_2.png)

1. Sélectionnez l’option **[!UICONTROL Par répartition de données]**, puis sélectionnez le modèle de distribution créé précédemment (voir [Etape 1 : création du modèle de répartition de données](#step-1--creating-the-data-distribution-template-)) et cliquez sur **[!UICONTROL Terminer]**.

   ![Étape des limites avec l’option Par répartition de données sélectionnée et le modèle Distribution appliquée aux destinataires sélectionné](assets/local_validation_split_3.png)

Dans le modèle de répartition, nous avons choisi de limiter la population à 10% par valeur de groupement, ce qui correspond bien aux valeurs affichés dans le workflow (340 en entrée et 34 en sortie).

![Liste de distribution de données à 10 % par domaine, ce qui limite la sortie de partage de 3 332 à 333 destinataires dans le workflow](assets/local_validation_intro_1.png)

### Notification de validation {#approval-notification}

L&#39;activité **[!UICONTROL Validation en local]** permet d&#39;envoyer une notification à chaque responsable local.

Pour plus d’informations sur le paramétrage de l’activité **[!UICONTROL Validation en local]**, voir la section [Validation en local](local-approval.md).

![Activité Validation en local définie sur Notification de validation de la cible, spécifiée dans la transition, avec un délai 3d et un rappel](assets/local_validation_workflow_2.png)

Les champs à renseigner sont les suivants :

1. Dans la section **[!UICONTROL Action à effectuer]**, sélectionnez l&#39;option **[!UICONTROL Notification pour la validation de la cible]**.
1. Dans la section **[!UICONTROL Contexte de répartition]**, sélectionnez l&#39;option **[!UICONTROL Spécifié par la transition]**.

   Si vous ne souhaitez pas limiter la population ciblée, sélectionnez ici l&#39;option **[!UICONTROL Explicite]** et renseignez le modèle de répartition créé précédemment dans le champ **[!UICONTROL Répartition des données]**.

1. Dans la section **[!UICONTROL Notification]**, sélectionnez le modèle de diffusion ainsi que l&#39;objet qui seront utilisés pour l&#39;e-mail de notification. Dans notre exemple, nous avons choisi le modèle par défaut : **[!UICONTROL Notification de validatione locale]**.
1. Dans la section **[!UICONTROL Planning de validation]**, nous avons conservé la date limite de validation par défaut (3 jours) et ajouté un rappel. La diffusion partira 3 jours après le début de la validation. Une fois la date limite d’approbation atteinte, les personnes destinataires qui n’ont pas été approuvées ne sont pas prises en compte par le ciblage.

Un e-mail de notification est envoyé par l&#39;activité **[!UICONTROL Validation en local]** aux superviseurs locaux.

### Attente {#wait}

L&#39;activité d&#39;attente permet de retarder le démarrage de la seconde activité de validation en local qui enverra la notification de retour de diffusion. Dans le champ **[!UICONTROL Durée]**, nous avons saisi la valeur **[!UICONTROL 5j]** (5 jours). Les actions effectuées par les destinataires au cours des 5 jours suivant l&#39;envoi de la diffusion seront prises en compte pour la notification de retour.

![Activité d&#39;attente avec le champ Durée défini sur 5j](assets/local_validation_workflow_3.png)

### Notification de retour {#feedback-notification}

La seconde activité **[!UICONTROL Validation en local]** permet d&#39;envoyer une notification de retour de diffusion à chaque responsable local.

![Activité Validation en local définie sur Rapport de retour de diffusion avec la diffusion spécifiée dans la transition](assets/local_validation_workflow_4.png)

Les champs à renseigner sont les suivants.

1. Dans la section **[!UICONTROL Action à effectuer]**, sélectionnez l&#39;option **[!UICONTROL Rapport de retour de diffusion]**.
1. Dans la section **[!UICONTROL Diffusion]**, sélectionnez l&#39;option **[!UICONTROL Spécifiée par la transition]**.
1. Dans la section **[!UICONTROL Notification]**, sélectionnez le modèle de diffusion ainsi que l&#39;objet qui seront utilisés pour l&#39;email de notification.

Une fois le délai défini dans l&#39;activité d&#39;attente passé, la seconde activité de type **[!UICONTROL Validation en local]** envoie à chaque responsable local l&#39;email de notification suivant :

![Page web de validation locale avec une liste de commentaires de diffusion des destinataires par genre et leur statut : envoyé, ouvert, sur lequel l&#39;utilisateur a cliqué](assets/local_validation_intro_3.png)

### Tracking des validations par l&#39;administrateur {#approval-tracking-by-the-administrator}

À chaque démarrage de l’activité de validation locale, une tâche de validation est créée. L’administrateur ou l’administratrice peut contrôler chacune de ces tâches de validation.

Dans le workflow de ciblage de votre opération, cliquez sur l&#39;onglet **[!UICONTROL Tâches de validation en local]**.

![Onglet Tâches de validation en local du workflow de la campagne répertoriant la tâche, la date limite de validation, le workflow et la campagne](assets/local_validation_admin_1.png)

Vous pouvez également accéder à la liste des tâches de validation en local à partir de l&#39;onglet **[!UICONTROL Tâches de validation]** du modèle de répartition de données.

![Onglet Tâches de validation du modèle de répartition de données répertoriant la tâche de validation en local et ses messages ciblés](assets/local_validation_admin_2.png)

Sélectionnez la tâche que vous souhaitez surveiller et cliquez sur le bouton **[!UICONTROL Détail]**. L&#39;onglet **[!UICONTROL Général]** de la tâche de validation en local vous permet de visualiser les informations générales de la tâche. Vous avez également la possibilité de modifier, si besoin, la limite de validation ainsi que la date de rappel.

![Onglet Général de la tâche de validation en local avec le libellé, l&#39;identifiant, la distribution, le workflow, la campagne, la validation et les dates de rappel](assets/local_validation_admin_3.png)

Cet onglet affiche les informations suivantes :

* le libellé de la tâche ainsi que son identifiant
* le modèle de répartition utilisé
* le nombre de messages ciblés
* le workflow et l&#39;opération liés
* le planning de la tâche.

L&#39;onglet **[!UICONTROL Distribution]** de la tâche vous permet de visualiser les logs de validation, leur statut, le nombre de messages ciblés, la date de validation et l&#39;opérateur qui a validé.

![Onglet Répartition de la tâche répertoriant les logs de validation locaux avec le statut, les messages ciblés, la date de validation et l&#39;approbateur](assets/local_validation_admin_4.png)

Sélectionnez un log de validation et cliquez sur le bouton **[!UICONTROL Détail]** pour afficher ses détails. L&#39;onglet **[!UICONTROL Général]** du log de validation en local vous permet de visualiser les informations générales du log. Vous avez également la possibilité de modifier le statut de la validation.

![Onglet Général du journal des validations avec la tâche de validation, le statut, l&#39;approbateur, la date de validation et les messages ciblés et validés](assets/local_validation_admin_5.png)

Cet onglet affiche les informations suivantes :

* la tâche de validation liée
* le statut de la validation (**[!UICONTROL Validé]** ou **[!UICONTROL En attente]**)
* le modèle de répartition utilisé
* le responsable local qui a validé et la date de validation
* le nombre de messages ciblés et validés.

L’onglet **[!UICONTROL Ciblés]** du log de validation affiche la liste des personnes destinataires ciblées et leur statut de validation. Vous pouvez modifier ce statut si nécessaire.

![Onglet Ciblé du journal d&#39;approbation répertoriant les destinataires ciblés avec une case à cocher modifiable Approbation Oui ou Non](assets/local_validation_admin_6.png)
