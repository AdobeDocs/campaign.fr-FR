---
product: campaign
title: Requête sur les informations de diffusion
description: Découvrez comment interroger les informations diffusion
feature: Query Editor
role: User
version: Campaign v8, Campaign Classic v7
exl-id: d11a1992-c07b-4133-8f0a-65f1b7552a99
TQID: 'https://experienceleague.adobe.com/HVv9XhJv9325WD39-3TmmTB9AyVh0k2aIlEcMFAccgo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2114'
ht-degree: 73%
---
# Informations sur la diffusion de requêtes {#querying-delivery-information}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment compter les clics pour une diffusion spécifique, trouver les destinataires qui ont ouvert ou non une diffusion et fractionner les destinataires par comportement afin de pouvoir assurer le suivi d&#39;une première diffusion en fonction du comportement des destinataires.

>[!ENDSHADEBOX]

## Nombre de clics pour une diffusion spécifique {#number-of-clicks-for-a-specific-delivery}

Dans cet exemple, nous allons récupérer le nombre de clics effectués sur une diffusion spécifique. Ces clics sont enregistrés grâce aux journaux de tracking des destinataires capturés sur une période donnée. La personne destinataire est identifiée à partir de son adresse e-mail. Cette requête utilise le tableau **[!UICONTROL Journaux de tracking des destinataires]**.

* Quelle table doit-on sélectionner ?

  Tableau de tracking des journaux de personnes destinataires (**[!UICONTROL nms:trackingLogRcp]**)

* Quels sont les champs à sélectionner en colonne de sortie ?

  Clé primaire (avec comptage) et Email.

* En fonction de quels critères seront filtrées les informations ?

  En fonction d&#39;une période précise et en fonction d&#39;un élément du libellé de diffusion.

Pour réaliser cet exemple, les étapes sont les suivantes :

1. Ouvrez le **[!UICONTROL Requêteur générique]** et sélectionnez le schéma **[!UICONTROL Logs de tracking des destinataires]**.

   ![Fenêtre de type document filtrée sur le tracking avec logs de tracking des destinataires (nms) sélectionnés.](assets/query_editor_tracklog_05.png)

1. Dans la fenêtre **[!UICONTROL Données à extraire]**, vous allez créer un agrégat afin de collecter des informations. Pour cela, ajoutez la clé primaire (située au-dessous de l&#39;élément principal **[!UICONTROL Logs de tracking des destinataires]**) : c&#39;est sur ce champ **[!UICONTROL Clé primaire]** qu&#39;est effectué le comptage des logs de tracking. L&#39;expression modifiée sera **[!UICONTROL x=count(clé primaire)]**. Elle associe la somme des différents logs de tracking à une seule adresse e-mail.

   Pour cela :

   * Cliquez sur l&#39;icône **[!UICONTROL Ajouter]**, située à droite du champ **[!UICONTROL Colonnes de sortie]**. Dans la fenêtre **[!UICONTROL Type de formule]**, cliquez sur **[!UICONTROL Editer la formule à partir d&#39;une expression]** puis sur **[!UICONTROL Suivant]**. Dans la fenêtre **[!UICONTROL Champ à sélectionner]**, cliquez sur **[!UICONTROL Sélection avancée]**.

     ![Champ à sélectionner pour la fenêtre du schéma Log de tracking du destinataire avec le bouton Sélection avancée en surbrillance.](assets/query_editor_tracklog_06.png)

   * Dans la fenêtre **[!UICONTROL Type de formule]**, exécutez un processus sur la fonction d’agrégat. Ce processus sera un comptage de clé primaire.

     Sélectionnez **[!UICONTROL Traitement sur une fonction d&#39;agrégat]** dans le champ **[!UICONTROL Agrégat]**. Cliquez sur l&#39;option **[!UICONTROL Comptage]**.

     ![Fenêtre de type formule avec Traitement sur une fonction d&#39;agrégat et Nombre sélectionné.](assets/query_editor_nveau_18.png)

     Cliquez sur **[!UICONTROL Suivant]**.

   * Sélectionnez le champ **[!UICONTROL Clé primaire (@id)]**. La colonne de sortie **[!UICONTROL count (clé primaire)]** est paramétrée.

     ![Fenêtre de données à extraire avec la colonne de sortie count(clé primaire) configurée.](assets/query_editor_nveau_19.png)

1. Sélectionnez l&#39;autre champ à afficher en colonne de sortie. Dans **[!UICONTROL Champs disponibles]**, ouvrez le noeud **[!UICONTROL Destinataire (recipient)]** puis choisissez le champ **[!UICONTROL Email (@email)]**. Cochez **[!UICONTROL Oui]** dans la case **[!UICONTROL Grouper]** afin de regrouper les logs de tracking par adresse email : ce regroupement rattache chaque log à son destinataire.

   ![Fenêtre de données à extraire avec l&#39;e-mail (destinataire) ajouté en tant que deuxième colonne de sortie et le groupe défini sur Oui.](assets/query_editor_nveau_20.png)

1. Paramétrez le tri de vos colonnes pour que les destinataires les plus actifs (ceux qui ont le plus de logs de tracking) s&#39;affichent en premier. Pour cela, cochez **[!UICONTROL Oui]** dans la colonne **[!UICONTROL Tri descendant]**.

   ![Fenêtre de tri avec tri décroissant définie sur Oui dans la colonne count(clé primaire).](assets/query_editor_nveau_64.png)

1. Vous devez ensuite filtrer sur les logs qui vous intéressent, c&#39;est-à-dire ceux récents de moins de 15 jours et relatifs à des diffusions portant sur les Soldes.

   Pour cela :

   * Paramétrez le filtrage des données. Cliquez sur **[!UICONTROL Suivant]**.**&#x200B;**

     ![Fenêtre de filtrage des données avec conditions de filtrage sélectionnées dans la liste des filtres de restriction.](assets/query_editor_nveau_22.png)

   * Récupérez les journaux de tracking sur une période donnée pour une diffusion spécifique. Pour cela, utilisez trois conditions de filtrage : deux conditions de date pour situer la période recherchée entre 15 jours avant la date actuelle et la veille de la date actuelle, et une autre condition pour restreindre la recherche à une diffusion particulière.

     Dans la fenêtre **[!UICONTROL Elément de la cible]**, paramétrez la date à partir de laquelle les logs de tracking sont pris en compte. Cliquez sur **[!UICONTROL Ajouter]**. Une ligne de condition s&#39;affiche. Editez la colonne **[!UICONTROL Expression]** en cliquant sur la fonction **[!UICONTROL Editer l&#39;expression]**. Dans la fenêtre **[!UICONTROL Champ à sélectionner]**, choisissez **[!UICONTROL Date (@logDate)]**.

     ![Champ à sélectionner pour la fenêtre du schéma du log de tracking du destinataire répertoriant la date, l&#39;ID externe et la clé de Principal.](assets/query_editor_nveau_23.png)

     Sélectionnez l&#39;opérateur **[!UICONTROL supérieur à]**. Dans la colonne **[!UICONTROL Valeur]**, cliquez sur **[!UICONTROL Editer l&#39;expression]**. Dans la fenêtre **[!UICONTROL Type de formule]**, sélectionnez **[!UICONTROL Traitement sur les dates]**. Enfin, dans **[!UICONTROL Date courante moins n jours]**, saisissez la valeur « 15 ».

     Cliquez sur **[!UICONTROL Terminer]**.

     ![Fenêtre de type formule avec Traitement aux dates et Date actuelle moins n jours définie sur 15, et Fin mise en surbrillance.](assets/query_editor_nveau_24.png)

   * Pour sélectionner la date de fin de la recherche des logs de tracking, créez une deuxième condition en cliquant sur **[!UICONTROL Ajouter]**. Dans la colonne **[!UICONTROL Expression]**, choisissez de nouveau le champ **[!UICONTROL Date (@logDate)]**.

     Sélectionnez l&#39;opérateur **[!UICONTROL inférieur à]**. Dans la colonne **[!UICONTROL Valeur]**, cliquez sur le bouton **[!UICONTROL Editer l&#39;expression]**. Pour le traitement sur les dates, de la fenêtre **[!UICONTROL Type de formule]**, saisissez la valeur &quot;1&quot; dans **[!UICONTROL Date courante moins n jours]**.

     Cliquez sur **[!UICONTROL Terminer]**.

     ![Fenêtre de type formule avec Traitement aux dates et Date actuelle moins n jours définie sur 1, et Fin mise en surbrillance.](assets/query_editor_nveau_65.png)

     L’intervalle de temps est configuré. La troisième condition de filtrage est à paramétrer : elle permettra d’identifier la diffusion sur laquelle porte la recherche.

   * Cliquez sur la fonction **[!UICONTROL Ajouter]** pour créer une autre condition de filtrage. Cliquez sur **[!UICONTROL Editer l&#39;expression]** dans la colonne **[!UICONTROL Expression]**. Dans la fenêtre **[!UICONTROL Champ à sélectionner]**, choisissez le champ **[!UICONTROL Libellé]** du noeud **[!UICONTROL Diffusion]**.

     Cliquez sur **[!UICONTROL Terminer]**.

     ![Champ à sélectionner dans la fenêtre avec le champ Libellé (@label) et la fin en surbrillance.](assets/query_editor_nveau_66.png)

     Recherchez une diffusion dont l&#39;intitulé contient le mot « soldes ». Puisque vous ne vous souvenez plus du libellé exact, vous pouvez sélectionner l&#39;opérateur **[!UICONTROL contient]** et saisir « soldes » dans la colonne **[!UICONTROL Valeur]**.

     ![Fenêtre de l’élément cible avec une date postérieure à 15 jours avant, une date antérieure à 1 jour avant et un libellé contenant des ventes.](assets/query_editor_nveau_25.png)

1. Dans la fenêtre **[!UICONTROL Formatage des données]**, cliquez sur **[!UICONTROL Suivant]** : aucun formatage n&#39;est nécessaire dans notre exemple.
1. Dans la fenêtre **[!UICONTROL Prévisualisation des données]**, cliquez sur **[!UICONTROL Lancer la prévisualisation des données]** afin d&#39;obtenir le nombre de logs de tracking de chaque destinataire sur la diffusion.

   Le résultat des logs de tracking est présenté dans un ordre descendant.

   ![Fenêtre d&#39;aperçu des données répertoriant le nombre de logs de tracking par e-mail de destinataire dans l&#39;ordre décroissant, de 6 à 2.](assets/query_editor_tracklog_04.png)

   Le nombre de logs le plus élevé pour un utilisateur ou une utilisatrice est de 6 pour cette diffusion. 5 utilisateurs et utilisatrices différents ont ouvert l’e-mail de diffusion ou cliqué sur un des liens dans l’e-mail.

## Destinataires n&#39;ayant ouvert aucune diffusion {#recipients-who-did-not-open-any-delivery}

Dans cet exemple, nous voulons filtrer les destinataires n&#39;ayant pas ouvert d&#39;email au cours des 7 derniers jours.

Pour réaliser cet exemple, les étapes sont les suivantes :

1. Placez une activité **[!UICONTROL Requête]** dans un workflow, puis ouvrez-la.
1. Cliquez sur **[!UICONTROL Edition de la requête]** et définissez les dimensions de ciblage et de filtrage sur **[!UICONTROL Destinataires]**.

   ![Fenêtre Dimension de ciblage et de filtrage avec les deux dimensions définies sur Destinataires et Conditions de filtrage sélectionnées.](assets/query_recipients_1.png)

1. Sélectionnez **[!UICONTROL Critères de filtrage]**, puis cliquez sur **[!UICONTROL Suivant]**.
1. Cliquez sur le bouton **[!UICONTROL Ajouter]** et sélectionnez **[!UICONTROL Logs de tracking]**.
1. Définissez l&#39;**[!UICONTROL Opérateur]** de l&#39;expression **[!UICONTROL Logs de tracking]** sur **[!UICONTROL n&#39;existent pas tel que]**.

   ![Fenêtre de filtrage avec l&#39;expression Logs de tracking (trackingLog) et l&#39;opérateur n&#39;existe pas, tel que operator.](assets/query_open_1.png)

1. Ajoutez une autre expression. Sélectionnez **[!UICONTROL Type]** dans la catégorie **[!UICONTROL URL]**.
1. Définissez ensuite son **[!UICONTROL Opérateur]** sur **[!UICONTROL égal à]** et sa **[!UICONTROL Valeur]** sur **[!UICONTROL Ouverte]**.

   ![Fenêtre de filtrage avec une condition Type (url/@type) définie sur Ouverture sous l’expression Logs de tracking.](assets/query_open_2.png)

1. Ajoutez une autre expression et sélectionnez **[!UICONTROL Date]**. L&#39;**[!UICONTROL Opérateur]** doit être défini sur **[!UICONTROL plus tard que]**.

   ![Fenêtre de filtrage avec une condition Date des logs de tracking (@logDate) utilisant l&#39;opérateur on ou after, valeur toujours vide.](assets/query_open_3.png)

1. Pour définir la valeur sur les 7 derniers jours, cliquez sur le bouton **[!UICONTROL Editer l&#39;expression]** dans le champ **[!UICONTROL Valeur]**.
1. Dans la catégorie **[!UICONTROL Fonction]**, sélectionnez **[!UICONTROL Date courante moins n jours]** et ajoutez le nombre de jours à cibler. Ici, nous voulons cibler les 7 derniers jours.

   ![Fenêtre de type formule avec Traitement aux dates et Date actuelle moins n jours définie sur 7.](assets/query_open_4.png)

Votre transition sortante contiendra les destinataires n&#39;ayant pas ouvert d&#39;email au cours des 7 derniers jours.

Si, au contraire, vous souhaitez filtrer les destinataires ayant ouvert au moins un email, votre requête doit être la suivante. Notez que, dans ce cas, la **[!UICONTROL Dimension de filtrage]** doit être définie sur **[!UICONTROL Logs de tracking (destinataires)]**.

![Fenêtre de filtrage avec la clé de Principal de condition (@id) différente de 0 et le résumé de la requête en dessous.](assets/query_open_5.png)

## Destinataires ayant ouvert une diffusion {#recipients-who-have-opened-a-delivery}

L&#39;exemple suivant montre comment cibler les profils ayant ouvert une diffusion au cours des 2 dernières semaines :

1. Pour cibler les profils ayant ouvert une diffusion, vous devez utiliser des logs de tracking. ils sont stockés dans une table liée : vous devez d&#39;abord sélectionner cette table dans la liste déroulante du champ **[!UICONTROL Dimension de filtrage]**, comme illustré ci-dessous :

   ![Liste déroulante Dimension de filtrage avec Log de tracking du destinataire parmi les tables disponibles.](assets/s_advuser_query_sample1.0.png)

1. Au niveau des conditions de filtrage, cliquez sur l&#39;icône **[!UICONTROL Editer l&#39;expression]** de la condition affichée en sous-arborescence des logs de tracking. Choisissez le champ **[!UICONTROL Date]**.

   ![Dimension de filtrage définie sur Log de tracking du destinataire, avec le champ Date sélectionné dans la fenêtre Champ à sélectionner .](assets/s_advuser_query_sample1.1.png)

   Cliquez sur **[!UICONTROL Terminer]** pour valider la sélection.

   Afin de ne récupérer que les logs de tracking postérieurs aux 15 derniers jours, vous devez sélectionner l&#39;opérateur **[!UICONTROL Supérieur à]**.

   ![Filtrer la fenêtre sur la date (@logDate) avec la liste déroulante des opérateurs ouverte et l&#39;opérateur after mis en surbrillance.](assets/s_advuser_query_sample1.4.png)

   Puis cliquez sur l&#39;icône **[!UICONTROL Editer l&#39;expression]** de la colonne **[!UICONTROL Valeur]** afin de définir la formule de calcul à appliquer. Sélectionnez la formule **[!UICONTROL Date courante moins n jours]** et saisissez la valeur 15 ans le champ correspondant.

   ![Fenêtre de type formule ouverte à partir de l&#39;expression Modifier, avec la date actuelle moins n jours définie sur 15.](assets/s_advuser_query_sample1.5.png)

   Cliquez sur le bouton **[!UICONTROL Terminer]** de la fenêtre de formule. Dans la fenêtre de filtrage, cliquez sur l&#39;onglet **[!UICONTROL Aperçu]** pour vérifier les conditions de ciblage.

   ![Fenêtre de filtrage sur l&#39;onglet Aperçu répertoriant les 53 destinataires correspondant aux critères de ciblage.](assets/s_advuser_query_sample1.6.png)

## Filtrage du comportement des destinataires après une diffusion {#filtering-recipients--behavior-folllowing-a-delivery}

Dans un workflow, les boîtes **[!UICONTROL Requête]** et **[!UICONTROL Partage]** permettent de sélectionner un comportement, suite à une précédente diffusion. Cette sélection se fait à partir du filtre **[!UICONTROL Destinataire d&#39;une diffusion]**.

* But de l&#39;exemple

  Dans un workflow de diffusion, plusieurs méthodes permettent de suivre une première communication par email. Ce type d&#39;opération est réalisé à partir de la boîte **[!UICONTROL Partage]**.

* Contexte

  Une diffusion « Offre sports d’été » est envoyée. Quatre jours après la diffusion, deux autres diffusions sont envoyées. L’une d’elles est « Offre sports nautiques », l’autre est une relance de la première diffusion « Offre sports d’été ».

  La diffusion « Offre sports nautiques » est envoyée aux personnes destinataires qui ont cliqué sur le lien « sports nautiques » dans la première diffusion. Ces clics indiquent que la personne destinataire est intéressée par la rubrique. Il est logique de l’orienter vers des offres similaires. Cependant, les personnes destinataires qui n’ont pas cliqué dans la diffusion « Offre sports d’été » recevront à nouveau le même contenu.

Les étapes suivantes indiquent comment paramétrer la boîte **[!UICONTROL Partage]** en y intégrant deux comportements différents :

1. Insérez la boîte **[!UICONTROL Partage]** dans le workflow. Cette boîte ventilera les personnes destinataires de la première diffusion entre les deux diffusions suivantes. La répartition se fait en fonction des conditions de filtrage liées au comportement des personnes destinataires lors de la première diffusion.

   ![Workflow avec requête, diffusion de l&#39;offre sportive d&#39;été, attente de 4 jours et un fractionnement en fonction de l&#39;activité comportementale.](assets/query_editor_ex_09.png)

1. Ouvrez la boîte de dialogue **[!UICONTROL Partage]**. Dans l&#39;onglet **[!UICONTROL Général]**, saisissez un libellé : **Partage selon Comportement**, par exemple.

   ![Onglet Général de l’activité Partage avec le champ Libellé défini sur Partage en fonction du comportement.](assets/query_editor_ex_04.png)

1. Dans l&#39;onglet **[!UICONTROL Sous-ensembles]**, définissez la première branche de partage. Par exemple, donnez le libellé &quot;**Ayant cliqué**&quot; pour cette branche.
1. Sélectionnez l&#39;option **[!UICONTROL Ajouter une condition de filtrage sur la population entrante]**. Cliquez sur **[!UICONTROL Editer]**.
1. Dans la fenêtre **[!UICONTROL Dimension de ciblage et de filtrage]**, double-cliquez sur le filtre **[!UICONTROL Destinataires d&#39;une diffusion]**.

   ![Onglet Fractionner les sous-ensembles avec l&#39;option Ajouter une condition de filtrage sélectionnée et les destinataires d&#39;une diffusion mise en surbrillance.](assets/query_editor_ex_05.png)

1. Dans la fenêtre **[!UICONTROL Elément de la cible]**, sélectionnez le comportement à appliquer sur cette branche : **[!UICONTROL Les destinataires ayant cliqué (email)]**.

   En dessous, sélectionnez l’option **[!UICONTROL Diffusion spécifiée par la transition]**. Cette fonctionnalité récupérera automatiquement les personnes ciblées lors de la première diffusion.

   Il s&#39;agira donc de la diffusion &quot;Offre sports nautiques&quot;.

   ![Fenêtre de l’élément cible avec comportement défini sur Destinataires ayant cliqué (e-mail) et Diffusion spécifiée par la transition.](assets/query_editor_ex_08.png)

1. Définissez la deuxième branche. Cette branche inclura l’e-mail de relance avec le même contenu que pour la première diffusion. Dans l&#39;onglet **[!UICONTROL Sous-ensembles]**, cliquez sur **[!UICONTROL Ajouter]** afin de la créer.

   ![Onglet Fractionner les sous-ensembles avec le sous-ensemble cliqué et le bouton Ajouter mis en surbrillance pour créer un second sous-ensemble.](assets/query_editor_ex_06.png)

1. Un sous-onglet supplémentaire s&#39;affiche. Nommez-le &quot;**N&#39;ayant pas cliqué**&quot;.
1. Cliquez sur **[!UICONTROL Ajouter une condition de filtrage sur la population entrante]**. Cliquez ensuite sur **[!UICONTROL Editer…]**

   ![L&#39;onglet Fractionner les sous-ensembles pour l&#39;option N&#39;a pas cliqué sur le sous-ensemble avec le lien Modifier mis en surbrillance pour la condition de filtrage.](assets/query_editor_ex_07.png)

1. Cliquez sur **[!UICONTROL Destinataires d&#39;une diffusion]** dans la fenêtre **[!UICONTROL Dimension de ciblage et de filtrage]**.
1. Dans la fenêtre **[!UICONTROL Elément de la cible]**, sélectionnez le comportement **[!UICONTROL Les destinataires n&#39;ayant pas cliqué (email)]**. Sélectionnez l&#39;option **[!UICONTROL Diffusion spécifiée par la transition]** comme pour la première branche.

   La boîte **[!UICONTROL Partage]** est maintenant paramétrée.

   ![Workflow dans lequel le fractionnement envoie les destinataires ayant cliqué à l’offre Watersport et les autres au rappel.](assets/query_editor_ex_03.png)

Voici la liste des différents comportements proposés par défaut :

* **[!UICONTROL Tous les destinataires,]**
* **[!UICONTROL Les destinataires des messages envoyés avec succès,]**
* **[!UICONTROL Les destinataires ayant ouvert ou cliqué (email),]**
* **[!UICONTROL Les destinataires ayant cliqué (email),]**
* **[!UICONTROL Les destinataires des messages en échec,]**
* **[!UICONTROL Les destinataires n&#39;ayant ni ouvert ni cliqué (email),]**
* **[!UICONTROL Les destinataires n&#39;ayant pas cliqué (email).]**

  ![Liste des comportements de l&#39;élément cible avec tous les destinataires, ouverts ou ayant cliqué, ayant cliqué, ayant échoué et n&#39;ayant pas cliqué sur les options.](assets/query_editor_ex_02.png)
