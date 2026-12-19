---
title: Migrer les opérateurs et opératrices de Campaign vers le système de gestion des identités (IMS) Adobe.
description: Découvrez comment migrer les opérateurs et opératrices Campaign vers le système de gestion des identités (IMS) Adobe.
exl-id: 58c130d8-8ba8-42ce-9ab4-a697125d3f85
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1628'
ht-degree: 82%
---
# Migrer les opérateurs et opératrices de Campaign vers le système de gestion des identités (IMS) Adobe. {#migrate-users-to-ims}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment déterminer si vous êtes concerné, suivre les étapes clés de migration et ajouter des e-mails aux opérateurs natifs afin que vos environnements soient sécurisés et normalisés sur le système Adobe Identity Management.

>[!ENDSHADEBOX]

Campaign v8.6 et les versions ultérieures apportent des améliorations au processus d’authentification de Campaign v8. Tous les opérateurs utiliseront [Adobe Identity Management System (IMS)](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"} **uniquement** pour se connecter à Campaign. La connexion avec l’utilisateur/mot de passe (ou authentification native) ne sera plus autorisée. Adobe recommande d’effectuer cette migration dans Campaign v8.5.2 afin de pouvoir migrer en douceur vers Campaign v8.6.

En tant que client ou cliente des services gérés v7 de Campaign Classic, si vous effectuez une migration vers Campaign v8, cette procédure s’applique également à vous.

Cet article décrit les étapes à suivre pour migrer un opérateur ou une opératrice technique vers un compte technique sur Adobe Developer Console.

## Qu’est-ce qui a changé ?{#move-to-ims-changes}

Avec Campaign v8, les utilisateurs et utilisatrices standard pouvaient déjà se connecter à la console cliente Adobe Campaign à l’aide de leur Adobe ID, via le système de gestion des identités (IMS) Adobe. Toutefois, avec certaines configurations plus anciennes, les connexions utilisateur/mot de passe étaient toujours disponibles. **Cela ne sera plus autorisé à partir de Campaign v8.6.**

En outre, dans le cadre des mesures visant à renforcer la sécurité et le processus d’authentification, l’application cliente Adobe Campaign appelle désormais les API Campaign directement à l’aide du jeton de compte technique IMS. La migration des opérateurs et opératrices techniques est détaillée dans un article dédié, disponible dans [Migration des utilisateurs et utilisatrices techniques vers la console Adobe Developer](ims-migration.md).

Cette modification s’applique à partir de Campaign v8.5.2 et est **obligatoire** à partir de Campaign v8.6.

## Cela vous concerne-t-il ?{#migrate-ims-impacts}

Si les opérateurs et opératrices de votre entreprise se connectent à la console cliente Campaign à l’aide de leur nom d’utilisateur ou d’utilisatrice/mot de passe (c’est-à-dire via une authentification native), cette étape vous concerne et vous devez migrer ces opérateurs et opératrices vers Adobe IMS comme décrit ci-dessous.

La migration vers le [système de gestion des identités (IMS) Adobe](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"} est un impératif de sécurité pour rendre vos environnements sécurisés et normalisés. En effet, la plupart des autres solutions et applications [!DNL Adobe CX Enterprise] sont déjà sur IMS.

>[!IMPORTANT]
>
>**Conséquences de l’accès au Panneau de contrôle**
>
>Une fois vos utilisateurs et utilisatrices migrés vers IMS, tout profil de produit dans Adobe Admin Console contenant le mot « admin » dans son nom (par exemple, « Administrateurs », « Administratrices », « admin », « admins », « admin d’approbation », etc.) accordera automatiquement l’accès au Panneau de Contrôle Campaign. Le Panneau de contrôle est un outil en libre-service qui permet d’apporter d’importantes modifications aux instances de Campaign.
>
>Examinez attentivement les conventions de nommage de votre profil de produit pour vous assurer que seules les personnes autorisées aient accès au Panneau de contrôle. En savoir plus sur la gestion des autorisations du Panneau de contrôle dans la [documentation sur le Panneau de contrôle](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=fr){target="_blank"}.

## Migrer vers Adobe Developer Console{#ims-migration-procedure}

### Conditions préalables requises{#ims-migration-prerequisites}

Avant de commencer le processus de migration, contactez votre représentant ou représentante Adobe (Gestionnaire de transition), afin que les équipes techniques d’Adobe puissent migrer vos groupes d’opérateurs et opératrices existants et vos droits nommés vers le système de gestion des identités (IMS) Adobe.

### Principales étapes {#ims-migration-steps}

Les étapes clés de cette migration sont répertoriées ci-dessous :

1. Adobe met à niveau vos environnements vers Campaign v8.5.2.
1. Après la mise à niveau, vous pouvez toujours créer de nouveaux utilisateurs et de nouvelles utilisatrices avec les deux méthodes, en tant qu’utilisateur natif ou utilisatrice native ou avec IMS.
1. Votre administrateur ou administratrice Campaign interne doit faire correspondre des e-mails uniques à chaque utilisateur natif ou utilisatrice native sur la console cliente Campaign et envoyer une confirmation au/à la Gestionnaire de transition Adobe une fois l’opération terminée. Cette étape est détaillée dans [Comment ajouter des e-mails pour les utilisateurs natifs actuels ?](#ims-migration-id).
1. Utilisez Adobe pour sécuriser une date Adobe, afin d’exécuter la migration automatisée pour vos utilisateurs et utilisatrices (opérateurs et opératrices) et profils de produits non techniques. Cette étape nécessite une fenêtre d’une heure sans temps d’arrêt pour aucune de vos instances.
1. Votre administrateur ou administratrice Campaign interne valide ces modifications et fournit une validation. Après cette migration, vous ne devez plus créer d’opérateur ou d’opératrice qui s’authentifierait avec son identifiant et son mot de passe.

Vous pouvez désormais migrer vos opérateurs et opératrices techniques vers la console Adobe Developer, comme décrit dans [cette note technique](ims-migration.md). Cette étape est obligatoire si vous utilisez des API Campaign.

Une fois la migration terminée, confirmez auprès de votre Gestionnaire de transition Adobe. Adobe marque alors la migration comme terminée et bloque la création des utilisateurs natifs et utilisatrices natives, ainsi que leur connexion. Votre environnement est ensuite sécurisé et normalisé.

## Forum aux questions {#ims-migration-faq}

### Quand puis-je démarrer la migration ? {#ims-migration-start}

Une condition préalable à la migration vers [Adobe Identity Management System (IMS)](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"} est de mettre à niveau votre environnement vers Campaign v8.5.2.

Vous pouvez démarrer la migration IMS sur votre environnement intermédiaire, une fois qu’elle a été mise à niveau vers Campaign v8.5.2, et planifier en conséquence l’environnement de production.

### Que se passe-t-il après la mise à niveau de version vers Campaign v8.5.2 ? {#ims-migration-after-upgrade}

Une fois vos environnements mis à niveau vers Campaign v8.5.2, vous pouvez lancer votre transition vers [Adobe Identity Management System (IMS)](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"}.

La création d’un utilisateur natif ou d’une utilisatrice native est toujours autorisée jusqu’à la fin de la migration IMS.

### Quand la migration est-elle terminée ? {#ims-migration-end}

Une fois la migration des utilisateurs finaux et utilisatices finales ainsi que des utilisateurs et utilisatrices et techniques vers le système de gestion des identités (IMS) Adobe terminée, vous devez contacter votre Gestionnaire de transition Adobe pour qu’Adobe puisse marquer votre migration comme terminée, bloquer la création des personnes à partir de la console cliente et désactiver la connexion des utilisateurs finaux et utilisatrices finales.


### Comment créer des utilisateurs et utilisatrices après la migration ? {#ims-migration-native}

Une fois la migration IMS complète terminée, Adobe applique les restrictions qui bloquent la création des utilisateurs natifs et utilisatrices natives. Ces restrictions ne sont pas appliquées tant que la migration IMS n’est pas terminée.

Pour les nouvelles clientes et les nouveaux clients : la création d’un utilisateur natif ou d’une utilisatrice native n’est pas autorisée dès le départ.

En tant qu’administrateur ou administratrice Campaign, vous pouvez accorder des autorisations aux utilisateurs et utilisatrices de votre entreprise via Adobe Admin Console et la console cliente Campaign. Les utilisateurs et utilisatrices peuvent se connecter à Adobe Campaign au moyen de leur Adobe ID. Apprenez-en davantage en consultant [cette documentation](../../v8/start/gs-permissions.md).

### Comment ajouter des e-mails pour les personnes natives actuelles ? {#ims-migration-id}

En tant qu’administrateur ou administratrice Campaign, vous devez ajouter des ID d’e-mail à toutes les personnes natives à partir de la console cliente. Pour ce faire, suivez les étapes ci-après :

1. Connectez-vous à la console cliente et accédez à **Administration > Gestion des accès > Opérateurs**.
1. Sélectionnez l’opérateur ou l’opératrice à mettre à jour dans la liste.
1. Saisissez l’e-mail de l’opérateur ou de l’opératrice dans la section **Points de contact** du formulaire.
1. Enregistrez vos modifications.

En tant que personne chargée de la supervision de workflow, ou de l’administratrice de Campaign, vous pouvez également effectuer une mise à jour en masse de vos opérateurs et opératrices avec un workflow.

+++Étapes clés pour mettre à jour vos opérateurs avec un workflow

Pour effectuer une mise à jour en masse de vos opérateurs et opératrices natifs, procédez comme suit :

1. Créez un workflow pour extraire dans un fichier CSV tous les opérateurs et opératrices qui se connectent à Campaign avec le mode d’authentification natif. Utilisez une activité **Requête** et une activité **Extraction (fichier)** pour créer le fichier CSV. Pour chaque opérateur ou opératrice, en fonction des données de son profil, vous pouvez exporter les colonnes suivantes : `Name, Label`.

   Pour en savoir plus sur l’activité **Requête**, consultez [cette page](../../automation/workflow/query.md).

   En savoir plus sur l’activité **Extraction (fichier)** dans [Extraction (fichier)](../../automation/workflow/extraction-file.md) de données

1. Mettez à jour le fichier CSV avec une nouvelle colonne contenant les e-mails de vos opérateurs et opératrices.

1. Créez un workflow pour importer des données mises à jour, avec une activité **Chargement (fichier)** et une activité **Mise à jour de données** dans le workflow.

   ![Workflow Mettre à jour les opérateurs : activité Chargement (fichier) liée à une activité Mettre à jour les données.](assets/update-operators-wf.png){width="70%"}

1. Modifiez l’activité **Chargement (fichier)** et définissez les paramètres pour charger le fichier CSV mis à jour, conformément à l’exemple ci-dessous.

   ![Paramètres de l&#39;activité Chargement de données (fichier) : exemple de fichier, aperçu avec colonnes Libellé, Nom et Adresse électronique, et nom de fichier.](assets/data-loading-activity.png){width="70%"}

   En savoir plus sur l’activité **Chargement (fichier)** dans [Chargement (fichier)](../../automation/workflow/data-loading-file.md)

1. Modifiez l’activité **Mise à jour de données** et définissez les paramètres conformément à l’exemple ci-dessous. Notez que **Dimension mise à jour** a été remplacé par `Operators (xtk)`.

   ![Mettez à jour l&#39;activité de données avec des clés de réconciliation sur la dimension Opérateur, en mettant à jour les champs @email et @name.](assets/update-data-activity.png){width="70%"}

   Pour en savoir plus sur l’activité **Mise à jour de données**, consultez [cette page](../../automation/workflow/update-data.md).

1. Exécutez le workflow et vérifiez les résultats. L’adresse e-mail a été ajoutée au profil de l’opérateur ou de l’opératrice.

   ![Profil de l’opérateur avec le champ E-mail dans les points de contact mis en surbrillance, affichant l’adresse e-mail ajoutée.](assets/updated-operator.png){width="70%"}

+++


### Comment se connecter à Campaign via IMS ? {#ims-migration-log}

Découvrez comment vous connecter à Campaign avec votre Adobe ID dans [Connexion à Campaign v8](../../v8/start/connect.md).

### Y aura-t-il un temps d’arrêt pendant cette migration ? {#ims-migration-downtime}

Pour finaliser la migration (migrer les personnes et les profils de produits), Adobe nécessite une fenêtre d’une heure sans temps d’arrêt sur aucune de vos instances (workflows, etc.).

Pendant ce délai, tous les utilisateurs et toutes les utilisatrices de Campaign doivent se déconnecter et se reconnecter avec leur Adobe ID une fois la migration vers IMS terminée.

### Qu’advient-il des personnes connectées lors de la migration des utilisateurs et utilisatrices IMS ? {#ims-migration-log-off}

Adobe recommande vivement que toutes les personnes soient déconnectées pendant la période de migration.

### Les utilisateurs et utilisatrices de mon entreprise utilisent déjà IMS. Dois-je encore effectuer la migration IMS ?{#ims-migration-needed}

Cette migration comporte deux aspects : la migration des utilisateurs finaux et utilisatrices finales et la migration des utilisateurs et utilisatrices techniques (utilisée dans les API de votre code personnalisé).

Si l’ensemble de vos utilisateurs et utilisatrices (opérateurs et opératrices Campaign) sont sur IMS, il n’est pas nécessaire d’effectuer cette migration. Cependant, vous devez toujours migrer les utilisateurs et utilisatrices techniques que vous avez peut-être utilisés dans le code personnalisé. En savoir plus sur la [migration des utilisateurs techniques vers la console Adobe Developer](ims-migration.md).

Une fois cette migration terminée, vous devez contacter votre Gestionnaire de transition Adobe afin qu’Adobe termine la migration.

### Affichage du type d’authentification de vos opérateurs

Découvrez comment afficher le type d’authentification de vos opérateurs dans Campaign :

1. Dans l’**Explorateur**, accédez à **Administration** `>` **Gestion des accès** `>` **Opérateurs**.

1. Cliquez avec le bouton droit sur la ligne d’en-tête et sélectionnez le menu **Configurer la liste**.

   ![Liste des opérateurs avec le menu contextuel ouvert et l&#39;option Configurer la liste mise en surbrillance.](assets/ims_2.png)

1. Ajoutez **Compte désactivé** et **Type d’authentification** comme **Colonnes de sortie**.

   ![Configuration de la liste avec le compte désactivé et le type d&#39;authentification ajouté aux colonnes de sortie.](assets/ims_1.png)

Vous pouvez maintenant voir la liste de vos **Opérateurs** et leur **Type d’authentification**.

![Liste des opérateurs avec la colonne Type d’authentification mise en surbrillance, affichant Native ou IMS pour chaque opérateur.](assets/ims_3.png)

## Liens utiles {#ims-useful-links}

* [Migration des utilisateurs et utilisatrices techniques vers Adobe Developer Console](ims-migration.md)
* [Comment se connecter à Campaign v8](../../v8/start/connect.md)
* [Accès et autorisations dans Adobe Campaign v8](../../v8/start/gs-permissions.md)
* [Notes de mise à jour d’Adobe Campaign v8](../../v8/start/release-notes.md)
* [Présentation du système de gestion des identités (IMS) Adobe](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"}
