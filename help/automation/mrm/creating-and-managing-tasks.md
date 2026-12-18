---
product: campaign
title: Créer et gérer les tâches
description: Créer et gérer les tâches
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 730d1712-53a6-4bf7-9aac-523b06bd0d0a
TQID: 'https://experienceleague.adobe.com/LggpejZ5h1fYPh3efYx2f7x3DEhqVlvPndjgNkNUUCs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '4770'
ht-degree: 81%
---
# Création et gestion de tâches{#creating-and-managing-tasks}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des tâches, affecter des participants et des validants, et utiliser les différents types de tâches afin de répartir la mise en œuvre des programmes et des campagnes en tâches affectées à des opérateurs ou des fournisseurs de services externes.

>[!ENDSHADEBOX]

Adobe Campaign vous permet de créer des tâches et de gérer leur cycle de vie complet directement dans l’application. La mise en œuvre des programmes et des campagnes peut être découpée en tâches qui sont assignées à des opérateurs et opératrices Adobe Campaign ou à des prestataires externes. Ce mode de fonctionnement permet de créer un environnement de collaboration ouvert incluant tous les participantes et participants au programme et les participantes et participants externes.

Les tâches peuvent être créées, visualisées et surveillées au niveau de liste des tâches et du tableau de bord d’une campagne. Elles peuvent également être visualisées et suivies au niveau des plannings du plan marketing, des programmes et des campagnes.

Les tâches sont attachées à des campagnes et peuvent avoir des dépendances, c’est-à-dire des tâches associées. Chaque tâche a un statut, une priorité, une charge estimée et des coûts associés.

Toutes les tâches sont regroupées dans une liste accessible à partir de l&#39;onglet **Campagnes**. Pour plus d&#39;informations, consultez la section [Accéder aux tâches](#accessing-tasks).

Elles peuvent être affichées dans le planning du programme auquel elles appartiennent.

![Chronologie du calendrier de campagne présentant la campagne d&#39;hiver et la campagne marketing avec la tâche 1, la tâche 2 et la tâche 3.](assets/campaign-calendar.png)

## Accéder aux tâches {#accessing-tasks}

### Afficher les tâches {#displaying-tasks}

Les tâches sont affichées dans la liste des tâches accessible à partir de l&#39;onglet **[!UICONTROL Campagnes]**.

![Liste des tâches sous Campagnes avec bouton Créer, filtres et trois tâches indiquant le statut et la progression.](assets/campaign-task-dashboard.png)

Vous pouvez visualiser toutes les tâches de l’opérateur ou de l’opératrice courant(e).

Pour plus d&#39;informations, voir les sections [Etat d&#39;exécution d&#39;une tâche](#execution-status-of-a-task) et [Etat d&#39;avancement d&#39;une tâche](#progress-status-of-a-task).

### Filtrer les tâches {#filtering-tasks}

Cette vue filtre automatiquement toutes les tâches afin de n’afficher que les **tâches de l’opérateur ou de l’opératrice courant(e)**. Vous pouvez également filtrer les tâches à partir des champs de la section supérieure de la fenêtre.

### Modifier les tâches {#editing-tasks}

Cliquez sur une tâche pour la modifier.

![Fenêtre de résumé de la tâche 3 affichant le statut, la priorité, le planning, la personne désignée et la campagne, avec un bouton Annuler.](assets/edit-a-task.png)

## Créer une nouvelle tâche {#creating-a-new-task}

Pour créer une tâche, procédez comme suit :

1. Accédez au lien **[!UICONTROL Tâches]** dans l’onglet **[!UICONTROL Campagnes]** et cliquez sur **[!UICONTROL Créer]**.

   ![Liste de tâches avec une flèche pointant vers le bouton Créer utilisé pour ajouter une nouvelle tâche.](assets/create-a-task-from-dashboard.png)

1. Saisissez le nom de la tâche, puis sélectionnez la campagne à laquelle elle est rattachée.
1. Définissez les dates de début et de fin.
1. Cliquez sur **[!UICONTROL Enregistrer]** pour créer la tâche.

   ![Nouveau formulaire de tâche avec modèle, libellé, personne désignée, campagne, dates de début et de fin, charge de travail et description, plus Enregistrer.](assets/new-task-edit.png)

Vous pouvez également créer une tâche à partir du tableau de bord d&#39;une opération : dans ce cas, elle est automatiquement associée à l&#39;opération à partir de laquelle elle a été créée.

![Tableau de bord de la campagne avec une flèche pointant vers le lien Ajouter une tâche au-dessus de la liste des tâches de la campagne.](assets/add-a-task-in-a-campaign.png)

Une fois créée, la tâche est ajoutée au planning et au tableau de bord de la campagne, ainsi qu’à la liste des tâches. Pour modifier une tâche, cliquez sur son nom dans la liste des tâches ou sélectionnez-la dans le planning ou le tableau de bord de la campagne, puis cliquez sur le bouton **[!UICONTROL Ouvrir]**.

Une fois créée, vous pouvez configurer la tâche en définissant les paramètres suivants :

* Le ou la responsable et les participant(e)s. [En savoir plus](#manager-and-participants)
* Le planning de création. [En savoir plus](#execution-schedule)
* Les coûts engagés. [En savoir plus](#expenses-and-revenues)

Vous pouvez également ajouter des [validant(e)s](#reviewers) et des [documents de référence](#documents-referenced).

Le cycle de vie d&#39;une tâche est présenté dans la section [Cycle de vie](#life-cycle).

### Responsable et intervenants {#manager-and-participants}

Par défaut, la tâche est assignée à l’opérateur ou à l’opératrice qui l’a créée. Une notification est envoyée à l’opérateur ou l’opératrice lorsque la tâche nécessite une action.

Vous pouvez sélectionner un autre opérateur ou une autre opératrice dans la liste déroulante **[!UICONTROL Affecté à]**.

![L’onglet Général de la tâche avec la liste déroulante Affecté à ouverte pour sélectionner un autre opérateur.](assets/task-assigned-to.png)

>[!NOTE]
>
>La gestion des opérateurs et des opératrices est présentée dans la section [Prise en main des autorisations dans Campaign v8](../../v8/start/gs-permissions.md).
>
>L’opérateur ou l’opératrice responsable de la tâche est la seule personne habilitée à clore la tâche.

Vous pouvez ajouter d’autres opérateurs et opératrices qui s’attelleront à la réalisation de la tâche. Ces personnes ne sont pas autorisées à clôturer la tâche ; ils peuvent seulement approuver la tâche qui leur est assignée.

Pour ajouter des opérateurs et des opératrices à la tâche, procédez comme suit :

1. Cliquez sur l’icône **[!UICONTROL Ressources]** dans la barre d’outils de la tâche.

   ![Onglet Général de la tâche avec une flèche pointant vers l&#39;icône Ressources dans la barre d&#39;outils.](assets/add-task-resources.png)

1. Cliquez sur **[!UICONTROL Ajouter]** et sélectionnez les opérateurs et opératrices concernés.
1. Saisissez le taux d’utilisation. Celui-ci représente la charge de travail affectée à l’opérateur ou à ’opératrice pendant la durée d’exécution de la tâche. Ce taux est donné à titre indicatif et est exprimé en pourcentage.

   ![Fenêtre Ressources répertoriant les opérateurs avec le taux d&#39;utilisation, la charge planifiée et la charge réalisée.](assets/define-operator-task-workload.png)

   Par exemple, pour une tâche dont le planning de réalisation est fixé à 10 jours, un opérateur pour lequel le taux d’utilisation est de 50 % sera mobilisé pour la moitié de son temps de travail sur la réalisation de cette tâche, pendant les 10 jours prévus.

   Pour chaque opérateur ou opératrice, vous pouvez renseigner une charge de travail planifiée et une charge de travail réelle. Ces durées sont également fournies à titre d’information uniquement.

1. Vous pouvez configurer un rappel à partir du lien **[!UICONTROL Ajouter un rappel...]**. Une notification par e-mail sera envoyée à tous les opérateurs et opératrices impliqués dans la tâche avant sa date de fin.

   ![Fenêtre de ressources avec la liste Rappels et une liste déroulante Offrir le délai à partir de la date limite d&#39;approbation ou de la date donnée.](assets/task-op-add-a-reminder.png)

1. Vous pouvez également envoyer une notification avant le début de la tâche. Pour configurer ce paramètre, sélectionnez la date dans le champ **[!UICONTROL Notification initiale]**.
1. Lorsque la date de fin est atteinte et que la tâche n’est pas fermée, une notification peut être envoyée à la personne désignée ou au groupe de personnes désignées sélectionné dans la liste déroulante **[!UICONTROL Assignation]**.


Le tableau de bord de l&#39;opérateur permet de consulter sa charge de travail, c&#39;est-à-dire les autres tâches.

![Tableau de bord de l&#39;opérateur avec la liste des tâches affectées à l&#39;opérateur affichant chaque tâche et son statut.](assets/operator-dashboard.png)

### Validation de la tâche {#reviewers}

En plus des participant(e)s, vous pouvez définir des opérateurs et opératrices qui examineront la tâche une fois qu’elle sera fermée.

Pour ce faire, cliquez sur l’option **[!UICONTROL Activer la validation de la tâche]** dans la section inférieure de la fenêtre **[!UICONTROL Ressources]**. Il peut s’agir d’un opérateur ou d’une opératrice individuel(le), d’un groupe d’opérateurs ou d’opératrices ou d’une liste d’opérateurs ou d’opératrices.

Pour désigner une liste d’opérateurs ou d’opératrices, cliquez sur le lien **[!UICONTROL Editer...]** situé à droite du champ désignant le premier validant ou la première validante et ajoutez autant d’opérateurs et d’opératrices supplémentaires que nécessaire, comme dans l’exemple ci-dessous :

![Fenêtre Ressources avec l’option Activer la validation de la tâche sélectionnée et la boîte de dialogue Modifier les validants répertoriant d’autres validants.](assets/enable-task-approval.png)

Vous pouvez définir un planning de validation pour la tâche dans la section inférieure de la fenêtre de configuration. Par défaut, les validant(e)s disposent de trois jours à partir de la date de soumission pour valider une tâche. Vous pouvez également ajouter un rappel qui sera automatiquement envoyé aux opérateurs et opératrices concernés avant la date limite de validation.

La personne responsable de la tâche peut se charger de la validation et ce même si d’autres opérateurs et opératrices ont été déjà été affectés à celle-ci. En l’absence de réviseur ou de réviseuse, les notifications seront adressées à la personne responsable de la tâche. Tous les autres opérateurs et opératrices Adobe Campaign disposant des droits d’**[!UICONTROL Administrateur ou administratrice]** sont également habilités à valider la tâche. Toutefois, ils ne reçoivent pas de notifications.

### Documents référencés {#documents-referenced}

Vous pouvez ajouter des [documents et des ressources marketing](managing-marketing-resources.md) à une tâche.

Procédez comme suit :

1. Ouvrez la tâche et cliquez sur l’icône **[!UICONTROL Documents]** dans la barre d’outils de la tâche.

   ![Onglet Général de la tâche avec une flèche pointant vers l&#39;icône Documents dans la barre d&#39;outils.](assets/add-documents-to-a-task.png)

1. Cliquez sur **[!UICONTROL Ajouter]** et sélectionnez le document à rattacher à votre tâche. Faites de même pour les ressources marketing.


Les documents référencés sont ajoutés aux notifications envoyées aux opérateurs impliqués dans la tâche. Ils sont également ajoutés dans le tableau de bord de la tâche.

![Tableau de bord de la tâche avec les documents référencés Brief.pdf et Central Agency.pdf mis en surbrillance dans la ligne Document(s).](assets/s_ncs_user_task_notification_documents.png)

### Planning d&#39;exécution {#execution-schedule}

La période de validité d’une tâche est indiquée dans les champs **[!UICONTROL Début]** et **[!UICONTROL Fin]**. La charge planifiée exprime la charge de travail à réaliser durant cette période. Elle est exprimée en jours ou en heures.

>[!NOTE]
>
>Le cycle de vie d&#39;une tâche est présenté dans la section [Cycle de vie](#life-cycle).

De plus, le champ **[!UICONTROL Charge réalisée]**, exprimé également en jours ou en heures, permet de mettre à jour manuellement l&#39;état d&#39;avancement de la charge de travail par rapport à la charge planifiée.

![Onglet Général de la tâche avec une flèche pointant vers le champ Progression (en %) défini sur 35.](assets/s_ncs_user_task_percentage_done_enter.png)

Le **[!UICONTROL Statut de la progression]** de la tâche, exprimé en pourcentage, est mis à jour automatiquement en fonction du travail réalisé par les différents opérateurs et opératrices impliqués. Il peut être saisi manuellement.

Cette information est visualisable dans le tableau de bord de la tâche.

![Tableau de bord de la tâche avec une flèche pointant vers la valeur de Progression de 35 %.](assets/s_ncs_user_task_percentage_done_from_dashboard.png)

Elle est également affichée dans celui de l&#39;opération.

![Liste des tâches de Campaign avec une flèche pointant vers la barre de progression de 35 % d&#39;une tâche.](assets/s_ncs_user_task_percentage_done_from_op.png)

Si la date de fin du planning d’exécution de la tâche est atteinte et que la tâche n’est pas terminée, la tâche sera **[!UICONTROL En retard]**. Un message d’avertissement s’affichera également pour alerter les opérateurs et opératrices.

Pour plus d&#39;informations, voir la section [Etat d&#39;avancement d&#39;une tâche](#progress-status-of-a-task).

### Dépenses et revenus {#expenses-and-revenues}

Vous pouvez définir les dépenses liées et les revenus prévisionnels pour chaque tâche. Ils seront calculés puis consolidés au niveau de la campagne à laquelle est rattachée la tâche.

Pour indiquer ces informations, cliquez sur l&#39;icône **[!UICONTROL Dépenses et revenus]** située dans la barre d&#39;outils de la tâche.

![Fenêtre Dépenses et revenus ouverte à partir de la barre d&#39;outils, affichant les frais, le niveau d&#39;engagement, les coûts et Ajouter un objectif.](assets/s_ncs_user_task_edit_costs.png)

Par défaut, le budget imputé est celui de la campagne à laquelle est rattachée la tâche. Il est affiché dans les détails de la tâche.

>[!NOTE]
>
>Pour plus d&#39;informations sur les dépenses et les budgets, consultez [Fournisseurs, stocks et budgets](../campaigns/providers-stocks-and-budgets.md).

Dans cette fenêtre, vous pouvez également définir les objectifs à atteindre. Les objectifs sont exprimés en termes de revenus prévisionnels pour la tâche.

### Prestataires {#service-providers}

Un prestataire externe peut être impliqué dans la gestion de la tâche.

Pour cela, modifiez les propriétés de la tâche et sélectionnez le prestataire concerné. Les postes de coûts associés au prestataire sont automatiquement listés dans la section centrale de la fenêtre.

Sélectionnez les postes de coûts afférents à l’exécution de la tâche. Pour cela, choisissez le type de coût et ajoutez éventuellement un montant à surcharger.

![Fenêtre Propriétés de la tâche avec le champ Prestataire et les postes de coûts répertoriés avec un montant à surcharger.](assets/s_ncs_user_task_edit_simple_costs_tab.png)

>[!NOTE]
>
>La méthode de gestion des budgets et des coûts est présentée dans la section [Maîtriser les coûts](controlling-costs.md).

Lorsqu&#39;un prestataire est sélectionné, il est affiché dans le tableau de bord de la tâche :

![Tableau de bord de la tâche avec une flèche pointant vers la ligne Fournisseur de services affichant le service sélectionné.](assets/s_ncs_user_task_supplier_view.png)

### Tâches en retard {#late-tasks}

Une tâche est en retard si elle a atteint sa date de fin alors qu’elle n’a pas le statut **[!UICONTROL Terminé]**. Par défaut, personne n’est alerté lorsqu’une tâche est en retard. Vous pouvez configurer la diffusion d’un e-mail de notification : tous les opérateurs et opératrices peuvent recevoir une notification, même s’ils ne sont pas impliqués dans la tâche.

Dans la boîte **[!UICONTROL Ressources]**, choisissez l’opérateur ou l’opératrice dans le champ **[!UICONTROL Affectation]**. Pour avertir plusieurs personnes, sélectionnez un groupe d’opérateurs et d’opératrices.

![Fenêtre Ressources avec le champ Cessionnaire mis en surbrillance sous Notification en cas de dépassement de la date de fin de la tâche.](assets/mrm_task_alert_if_late.png)

### Notifications initiales {#initial-notifications}

Lorsque vous créez ou modifiez une tâche dont la date de début se situe dans le futur, Adobe Campaign vous propose d&#39;envoyer un email au responsable de la tâche pour lui signaler le début de celle-ci.

![Invite demandant s&#39;il faut envoyer une notification initiale pour la tâche planifiée, avec les boutons Oui et Non.](assets/mrm_task_first_notif.png)

Cependant, si la tâche que vous êtes en train de créer est éloignée dans le temps, il peut être préférable de programmer l’envoi de l’e-mail de notification un peu avant le début de la tâche. Par exemple, si la tâche ne commence que dans un mois, vous pouvez faire en sorte que la personne responsable de la tâche reçoive une notification une semaine avant le début de celle-ci.

Pour programmer une notification, dans la boîte **[!UICONTROL Ressources]**, utilisez le champ **[!UICONTROL Notification initiale]**.

![Fenêtre Ressources avec le champ Notification initiale mis en surbrillance sous la section Date de début de la tâche.](assets/mrm_task_alert_before.png)

* Pour les tâches dans les opérations, choisissez une date et une heure précises.
* Pour les tâches dans les modèles d’opération, le moment de la notification est exprimé en temps restant avant le début de la tâche (par exemple, si vous entrez 2j dans le champ **[!UICONTROL Notification initiale]**, l’e-mail sera envoyé 2 jours avant la date début de la tâche).

Si vous avez programmé une notification, lorsque vous enregistrez la tâche, Adobe Campaign vous proposera quand même d’envoyer une notification immédiatement. Vous pouvez décider de l’envoyer, mais cela ne remplacera pas la notification planifiée.

### Tâche liée à un programme {#task-linked-to-a-program}

Vous pouvez créer des tâches directement au niveau d’un programme pour gérer les actions qui relèvent de l’organisation globale de celui-ci et non d’une campagne particulière (par exemple, une réunion pour discuter du thème des prochaines campagnes au sein du programme). La tâche apparaîtra dans le planning du programme.

Pour créer une tâche directement rattachée à un programme :

1. Ouvrez le planning du programme : depuis la page d’accueil, rendez-vous sur **[!UICONTROL Campagnes > Navigation > Autres choix > Programmes]**. Le planning global des programmes s’ouvre dans la section droite de la fenêtre.
1. Dans le planning, cliquez sur le programme désiré : une fenêtre décrivant le programme apparaît.
1. Dans cette fenêtre, cliquez sur **[!UICONTROL Ouvrir]**. Le planning du programme s’ouvre.
1. Cliquez sur le bouton **[!UICONTROL Ajouter]** au-dessus du planning à droite, puis cliquez sur **[!UICONTROL Ajouter une tâche]**.

![Planning du programme avec le menu Ajouter ouvert et l&#39;option Ajouter une tâche sélectionnée.](assets/mrm_task_create_from_prg.png)

### Disponibilité des opérateurs {#operator-availability}

Dans le tableau de bord de la tâche, une icône en regard du nom de l’opérateur indique qu’il est déjà en train de travailler sur une autre tâche ou un autre événement pendant la période couverte par la tâche. La tâche dont l’opérateur est responsable ou à laquelle il participe apparaît dans le champ **[!UICONTROL Affecté à]** ou dans la zone **[!UICONTROL Ressources]** de la tâche.

![Tableau de bord de la tâche avec une flèche pointant vers l&#39;opérateur dans la ligne Affecté à.](assets/mrm_task_alert_operator_busy.png)

### Tâche dans un workflow {#task-in-a-workflow}

Utiliser un élément **[!UICONTROL Tâche]** dans un workflow d&#39;opération permet de définir deux scénarios en fonction de si la tâche est validée ou non.

![Workflow où une activité de tâche entraîne une diffusion Courrier si elle est terminée ou une attente et retour si elle est incomplète.](assets/mrm_task_in_workflow.png)

Dans les workflows d&#39;opération, l&#39;activité **[!UICONTROL Tâche]** se trouve dans l&#39;onglet **[!UICONTROL Ordonnancement]**.

## Types de tâches {#types-of-task}

Lorsque vous créez des tâches depuis une campagne, vous pouvez créer des tâches spécifiques. Le type de tâche est défini dans le modèle sélectionné.

![Liste de modèles de tâches avec contrôle, regroupement, création de ressources marketing, notification et modèles de tâches standard.](assets/s_ncs_user_task_select_template.png)

Les tâches suivantes peuvent être planifiées :

* [Tâche de contrôle](#control-tasks),
* [Tâche de groupement](#grouping-task),
* [Tâche de groupement](#grouping-task),
* [Tâche de notification](#notification-task).

>[!NOTE]
>
>Les tâches de type **[!UICONTROL Tâche de contrôle]** et **[!UICONTROL Tâche de groupement]** ne peuvent être créées **que** depuis le tableau de bord de l&#39;opération.\
>Elles sont affichées dans la vue d&#39;ensemble des tâches de l&#39;opérateur auquel elles sont assignées. Voir [Accéder aux tâches](#accessing-tasks).

### Tâche de contrôle {#control-tasks}

Une tâche de type **[!UICONTROL Tâche de contrôle]** est attachée à la validation d&#39;une diffusion : validation du ciblage, du contenu, du fichier d&#39;extraction, du budget ou du BAT.

![Contrôlez le formulaire de tâche avec la liste Type d&#39;approbation indiquant la validation de la cible, du contenu, du budget, du fichier d&#39;extraction et du BAT.](assets/s_ncs_user_task_new_control.png)

Une fois créée, la tâche est ajoutée dans le tableau de bord de l&#39;opération.

![Tableau de bord de Campaign avec une flèche pointant vers la nouvelle tâche de contrôle dans la liste Tâches, avec Ouvrir, Approuver et Rejeter.](assets/s_ncs_user_task_edit_from_board.png)

Vous pouvez alors l&#39;éditer et en préciser les paramètres.

### Tâche de création de ressource marketing {#marketing-resource-creation-task}

Une tâche de création de ressource marketing peut être utilisée pour gérer la création et la publication d’une ressource marketing. Si vous gérez une ressource par le biais d’une tâche et non uniquement de la ressource elle-même, vous pouvez effectuer les opérations suivantes :

* Piloter le processus de création de la ressource à partir d&#39;une opération.
* Visualiser le processus de création de la ressource dans un planning.
* Maîtriser le planning de création de la ressource (rappels, notifications).
* Comptabiliser et contrôler les coûts liés à l&#39;élaboration de la ressource.
* Valider et publier la ressource via la tâche (si l&#39;option correspondante est activée).

#### Interaction entre la tâche et sa ressource associée {#interaction-between-the-task-and-its-linked-resource}

La tâche de création d’une ressource marketing interagit avec la ressource qui lui est associée. Ainsi :

* Le planning d&#39;élaboration de la ressource et les coûts liés à celle-ci sont gérés via la tâche.
* Les opérateurs peuvent travailler normalement sur la ressource (télécharger le fichier vers ou depuis le serveur, verrouiller et déverrouiller la ressource) : cela n&#39;a pas d&#39;incidence sur la tâche.
* L’approbation et la publication de la ressource peuvent être réalisées par le biais de la tâche : si l’option **[!UICONTROL Publier la ressource marketing]** est activée, la ressource est approuvée et publiée automatiquement lorsque la tâche est terminée. Si l’option n’est pas activée, il n’y a pas d’interaction entre la tâche et la ressource : une action effectuée dans l’une n’aura aucun effet sur l’autre.

  Vous pouvez utiliser une série de tâches liées pour définir un cycle de validation complet. Cochez l’option **[!UICONTROL Publier la ressource marketing]** uniquement pour la dernière tâche : toutes les tâches doivent être terminées avant la publication de la ressource. De plus, lorsque vous créez une tâche de ressource marketing enfant, la ressource est automatiquement sélectionnée dans la tâche enfant.

  * **Via la ressource** : si vous soumettez la ressource à validation ou la validez, ces actions n&#39;auront aucun effet sur la tâche.
  * **Via la tâche** : si l’option **[!UICONTROL Publier la ressource marketing]** est cochée dans la tâche, la ressource est approuvée et publiée automatiquement lorsque la tâche est terminée (voir ci-dessus). Si l’option n’est pas cochée, il n’y a pas d’interaction entre la tâche et la ressource :une action effectuée dans l’une n’aura aucun effet sur l’autre.

#### Paramétrer une tâche de création de ressource marketing {#configuring-a-marketing-resource-creation-task}

La personne qui vérifie la tâche n’est pas nécessairement la même personne que celle qui vérifie le contenu défini dans la ressource. Cependant, si l’option **[!UICONTROL Publier la ressource marketing]** est cochée (voir ci-dessous), la personne chargée de la révision de la tâche est autorisée à valider le contenu de la ressource, puisque terminer la tâche valide automatiquement la ressource (ou, si aucune personne n’est définie pour réviser la tâche, la personne responsable de la tâche).

![Tâche de création de ressource marketing avec le champ Ressource marketing et Publier la ressource marketing sélectionnée.](assets/mrm_task_asset_creation.png)

Dans le champ **[!UICONTROL Ressource marketing]**, définissez la ressource que vous voulez gérer via cette tâche. Vous pouvez ainsi :

* Sélectionner une ressource existante : la liste déroulante propose toutes les ressources dont le statut est **[!UICONTROL En édition]**.
* Créer une ressource : cliquez sur l&#39;icône **[!UICONTROL Choisir le lien]**, puis sur l&#39;icône **[!UICONTROL Créer]**.

L&#39;option **[!UICONTROL Publier la ressource marketing]** permet d&#39;automatiser la publication d&#39;une ressource : lorsque la tâche est **[!UICONTROL Terminée]**, l&#39;état de la ressource passe automatiquement à **[!UICONTROL Publiée]**, même si elle n&#39;avait pas été soumise à validation ni validée,y compris si le validant qui termine la tâche n&#39;est pas le validant de contenu défini dans la ressource.

Le bouton **[!UICONTROL Publier la ressource]** est rendu disponible et le réviseur de la publication de la ressource reçoit une notification par e-mail pour l’informer qu’elle est prête à être publiée. Sous l’onglet **[!UICONTROL Modifier > Tracking]**, les options de révision et de publication par le réviseur de la tâche deviennent visibles. Si un workflow de post-traitement des ressources a été défini, il est exécuté maintenant.

![Onglet Audit des ressources marketing affichant le journal des approbations et des publications avec les entrées d&#39;approbation et de publication.](assets/mrm_resource_audit_tab.png)

### Tâche de groupement {#grouping-task}

La tâche de type **[!UICONTROL Tâche de groupement]** permet de regrouper plusieurs tâches et de synchroniser la gestion de leur état d&#39;avancement et de leur validation.

Les tâches de groupement n&#39;ont ni dépenses ni ressources associées.

Toutes les tâches regroupées dans une tâche de groupement sont visibles dans le tableau de bord de celle-ci. Cela vous permet de filtrer la liste des tâches afin de n’afficher que les tâches qui vous intéressent.

Les tâches de groupement comprennent un lien permettant de créer rapidement une tâche groupée.

Pour créer une tâche groupée à partir d&#39;une tâche de groupement, dans le tableau de bord de l&#39;opération, cliquez sur le nom de la tâche de groupement pour afficher sa description, puis cliquez sur **[!UICONTROL Ajouter une tâche]**.

![Tableau de bord de Campaign avec la tâche de regroupement développée et une flèche pointant vers le lien Ajouter une tâche.](assets/mrm_task_grouped_create.png)

Cependant, si vous avez déjà créé une tâche que vous voulez rattacher à une tâche de groupement, vous pouvez toujours le faire via le champ **[!UICONTROL Regroupé à]** de la boîte **[!UICONTROL Propriétés]** de la tâche à grouper.

![Fenêtre Propriétés de la tâche avec le champ Lié à défini sur une autre tâche sous Définir les liens entre les tâches.](assets/s_ncs_user_task_group_with.png)

### Tâche de notification {#notification-task}

Les tâches de notification vous permettent de planifier les diffusions par e-mail (à un opérateur ou une opératrice, un groupe d’opérateurs et d’opératrices, un prestataire, etc.). Vous pouvez ainsi planifier des rappels, par exemple pour informer une personne qu’une campagne se termine bientôt, ou pour envoyer des documents avant le début d’une campagne afin que les opérateurs et opératrices puissent la préparer. Cela signifie que vous pouvez suivre vos communications au sein de votre campagne ou programme et mieux identifier les actions réalisées.

#### Cycle de vie {#life-cycle}

Les tâches de notification ne nécessitent pas de validation. Leur cycle de vie est donc plus simple que celui d’une tâche standard :

![Cycle de vie de la tâche de notification : planifiée jusqu&#39;à la date de début de l&#39;envoi de l&#39;e-mail, en cours, puis terminée à la date de fin.](assets/mrm_task_notif_lifecycle.png)

Une tâche de notification peut avoir les états suivants :

* **[!UICONTROL Planifiée]** tant que l&#39;email n&#39;a pas été envoyé
* **[!UICONTROL En cours]** une fois que l&#39;email a été envoyé mais la date de fin n&#39;est pas atteinte
* **[!UICONTROL Terminée]** une fois que la date de fin est atteinte.

#### Configuration {#configuration}

![Formulaire de tâche de notification avec modèle, libellé, date d&#39;affectation, date de début et de fin et description de la tâche.](assets/mrm_task_notif_dashboard.png)

Lors de sa création, les éléments suivants doivent être renseignés dans la tâche :

* **[!UICONTROL Affecté à]** : l&#39;opérateur ou le groupe d&#39;opérateurs qui recevra l&#39;email. Si vous réaffectez la tâche une fois l’e-mail envoyé, l’e-mail ne sera pas renvoyé à la nouvelle personne affectée à la tâche (pour cela, il faut réinitialiser la tâche et changer sa date de début).
* **Date de début de la tâche** : date à laquelle l’e-mail de notification sera envoyé. Cette date doit impérativement être située dans le futur par rapport au moment où vous enregistrez la tâche.
* **Date de fin de la tâche** : date à laquelle la tâche prend le statut **[!UICONTROL Terminé]**. Par défaut, la date de fin est identique à la date de début. Cependant, donner une durée à la tâche permet, si besoin, de symboliser dans le planning le temps dont dispose l’opérateur ou l’opératrice pour agir.
* **[!UICONTROL Description]** : le texte saisi ici apparaîtra dans le corps de l’e-mail de notification.

  ![Résumé de la tâche de notification indiquant le statut Planifié, le type de notification, la personne désignée, la campagne et le texte de description.](assets/mrm_task_notif_dashboard_msg.png)

Vous pouvez ajouter une pièce jointe à la tâche et à l’e-mail de notification. Pour ce faire, cliquez sur l’icône **[!UICONTROL Documents]** dans la barre d’outils située dans le coin supérieur droit.

## Cycle de vie {#life-cycle-1}

### Liens entre les tâches {#links-between-tasks}

Le bouton **[!UICONTROL Propriétés]** de chaque tâche permet de définir les liens entre les tâches d&#39;une campagne. Il est possible de fractionner ces tâches en sous-tâches à l&#39;aide d&#39;un regroupement (voir la section [Tâches liées](#linked-tasks)) ou de définir des dépendances entre les tâches (voir la section[Tâches de groupement](#grouping-tasks)).

#### Tâches liées {#linked-tasks}

Utilisez le champ **[!UICONTROL Tâche liée]** pour associer des tâches à une tâche de groupement. Pour plus d&#39;informations, consultez la section [Types de tâches](#types-of-task).

Dans l&#39;exemple suivant, la validation des ciblages est découpée en quatre sous-tâches.

![La liste des tâches de Campaign avec la tâche Mettre à jour les styles , une tâche de validation de la cible et quatre sous-tâches liées.](assets/s_ncs_user_task_linked_tasks.png)

Chaque sous-tâche est une tâche standard, liée à la tâche principale.

![Formulaire de tâche avec une flèche pointant vers le champ Dépend défini sur la tâche parent Validation de la cible.](assets/s_ncs_user_task_depends_on.png)

#### Tâches de groupement {#grouping-tasks}

Utilisez le champ **[!UICONTROL Regroupé à]** pour faire dépendre la réalisation d&#39;une tâche de la réalisation d&#39;une autre tâche.

![Fenêtre Propriétés de la tâche avec le champ Lié à défini sur une autre tâche sous Définir les liens entre les tâches.](assets/s_ncs_user_task_group_with.png)

La dépendance entre les tâches est matérialisée par des flèches dans le tableau de bord de l&#39;opération.

![Liste des tâches de campagne avec des flèches indiquant deux tâches enfants qui dépendent de la tâche de validation de la cible.](assets/s_ncs_user_task_dependencies_from_board.png)

Dans le cas de tâches groupées, Adobe Campaign attribue automatiquement la date de fin de la tâche parent comme date de début de la tâche enfant. Par exemple, si une tâche **Créer une invitation** se termine le 15 octobre à 15 h 30, la tâche enfant **Envoyer un e-mail d’invitation** démarrera le 15 octobre à 15 h 30.

De plus, si vous retardez la fin d’une tâche parent, certaines de ses tâches enfants peuvent être décalées : il s’agit des tâches enfants dont le statut est **[!UICONTROL Planifié]** et dont la date de début est antérieure à la nouvelle date de fin de la tâche parent. La durée de la tâche reste la même. Si la date de début d’une tâche enfant est postérieure à la nouvelle date de fin de la tâche parent, alors la tâche enfant n’est pas décalée.

**Exemple**

Une tâche parent planifiée pour finir le mardi 9 octobre à 17h a 2 tâches enfants, la tâche A et la tâche B. La tâche A est planifiée pour commencer le 10 octobre à 14h et la tâche B, planifiée pour commencer le 12 octobre à 8h.

On décale la tâche parent : elle finit maintenant le 11 octobre à 13h. Seule la tâche A est décalée pour commencer le 11 octobre à 13h.

![L&#39;affichage d&#39;une tâche parent avant et après est reporté, ce qui déplace le début de la tâche enfant A mais pas de la tâche enfant B.](assets/mrm_task_parent_postpones_child.png)

### Statut d&#39;exécution d&#39;une tâche {#execution-status-of-a-task}

Les statuts des tâches peuvent être affichés dans la carte des tâches. Le statut d’exécution d’une tâche est mis à jour automatiquement en fonction des actions des opérateurs et opératrices.

Une tâche peut être : **[!UICONTROL Planifiée]**, **[!UICONTROL En cours]**, **[!UICONTROL Terminée]**, **[!UICONTROL Annulée]**, **[!UICONTROL En attente de validation]** ou **[!UICONTROL Refusée]**.

* À sa création, une tâche a le statut **[!UICONTROL Planifié]** si sa date de début se situe dans le futur. Elle garde ce statut tant que sa date de début n’est pas atteinte.
* Une fois qu’elle a été lancée, la tâche est **[!UICONTROL En cours]**. Lorsque la personne responsable de la tâche la ferme, elle passe à **[!UICONTROL Terminé]**.
* Si une personne chargée de la révision a été définie, la tâche est **[!UICONTROL En attente de validation]** entre le moment où la personne responsable la clôt et le moment où la personne chargée de la révision la valide. Si le réviseur ou la réviseuse la refuse, la tâche aura le statut **[!UICONTROL Refusé]**.
* Une tâche peut être annulée par son responsable depuis le tableau de bord ou à partir de la **[!UICONTROL Vue d&#39;ensemble des tâches]** en cliquant sur le bouton **[!UICONTROL Annuler]**.
* Pour planifier une tâche, saisissez une date de début dans le futur. Vous pouvez alors envoyer une notification initiale aux opérateurs et opératrices Adobe Campaign impliqués dans la réalisation de cette tâche. Voir à ce sujet la section [Cycle de vie complet d&#39;une tâche](#complete-task-life-cycle).

>[!NOTE]
>
>* Le statut de la tâche est mis à jour automatiquement.
>* Même si la période de validité est terminée, une tâche qui n’a pas été close apparaît toujours dans les tâches en cours. Un message d’avertissement est affiché pour alerter les opérateurs et opératrices que la tâche est en retard.
>

### Statut d&#39;avancement d&#39;une tâche {#progress-status-of-a-task}

En plus de son statut d’exécution, une tâche peut être associée à un statut de la progression : **[!UICONTROL En retard]**, **[!UICONTROL À approuver]**, **[!UICONTROL À faire aujourd’hui]** ou **[!UICONTROL À faire cette semaine]**. Ces informations sont automatiquement renseignées en fonction du planning de réalisation de la tâche.

Vous pouvez filtrer la liste des tâches par Statut de réalisation de la tâche ou Etat d&#39;avancement de la tâche.

Pour plus d&#39;informations, consultez la section [Accéder aux tâches](#accessing-tasks).

### Cycle de vie complet d&#39;une tâche {#complete-task-life-cycle}

Voici les différentes étapes du cycle de vie complet d&#39;une tâche pour laquelle le responsable a défini des intervenants et des validants.

1. Le responsable crée la tâche et renseigne les différents champs. Pour plus d&#39;informations, consultez la section [Créer une nouvelle tâche](#creating-a-new-task).

   Lors de la création, et à chaque modification d&#39;une tâche **planifiée dans le futur** (tant que la date de début de la tâche n&#39;a pas été atteinte), vous avez la possibilité d&#39;envoyer un email de notification aux intervenants ainsi qu&#39;au responsable, les informant qu&#39;une nouvelle tâche a été planifiée.

   ![Invite demandant s&#39;il faut envoyer une notification initiale pour la tâche planifiée, avec une flèche pointant vers Non.](assets/s_ncs_user_task_planed_send_message.png)

   Pour envoyer cette première notification, cliquez sur **[!UICONTROL Oui]**. Cette notification les informe de la prochaine tâche, avec le détail de son contenu et le nombre de jours restants pour la réaliser.

   A la création d&#39;une tâche planifiée dans le futur, celle-ci passe à l&#39;état **[!UICONTROL Planifiée]**.

1. À la date de début de la tâche, la personne responsable et les intervenantes et intervenants reçoivent un e-mail de notification les informant que la tâche a commencé. La tâche passe au statut **[!UICONTROL En cours]**.
1. Lorsqu&#39;un intervenant a terminé la partie qui lui a été assignée, il valide la tâche, au choix :

   * à partir de l&#39;email de notification.
   * à partir de la console ou de l’interface web, au niveau du tableau de bord de la tâche.

     ![Résumé de la tâche avec les boutons Exécuter la tâche et Rejeter pour qu&#39;un participant approuve la tâche.](assets/s_ncs_user_task_start_rea.png)

1. À chaque validation d’un intervenant ou d’une intervenante, le statut de progression du traitement est mis à jour.

   ![Action sur la boîte de dialogue de la tâche avec un commentaire et le bouton Exécuter la tâche, suivie d&#39;une mise à jour de la progression à 34 pour cent.](assets/s_ncs_user_task_percentage_done_op.png)

1. Le réviseur reçoit un e-mail de notification l’informant que l’opérateur a terminé la partie qui lui a été assignée.

   Cette personne peut suivre la progression dans le tableau de bord de la tâche.

   ![Tableau de bord de la tâche présentant une progression de 34 % et une flèche pointant vers l&#39;approbation déjà donnée par un participant.](assets/s_ncs_user_task_follow_from_dashboard.png)

1. Lorsqu’il ou elle estime que la tâche est terminée, le ou la responsable peut alors la clore de différentes manières : en cliquant sur le lien dans l’e-mail de notification envoyé à la date de début de la tâche, à partir de la console cliente ou dans l’interface web.

   ![Bouton Terminer du résumé de la tâche menant à l&#39;Action dans la boîte de dialogue de la tâche avec un commentaire et le bouton Terminer la tâche.](assets/s_ncs_user_task_console_ressource_validation.png)

   >[!NOTE]
   >
   >La personne responsable peut clore la tâche à tout moment, même si des validations sont manquantes. Le statut de la progression passe alors automatiquement à 100 %.

1. La tâche passe alors à l&#39;état **[!UICONTROL A valider]**, et un email de notification est envoyé au validant.

   Il ou elle approuve la tâche à partir de l’e-mail de notification, de la console cliente ou de l’interface web.

   Il peut agir depuis le tableau de bord de l&#39;opération :

   ![Tableau de bord de la campagne avec la tâche en attente d&#39;approbation sélectionnée et une flèche pointant vers le bouton Approuver.](assets/s_ncs_user_task_console_validation.png)

   Il peut également utiliser le bouton de validation de la tâche :

   ![Résumé de la tâche avec statut En attente, progression de 100 % et le bouton Approuver la tâche.](assets/s_ncs_user_task__validation.png)

   >[!NOTE]
   >
   >La tâche ne passe à l&#39;état **[!UICONTROL A valider]** que si vous avez activé l&#39;option **[!UICONTROL Activer la validation de la tâche]** dans la fenêtre des **[!UICONTROL Ressources]** de la tâche.\
   >Si le validant refuse la tâche, elle passe alors à l&#39;état **[!UICONTROL Refusée]**, et le cycle de vie de la tâche recommence automatiquement.

1. La tâche passe alors au statut **[!UICONTROL Terminé]**. Une notification est envoyée à toutes les personnes concernées.

   >[!NOTE]
   >
   >Une fois la tâche terminée, son cycle de vie peut être réinitialisé par la personne responsable. Pour ce faire, ouvrez la tâche et cliquez sur le lien **[!UICONTROL Réinitialiser la tâche pour l’exécuter à nouveau...]** au bas du tableau de bord.
