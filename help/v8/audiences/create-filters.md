---
title: Utilisation de filtres dans Adobe Campaign
description: Découvrez comment filtrer vos données et enregistrer des filtres dans Campaign
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 873578f6-6af9-4d0c-8df3-cce320fc6a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ZhEye69T-u--8tgV8ONBX9nRkdJFUSvx8RIKqq0bFsI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2532'
ht-degree: 68%
---
# Utilisation des filtres{#create-filters}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser des filtres prédéfinis, des filtres rapides et des filtres avancés afin de pouvoir accéder rapidement à un sous-ensemble défini, créer des filtres personnalisés sur des champs spécifiques, et enregistrer et partager des filtres avancés avec d&#39;autres utilisateurs de Campaign.

>[!ENDSHADEBOX]

Le filtrage des données consiste à réduire un jeu de données aux enregistrements qui correspondent à des critères spécifiques. Ce sous-ensemble peut ensuite être utilisé pour des actions ciblées (telles que des mises à jour ou la création d’audiences) ou pour des analyses.

Lorsque vous naviguez dans Campaign, les données sont affichées dans des listes. Vous pouvez appliquer des filtres intégrés pour accéder rapidement à un sous-ensemble défini, tel que des adresses en quarantaine, des personnes destinataires non ciblées ou des enregistrements avec une plage d’âge spécifique ou une date de création spécifique.

Vous pouvez également créer des filtres personnalisés, les enregistrer pour une utilisation ultérieure ou les partager avec d’autres utilisateurs et utilisatrices de Campaign.

Les filtres sont appliqués **dynamiquement** : à chaque modification des données, les résultats filtrés sont automatiquement mis à jour.

>[!NOTE]
>
>Les paramètres de configuration de l’interface utilisateur sont définis localement pour l’appareil. Il peut parfois être nécessaire de nettoyer ces données, en particulier si des problèmes surviennent lors de leur actualisation. Pour ce faire, utilisez le menu **[!UICONTROL Fichier > Vider le cache local]**.

Les types de filtres suivants sont disponibles dans Adobe Campaign :

* [Filtres prédéfinis](#predefined-filters)
* [Filtres rapides](#quick-filters)
* [Filtres personnalisés avancés](#advanced-filters)

## Filtres prédéfinis{#predefined-filters}

### Filtres prédéfinis dans les tableaux de bord

Par défaut, Adobe Campaign affiche tous les enregistrements de base de données que l’opérateur est autorisé à lire. Vous pouvez filtrer ces données à l’aide des options disponibles dans la section supérieure de la fenêtre du navigateur.

![Tableau de bord des destinataires avec la zone de filtrage mise en surbrillance : icône de dossier, champ de recherche rapide et liste de tri](assets/filter_web_zone.png)

Plusieurs méthodes de filtrage des données affichées sont possibles. Si nécessaire, ils peuvent être utilisés ensemble. Parcourez les onglets ci-dessous pour en savoir plus sur les options de filtrage.


>[!BEGINTABS]

>[!TAB Filtrer par dossier]

Pour filtrer les données en fonction de leur dossier, cliquez sur l’icône **[!UICONTROL Dossier]** et sélectionnez le dossier contenant les données à afficher.

![Menu Dossier étendu des Profils et cibles aux Destinataires, Clients et Nouveaux](assets/filter_web_select_folder.png)

Seuls les profils du dossier s’affichent :

![Liste des destinataires filtrée sur le dossier Profils et cibles > Destinataires > Clients > Nouveau](assets/filter_web_folder_display.png)

Utilisez la croix située à droite du champ de sélection du dossier pour revenir à un mode d&#39;affichage par défaut.

>[!TAB Filtrer par statut]

Selon le type d’informations affichées, vous pouvez appliquer un filtre par statut ou par état.

Pour les diffusions, par exemple, vous pouvez choisir de n’afficher que les diffusions terminées, comme illustré ci-dessous :

![Liste déroulante du statut du tableau de bord Diffusions répertoriant Tous les statuts, En édition, Terminé et autres statuts](assets/filter_delivery.png)

>[!TAB Classer par]

Vous pouvez sélectionner l’ordre de tri des données proposées dans les pages à partir de la liste déroulante située à droite du champ de filtrage « par dossier ». Le contenu de ce filtre dépend du type de données de la page.

Vous pouvez, par exemple, trier les tâches par priorité, date de création ou ordre alphabétique.

![Liste déroulante de tri du tableau de bord Tâches avec le Libellé de A à Z, Le plus récent en premier, Le plus ancien en premier et Par priorité](assets/order_data_sample.png)

>[!TAB Recherche rapide]

Utilisez le champ de recherche pour accéder rapidement à l&#39;élément souhaité : saisissez les caractères contenus dans le libellé ou le nom interne de l&#39;élément à afficher puis validez pour appliquer un filtre automatique sur les données de la page.

![Tableau de bord des diffusions filtré en saisissant les actualités dans le champ de recherche](assets/filter_search.png)

Pour afficher à nouveau tous les éléments, cliquez sur la croix afin de supprimer le contenu du champ de recherche.

>[!ENDTABS]

### Filtres prédéfinis dans l’explorateur

Les filtres prédéfinis sont disponibles à partir du bouton **Filtres** au-dessus de chaque liste.

Par exemple, pour les profils, les filtres intégrés suivants sont disponibles :

![Liste déroulante Filtres de la liste des destinataires affichant les filtres intégrés tels que Ouvert mais pas cliqué](assets/built-in-filters.png)

Vous pouvez accéder aux détails des filtres dans le nœud **[!UICONTROL Profils et cibles > Filtres prédéfinis]** de l&#39;explorateur.

>[!NOTE]
>
>Pour toutes les autres listes de données, les filtres prédéfinis sont stockés dans le nœud **[!UICONTROL Administration > Configuration > Filtres prédéfinis]**.

Sélectionnez un filtre pour afficher sa définition.

![Nœud Filtres prédéfinis dans l&#39;Explorateur avec le filtre Ouvert sélectionné et ses conditions de filtrage affichées](assets/predefined-filter-list.png)

Utilisez le dernier onglet pour prévisualiser les données filtrées.

![Onglet Aperçu du filtre prédéfini Par tranche d&#39;âge, avec un âge minimum de 25 ans et un âge maximum de 45 ans et les destinataires correspondants](assets/built-in-filter-preview.png)


+++  Filtres prédéfinis intégrés pour les profils

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Libellé</strong><br /> </td> 
   <td> <strong>Requête</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Ayant ouvert<br /> </td> 
   <td> Sélection des destinataires qui ont ouvert une diffusion.<br /> </td> 
  </tr> 
  <tr> 
   <td> Ayant ouvert mais pas cliqué<br /> </td> 
   <td> Sélection des destinataires qui ont ouvert une diffusion mais n'ont pas cliqué sur un lien.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinataires inactifs<br /> </td> 
   <td> Sélection des destinataires qui n'ont pas ouvert une diffusion depuis X mois.<br /> </td> 
  </tr> 
  <tr> 
   <td> Dernière activité par type d'appareil<br /> </td> 
   <td> Sélection des destinataires qui ont cliqué ou ouvert une diffusion Y depuis un appareil de type X dans les Z derniers jours.<br /> </td> 
  </tr> 
  <tr> 
   <td> Dernière activité par type d'appareil (Tracking)<br /> </td> 
   <td> Sélection des destinataires qui ont cliqué ou ouvert une diffusion Y depuis un appareil de type X dans les Z derniers jours.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinataires non ciblés<br /> </td> 
   <td> Sélection des destinataires qui n'ont jamais été ciblés sur un canal Y depuis X mois.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinataires très actifs<br /> </td> 
   <td> Sélection des destinataires qui ont cliqué dans une diffusion au moins X fois dans les Y derniers mois.<br /> </td> 
  </tr> 
  <tr> 
 <td> Adresse email sur liste bloquée<br /> </td> 
    <td> Sélectionne les destinataires dont l'adresse email se trouve sur la liste bloquée.<br/> </td>
  </tr> 
  <tr> 
   <td> Email en quarantaine<br /> </td> 
   <td> Sélection des destinataires dont l'email est en quarantaine.<br /> </td> 
  </tr> 
  <tr> 
   <td> E-mails dupliqués dans le dossier<br /> </td> 
   <td> Sélection des destinataires dont l’e-mail est dupliqué dans le dossier.<br /> </td> 
  </tr> 
  <tr> 
   <td> N'ayant ni ouvert ni cliqué<br /> </td> 
   <td> Sélection des destinataires qui n'ont ni ouvert une diffusion, ni cliqué dans une diffusion.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nouveaux destinataires (jours)<br /> </td> 
   <td> Sélection des destinataires qui ont été créés dans les X derniers jours.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nouveaux destinataires (minutes)<br /> </td> 
   <td> Sélection des destinataires qui ont été créés dans les X dernières minutes.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nouveaux destinataires (mois)<br /> </td> 
   <td> Sélection des destinataires qui ont été créés dans les X derniers mois.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par abonnement<br /> </td> 
   <td> Sélection des destinataires par abonnements.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par clic sur une URL spécifique<br /> </td> 
   <td> Sélection des destinataires qui ont cliqué sur une URL particulière dans une diffusion.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par comportement après une diffusion<br /> </td> 
   <td> Sélection des destinataires en fonction de leur comportement après la réception d'une diffusion.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par date de création<br /> </td> 
   <td> Sélection des destinataires par date de création, sur une période entre X mois (date courante moins n mois) et Y mois (date courante moins n mois).<br /> </td> 
  </tr> 
  <tr> 
   <td> Par liste<br /> </td> 
   <td> Sélection des destinataires par liste.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par nombre de clics<br /> </td> 
   <td> Sélection des destinataires qui ont cliqué dans une diffusion dans les X derniers mois.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par nombre de messages reçus<br /> </td> 
   <td> Sélection des destinataires en fonction du nombre de messages qu'ils ont reçus.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par nombre d'ouvertures<br /> </td> 
   <td> Sélection des destinataires qui ont ouvert entre X et Y diffusions dans une période de temps Z.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par nom ou email<br /> </td> 
   <td> Sélection des destinataires en fonction de leur nom ou de leur email.<br /> </td> 
  </tr> 
  <tr> 
   <td> Par tranche d'âge<br /> </td> 
   <td> Sélection des destinataires en fonction de leur âge.<br /> </td> 
  </tr> 
 </tbody> 
</table>

+++

#### Filtres par défaut{#default-filters}

Les champs situés au-dessus de chaque liste permettent d&#39;utiliser le **filtre par défaut prédéfini** pour cette liste. Pour la liste des destinataires, vous pouvez par défaut filtrer par nom et adresse e-mail.

![Liste des destinataires filtrée avec Lucas dans le champ Nom par défaut, renvoyant deux profils](assets/filter-recipient-name.png)


>[!NOTE]
>
>Le caractère **%** remplace n&#39;importe quelle chaîne de caractères. Par exemple, saisissez `%@gmail.com` dans le champ E-mail pour afficher tous les profils ayant une adresse Gmail. Saisissez `%@L` dans le champ Nom pour afficher tous les profils dont le nom contient un L.

Pour modifier le filtre par défaut d&#39;une liste de destinataires, accédez au nœud **[!UICONTROL Profils et cibles > Filtres prédéfinis]**.

Pour tout autre type de données, configurez le filtre par défaut à partir du noeud **[!UICONTROL Administration > Paramétrage > Filtres prédéfinis]**.

Les étapes sont les suivantes :

1. Dans la liste des filtres, sélectionnez le filtre que vous souhaitez voir proposé par défaut.
1. Cliquez sur l&#39;onglet **[!UICONTROL Paramètres]** et cochez l&#39;option **[!UICONTROL Filtre par défaut pour le type de document associé]**.

   ![Onglet Paramètres d&#39;un filtre prédéfini avec Filtre par défaut pour le type de document associé sélectionné](assets/change-default-filter.png)

1. Décochez cette même option pour le filtre prédéfini par défaut actuel.
1. Cliquez sur le bouton **[!UICONTROL Enregistrer]** pour appliquer ce filtre.
1. Accédez au dossier Destinataire et cliquez sur l&#39;icône **[!UICONTROL Supprimer ce filtre]** à droite du filtre actuel : le nouveau filtre par défaut est disponible.
   ![Liste des destinataires avec le filtre Par abonnement par défaut et sa liste déroulante Champ de service](assets/updated-default-filter.png)


## Filtres rapides{#quick-filters}

Vous pouvez définir et combiner des **filtres rapides** pour créer des filtres personnalisés sur des champs spécifiques.

Une fois ajoutés, les champs de filtre rapide s&#39;affichent au-dessus de la liste de données, les uns après les autres. Ils peuvent être supprimés indépendamment les uns des autres.

Les filtres rapides sont spécifiques à chaque opérateur et opératrice et sont réinitialisés à chaque fois que celui-ci ou celle-ci vide le cache de la console cliente.

Si vous devez réutiliser un filtre, créez un **filtre avancé** et enregistrez-le. [En savoir plus](#advanced-filters).

Pour créer un **filtre rapide**, procédez comme suit :

1. Cliquez avec le bouton droit sur le champ sur lequel vous souhaitez filtrer les données et choisissez **[!UICONTROL Filtrer sur ce champ]**.

   ![Menu contextuel dans le champ Langue avec le filtre sur ce champ en surbrillance](assets/quick-filter-on-this-field.png)

   Les champs de filtrage par défaut s&#39;affichent au-dessus de la liste.

   ![Liste de destinataires avec une langue égale à l&#39;anglais ajoutée au-dessus de la liste](assets/quick-filter-above-list.png)

1. Sélectionnez les options de filtrage.
1. Si nécessaire, utilisez l&#39;icône grise sur le côté droit d&#39;un filtre pour le supprimer.
1. Vous pouvez combiner des filtres pour affiner votre filtrage.

   ![Filtres rapides de langue et d’e-mail combinés au-dessus de la liste, avec la liste déroulante Opérateur d’e-mail ouverte](assets/add-filter-above-the-list.png)


Si vous devez filtrer sur un champ qui n’est pas disponible dans le formulaire, mais qui se trouve dans les colonnes, filtrez sur cette colonne. Pour ce faire :

1. Cliquez sur l&#39;icône **[!UICONTROL Configurer la liste]**.

   ![Liste des destinataires avec l&#39;icône Configurer la liste en bas à droite de la liste](assets/configure-list.png)

1. Sélectionnez la colonne à afficher, par exemple l&#39;âge des destinataires, puis cliquez sur **OK**.

   ![Boîte de dialogue de configuration de la liste avec le champ Âge ajouté aux colonnes de sortie](assets/add-age-column.png)

1. Cliquez ensuite avec le bouton droit dans la liste des destinataires, dans la colonne **Age**, et choisissez **[!UICONTROL Filtrer sur cette colonne]**.

   ![Menu contextuel dans la liste des destinataires avec Filtre sur cette colonne en surbrillance, colonne Age affichée](assets/age-filter-on-this-column.png)

   Vous pouvez alors sélectionner les options de filtrage sur l&#39;âge. Ajoutez un autre filtre sur l&#39;âge pour définir une plage.

   ![Deux filtres Âge, supérieurs à 20 et inférieurs à 30, renvoyant quatre destinataires](assets/filter-on-age.png)

## Filtres avancés{#advanced-filters}

Combinez des critères complexes dans des **filtres avancés** personnalisés. Utilisez ces filtres pour créer une requête complexe ou une combinaison de requêtes sur vos données. Ces filtres peuvent être enregistrés et partagés avec d&#39;autres utilisateurs de Campaign.

### Créer un filtre avancé{#create-adv-filters}

Pour créer un **filtre avancé**, cliquez sur le bouton **[!UICONTROL Filtres]** et sélectionnez **[!UICONTROL Filtre avancé...]**.

![Liste déroulante Filtres de la liste des destinataires avec Filtre avancé... mis en surbrillance en bas](assets/adv-filter.png)

Vous pouvez également cliquer avec le bouton droit dans la liste de données et sélectionner **[!UICONTROL Filtre avancé...]**.

Définissez les conditions de filtrage. Dans l&#39;exemple ci-dessous, vous allez filtrer les destinataires dont le numéro de compte ne commence pas par NL et qui résident à Paris ou Los Angeles.

1. Cliquez sur l&#39;icône **[!UICONTROL Modifier l&#39;expression]** de la colonne **[!UICONTROL Expression]**.

   ![Boîte de dialogue Filtre avancé avec l&#39;icône Modifier l&#39;expression dans la colonne Expression](assets/edit-exp.png)

1. Sélectionnez le champ sur lequel appliquer le filtre.
1. Sélectionnez l&#39;opérateur à appliquer dans la liste déroulante.

   ![Boîte de dialogue de filtre avancé avec l’expression Numéro de compte et la liste déroulante Opérateur ouverte](assets/select-operator.png)

1. Select une valeur attendue de la colonne **[!UICONTROL Valeur]**. Vous pouvez combiner plusieurs filtres pour affiner votre requête. Pour ajouter une condition de filtre, cliquez sur **[!UICONTROL Ajouter]**.

   ![La boîte de dialogue de filtrage avancé avec le numéro de compte commence par NL et une nouvelle ligne Et est ajoutée](assets/add-an-exp.png)

   >[!NOTE]
   >
   >Vous pouvez hiérarchiser les expressions ou modifier l’ordre des expressions de la requête en utilisant les flèches de la barre d’outils.

1. Trois opérateurs sont disponibles pour combiner des expressions :  **Et**, **Ou**, **Sauf**. Cliquez sur la flèche pour passer à **Ou**.

   ![Boîte de dialogue de filtrage avancé avec la liste des opérateurs Et, Ou et Sauf ouverte sur la deuxième condition de ville](assets/select-or-operator.png)

1. Cliquez sur **[!UICONTROL OK]** pour créer le filtre et l&#39;appliquer à la liste actuelle.

Le filtre appliqué est affiché au-dessus de la liste.

![Liste des destinataires avec le filtre avancé appliqué affiché sous la forme d&#39;un lien bleu au-dessus de la liste](assets/adv-filter-link.png)

Pour éditer ou modifier ce filtre, cliquez sur son lien de description en bleu, au-dessus de la liste.


### Enregistrer un filtre avancé{#save-adv-filters}

Vous pouvez enregistrer un filtre avancé en tant que [filtre prédéfini](#predefined-filters), afin de pouvoir le réutiliser et le partager avec les autres utilisateurs de Campaign.

Pour enregistrer un filtre avancé, procédez comme suit :

1. Cliquez sur la description du filtre pour le modifier.
1. Cliquez sur l&#39;icône **[!UICONTROL Enregistrer en tant que filtre]** dans la section supérieure droite de la fenêtre.

   ![Boîte de dialogue Filtre avancé avec l’icône Enregistrer en tant que filtre en haut à droite](assets/save-as-filter.png)

1. Saisissez le nom de ce filtre et enregistrez-le.

   ![Boîte de dialogue de filtrage d&#39;application avec le libellé Paris - LA Nouveaux utilisateurs et les conditions de filtrage](assets/application-filter-save.png)

Le filtre est ajouté aux [filtres prédéfinis](#predefined-filters). Il peut être mis à jour à partir de ce nœud.

![Nœud de filtres prédéfinis répertoriant le nouveau filtre Paris - LA New Users avec sa définition](assets/added-to-predefined-filters.png)

>[!NOTE]
>
>Vous pouvez ajouter un raccourci pour votre filtre afin de l&#39;activer à partir du clavier.



Ce filtre est également disponible dans les filtres prédéfinis de la liste des destinataires.

![Liste déroulante Filtres de la liste des destinataires avec le nouveau filtre Paris - LA Nouveaux utilisateurs mis en surbrillance](assets/access-to-new-predefined-filter.png)



### Utiliser un filtre pour définir un segment {#filter-as-segment}

Vous pouvez utiliser et combiner des filtres pour créer un segment de population cible.

Une fois enregistrés, des filtres avancés sont disponibles lors de la sélection de la population cible d&#39;un message, dans la section **[!UICONTROL Filtres utilisateur]**.

![Boîte de dialogue Type de cible avec le filtre Paris - LA New Users enregistré sélectionné sous Filtres utilisateur](assets/adv-filter-target-type.png)


>[!NOTE]
>
>Utilisez la variable **[!UICONTROL Exclure les destinataires correspondant à ce segment]** pour cibler uniquement les contacts qui ne correspondent pas aux critères de filtre.


### Utiliser des fonctions pour créer des filtres avancés{#use-functions-adv-filters}

Pour effectuer des fonctionnalités de filtre avancé, utilisez des fonctions pour définir le contenu du filtre. L&#39;éditeur de filtres avancés exploite toutes les fonctionnalités du requêteur de Campaign.

Découvrez comment créer des requêtes avancées dans ces exemples complets :

* Découvrez comment cibler des attributs destinataires simples sur [cette page](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=fr){target="_blank"}.
* Découvrez comment filtrer les destinataires non contactés au cours des 7 derniers jours sur [cette page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/query-many-to-many-relationship.html?lang=fr){target="_blank"}.
* Découvrez comment récupérer la liste des opérateurs pouvant être filtrés par comptes actifs dans [cette page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/create-a-filter.html?lang=fr){target="_blank"}.
* Découvrez comment créer une audience d’envoi d’e-mail d’anniversaire sur [cette page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/send-a-birthday-email.html?lang=fr){target="_blank"}.


### Paramètres avancés des filtres prédéfinis {#param-for-data-filters}

Des paramètres avancés sont disponibles pour les filtres prédéfinis. Pour y accéder, accédez à l&#39;onglet **[!UICONTROL Paramètres]** du filtre.

* Pour afficher le filtre par défaut pour toutes les listes basées sur ce type de document, sélectionnez l&#39;option **[!UICONTROL Filtre par défaut pour le type de document associé]**.

  Par exemple, le filtre **[!UICONTROL Par nom ou nom d&#39;utilisateur]** est appliqué aux opérateurs. Cette option est sélectionnée, de sorte que le filtre soit toujours affiché sur toutes les listes d’opérateurs.

* Pour mettre un filtre à disposition de tous les opérateurs Campaign, sélectionnez l&#39;option **[!UICONTROL Filtre partagé avec les autres opérateurs]**.

* Pour définir un formulaire de sélection des critères de filtrage, sélectionnez l&#39;option **[!UICONTROL Utiliser le formulaire de saisie des paramètres]**. Ce formulaire doit être saisi au format XML dans l&#39;onglet **[!UICONTROL Formulaire]**. Par exemple, le filtre prédéfini intégré **[!UICONTROL Destinataires ayant ouvert]**, disponible dans la liste des destinataires, affiche un champ de filtre qui permet de sélectionner la diffusion à laquelle s&#39;applique le filtre.

![Onglet Paramètres d&#39;un filtre prédéfini et sa boîte de dialogue Paramètres avancés avec l&#39;option Ne pas restreindre le filtre](assets/predefined-filters-parameters.png)


* Le lien **[!UICONTROL Paramètres avancés]** permet de définir des paramètres supplémentaires.

  * Vous pouvez associer une table SQL au filtre pour qu&#39;elle soit commune à tous les éditeurs qui la partagent.
  * Pour empêcher un utilisateur de remplacer le filtre, sélectionnez l&#39;option **[!UICONTROL Ne pas restreindre le filtre]**. Par exemple, cette option est active pour les filtres « Destinataires d’une diffusion » et « Destinataires des diffusions appartenant à un dossier » disponibles dans l’assistant de diffusion. Ces filtres ne peuvent pas être surchargés.

