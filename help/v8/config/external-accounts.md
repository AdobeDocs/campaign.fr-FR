---
title: Comptes externes de Campaign
description: Configurez des comptes externes pour connecter Campaign à des systèmes externes tels que des solutions POP3, FDA, CRM, de stockage et Adobe.
feature: Application Settings, External Account
role: Admin
level: Beginner, Intermediate, Experienced
exl-id: 9634b576-2854-4ea9-ba0d-8efaab2c4aee
TQID: 'https://experienceleague.adobe.com/15Nn-l031JWcYJAEooiP6ZN4btvuwd9r1soU3a77Jqk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: ebf2bfe1-e099-5c32-ac1e-1865f8050ffc
    internal-label: External Account
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2443'
ht-degree: 36%
---
# Configuration de vos comptes externes {#config-external-accounts}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer des comptes externes spécifiques à Campaign, des comptes pour des bases de données externes et des comptes qui transfèrent des données afin de pouvoir configurer des connexions avec des systèmes externes.

>[!ENDSHADEBOX]

Adobe Campaign s’accompagne d’un ensemble de comptes externes prédéfinis. Pour configurer des connexions avec des systèmes externes, vous pouvez créer de nouveaux comptes externes.

Les comptes externes sont utilisés par les processus techniques comme les workflows techniques ou de campagne. Par exemple, lors de la configuration d&#39;un transfert de fichier dans un workflow ou d&#39;un échange de données avec une autre application (Adobe Target, Experience Manager, etc.), vous devez sélectionner un compte externe.

Vous pouvez accéder aux comptes externes à partir de l&#39;**[!UICONTROL Explorateur]** Adobe Campaign : accédez à **[!UICONTROL Administration]** `>` **[!UICONTROL Plateforme]** `>` **[!UICONTROL Comptes externes]**.

![Liste des comptes externes sous Administration > Plateforme, avec le compte de routage Android ouvert dans l’onglet Général](assets/external-accounts.png)


>[!CAUTION]
>
>* En tant qu’utilisateur ou utilisatrice Managed Cloud Services, les comptes externes sont configurés par Adobe pour votre instance et ne doivent pas être modifiés.
>
>* Dans le contexte d’un déploiement [Entreprise (FFDA)](../architecture/enterprise-deployment.md), un compte externe **[!UICONTROL Full FDA]** (ffda) gère la connexion entre la base de données locale Campaign et la base de données cloud ([!DNL Snowflake]).
>

## Comptes externes spécifiques à Campaign {#ac-external-accounts}

Adobe Campaign utilise les comptes techniques suivants pour activer et exécuter des processus spécifiques.

### Mails rebonds {#bounce-mails-external-account}

>[!NOTE]
>
>L’authentification OAuth 2.0 de Microsoft Exchange Online pour la fonctionnalité POP3 est disponible à partir de Campaign v8.3. Pour vérifier votre version, reportez-vous à la [matrice de compatibilité de Campaign v8](../start/compatibility-matrix.md).
>

Le compte externe **Mails rebonds** spécifie le compte externe POP3 à utiliser pour se connecter au service de messagerie. Tous les serveurs configurés pour l&#39;accès POP3 peuvent être utilisés pour recevoir les retours d&#39;email.

Pour en savoir plus sur les e-mails entrants, consultez [cette page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/inbound-emails.html?lang=fr){target="_blank"}.

![Compte externe de mails rebonds (POP3) avec champs Serveur, Port, Compte, Mot de passe, Chiffrement et Fonction](assets/bounce_external_1.png)

Pour configurer le compte externe **[!UICONTROL Mails rebonds (defaultPopAccount)]** :

* **[!UICONTROL Serveur]** - URL du serveur POP3.

* **[!UICONTROL Port]** : numéro de port de la connexion POP3. Le port par défaut est 110.

* **[!UICONTROL Compte]** : nom de l’utilisateur ou de l’utilisatrice

* **[!UICONTROL Mot de passe]** : mot de passe du compte d’utilisateur.

* **[!UICONTROL Chiffrement]** : type de chiffrement choisi entre **[!UICONTROL Par défaut]**, **[!UICONTROL POP3 + STARTTLS]**, **[!UICONTROL POP3]** ou **[!UICONTROL POP3S]**.

* **[!UICONTROL Fonction]** - E-mail entrant ou routeur SOAP.

![Compte externe de mails rebonds avec Microsoft OAuth 2.0 vérifié, affichant le client Azure, l&#39;identifiant client, le secret et les champs d&#39;URL](assets/bounce_external_2.png)

>[!CAUTION]
>
>Avant de configurer votre compte externe POP3 à l’aide de Microsoft OAuth 2.0, vous devez enregistrer votre application sur le portail Azure. Pour plus d’informations à ce sujet, consultez cette [page](https://docs.microsoft.com/fr-fr/azure/active-directory/develop/quickstart-register-app){target="_blank"}.
>

Pour configurer un compte externe POP3 à l’aide de Microsoft OAuth 2.0, cochez la case **[!UICONTROL Microsoft OAuth 2.0]** et renseignez les champs suivants :

* **[!UICONTROL Locataire Azure]** - L’identifiant Azure (ou identifiant de répertoire, ou de locataire) se trouve dans le menu déroulant **Essentiels** de la vue d’ensemble de votre application dans le portail Azure.

* **[!UICONTROL ID du client Azure]** : ID du client (ou ID d’application (cliente)) se trouvant dans le menu déroulant **Essentiels** de la présentation de votre application dans le portail Azure.

* **[!UICONTROL Secret du client Azure]** : ID du secret du client se trouvant dans la colonne **Secrets des clients** du menu **Certificats et secrets** de votre application dans le portail Azure.

* **[!UICONTROL URL de redirection Azure]** : URL de redirection se trouvant dans le menu **Authentification** de votre application dans le portail Azure. Elle doit se terminer par la syntaxe suivante : `nl/jsp/oauth.jsp`, par exemple `https://redirect.adobe.net/nl/jsp/oauth.jsp`.

Après avoir saisi vos informations d&#39;identification, cliquez sur **[!UICONTROL Configurer la connexion]** pour terminer la configuration de votre compte externe.

### Routage {#routing}

Le compte externe **[!UICONTROL Routage]** vous permet de configurer chaque canal disponible dans Adobe Campaign en fonction des packages installés.

En savoir plus sur la gestion des comptes externes et l&#39;exécution des diffusions dans [Partager l&#39;exécution des diffusions](../architecture/architecture.md#split).

### Instance d&#39;exécution {#execution-instance}

Dans le contexte des messages transactionnels, l&#39;instance d&#39;exécution est liée à l&#39;instance de pilotage et les connecte. Les modèles de messages transactionnels sont déployés vers l’instance d’exécution. Découvrez l’architecture de Message Center dans [Architecture de Message Center](../architecture/architecture.md#transac-msg-archi).

## Accès aux comptes externes de systèmes externes {#external-syst-external-accounts}

### Federated Data Access (FDA) {#fda-external-accounts}

Le compte externe de type **Base de données externe** est utilisé pour se connecter à une base de données externe via Federated Data Access (FDA). En savoir plus sur l&#39;option Federated Data Access (FDA) dans [Utilisation de Campaign et de bases de données externes (FDA)](../connect/fda.md).

>[!NOTE]
>
>Les bases de données externes compatibles avec Adobe Campaign v8 sont répertoriées dans la [matrice de compatibilité](../start/compatibility-matrix.md). Les connexions FDA utilisent les pilotes ODBC. Avec Adobe Campaign Managed Cloud Services, la configuration du pilote ODBC et du compte externe est configurée par Adobe.

Les paramètres de configuration du compte externe dépendent du moteur de base de données. Avec Adobe Campaign Managed Cloud Services, la configuration des comptes externes est effectuée par Adobe.

Pour l’interface utilisateur web de Campaign (v8), reportez-vous à :

* [Créer un compte externe](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/create-external-account){target="_blank"}
* [Comptes de la base externe](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database){target="_blank"}

La page de l’interface utilisateur web de Campaign fournit une liste plus complète des **types de fournisseurs de base de données externe**, notamment :

* **[Amazon Redshift](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift){target="_blank"}** / **[Amazon Redshift (hérité)](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift-legacy){target="_blank"}** - Connectez Campaign aux environnements d’entrepôt de données cloud AWS Redshift.
* **[Azure Synapse Analytics](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#azure-synapse-analytics){target="_blank"}** - Connectez Campaign aux pools SQL dédiés Microsoft Azure Synapse.
* **[Blocs de données](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#databricks){target="_blank"}** - Connectez Campaign aux charges de travail SQL et de l’entrepôt de données des briques de données.
* **[BigQuery Google](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#google-bigquery){target="_blank"}** - Connectez Campaign aux jeux de données d’analyse BigQuery Google Cloud.
* **[Microsoft SQL Server](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#microsoft-sql-server){target="_blank"}** - Connectez Campaign à des bases de données SQL Server on-premise ou hébergées.
* **[MySQL](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#mysql){target="_blank"}** - Connectez Campaign aux bases de données MySQL pour les requêtes et les workflows fédérés.
* **[Netezza](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#netezza){target="_blank"}** - Connectez Campaign aux systèmes IBM Netezza/Performance Server.
* **[ODBC (Sybase ASE, Sybase IQ)](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#odbc-sybase-ase-sybase-iq){target="_blank"}** - Connectez Campaign via ODBC aux moteurs de base de données Sybase.
* **[Relais HTTP vers la base de données distante](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#http-relay-to-remote-database){target="_blank"}** - Connexion via un point d&#39;entrée de relais HTTP vers une base de données distante.
* **[Oracle](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#oracle){target="_blank"}** - Connectez Campaign aux bases de données Oracle pour les cas d’utilisation de federated access.
* **[PostgreSQL](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#postgresql){target="_blank"}** - Connectez Campaign aux bases de données PostgreSQL à l’aide de comptes externes FDA.
* **[SAP HANA](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#sap-hana){target="_blank"}** - Connectez Campaign aux environnements de base de données en mémoire de SAP HANA.
* **[Snowflake](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#snowflake){target="_blank"}** - Connectez Campaign aux environnements de plateforme de données cloud Snowflake.
* **[Teradata](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#teradata){target="_blank"}** - Connectez Campaign aux systèmes d’entrepôt de données d’entreprise Teradata.
* **[Vertica Analytics](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#vertica-analytics){target="_blank"}** - Connectez Campaign aux bases de données d’analyse OpenText Vertica.
* **[Microsoft Fabric](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#fabric){target="_blank"}** - Connectez Campaign aux services SQL et de stockage Microsoft Fabric.

Pour obtenir des détails sur la console cliente héritée et des références supplémentaires, consultez la [documentation de Adobe Campaign Classic v7](https://experienceleague.adobe.com/en/docs/campaign-classic/using/installing-campaign-classic/accessing-external-database/external-accounts){target="_blank"}.

#### Compte externe des briques de données {#databricks-external-accounts}

La connexion FDA Databricks utilise le pilote ODBC Databricks. À partir de la version 8.9.1 de Campaign, les comptes externes Databricks prennent en charge l’authentification OAuth2 via le principal de service (flux d’informations d’identification client non interactif), fournissant une authentification sécurisée pour l’accès aux données fédérées.

En savoir plus sur les principaux de service dans la [documentation de Microsoft](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals){target="_blank"}.

Pour configurer l’authentification OAuth2 via le principal de service dans Campaign :

1. L’administrateur de l’espace de travail Databricks active les principaux de service sur l’espace de travail Databricks et génère les informations d’identification. Pour autoriser l’accès à vos ressources de briques de données Azure avec OAuth, créez un secret OAuth (utilisé pour générer des jetons d’accès OAuth pour l’authentification).
2. Dans Adobe Campaign, créez ou modifiez un compte externe Databricks et ouvrez l&#39;onglet **OAuth**.
3. Collez les informations d’identification dans les champs de l’onglet OAuth du compte externe Blocs de données .
4. Utilisez **[!UICONTROL Tester la connexion]** pour valider la configuration.

#### Compte externe Snowflake {#snowflake-external-accounts}

La connexion FDA Snowflake utilise le pilote ODBC Snowflake. À compter de Campaign v8.9.1, les comptes externes Snowflake prennent en charge l’authentification OAuth2, fournissant une authentification sécurisée pour l’accès aux données fédérées.

En savoir plus sur OAuth dans Snowflake dans la [documentation de Snowflake](https://docs.snowflake.com/en/user-guide/oauth-intro){target="_blank"}.

Tout d’abord, procédez comme suit sur Snowflake :

1. Avant de configurer votre compte externe Snowflake à l’aide d’OAuth 2.0, vous devez d’abord créer une intégration de sécurité OAuth dans Snowflake. Le rôle **ACCOUNTADMIN** est requis pour créer l&#39;intégration de sécurité.

   En savoir plus sur la création de l’intégration de sécurité OAuth dans la [documentation de Snowflake](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake){target="_blank"}.

1. Vous pouvez ensuite interroger l’ID client et le secret client à l’aide de :

   ```sql
   select system$show_oauth_client_secrets('OAUTH_INTEGRATION_ABC'); // use uppercase letters
   ```

Pour configurer l’authentification OAuth2 dans Campaign, procédez comme suit :

1. Dans Adobe Campaign, créez ou modifiez un compte externe Snowflake et cochez l’option **[!UICONTROL Utiliser OAuth 2.0]**.

1. Définissez le serveur, la base de données et le schéma, puis ouvrez l’onglet **[!UICONTROL OAuth]**.

1. Définissez les paramètres d’intégration de sécurité **[!UICONTROL ID client]**, **[!UICONTROL Secret client]** et **[!UICONTROL URL de redirection]**. Ces paramètres sont obtenus à partir de votre intégration de sécurité OAuth Snowflake. Consultez la [documentation de Snowflake](https://docs.snowflake.com/en/user-guide/oauth-custom){target="_blank"}.

1. Cliquez sur **[!UICONTROL Continuer pour vous connecter]** afin d&#39;effectuer une connexion manuelle. Une nouvelle fenêtre de navigateur s’ouvre, dans laquelle vous êtes invité à saisir vos informations d’identification d’utilisateur Snowflake.

1. Une fois le processus d’authentification terminé, le compte est authentifié pendant le nombre de jours définis dans votre intégration de sécurité OAuth Snowflake (à l’aide du paramètre `OAUTH_REFRESH_TOKEN_VALIDITY`). Le jeton d’actualisation est stocké dans le compte externe.

>[!CAUTION]
>
>Notez que l&#39;URL de redirection doit toujours cibler `oauth.jsp` sur votre ordinateur serveur applicatif Campaign via HTTPS (port 443). En outre, les domaines de serveur avec des traits de soulignement ne sont pas pris en charge lors de l’utilisation d’OAuth. Utilisez des domaines de serveur sans traits de soulignement si vous avez l’intention d’utiliser OAuth.

### X (anciennement Twitter) {#twitter-external-account}

Le compte externe de type **Twitter** permet de connecter Campaign à votre compte X afin de publier des messages en votre nom. En savoir plus sur l&#39;intégration de X dans [Utilisation de Campaign et X (Twitter)](../connect/ac-tw.md).

## Comptes externes d&#39;intégration de la solution Adobe {#adobe-integration-external-accounts}

* **Adobe Experience Cloud** - Le compte externe **[!UICONTROL Adobe Experience Cloud]** est utilisé pour implémenter Adobe Identity Management Service (IMS) afin de se connecter à Adobe Campaign. En savoir plus sur le service Adobe Identity Management (IMS) dans [Connexion à Adobe Campaign](../start/connect.md#logon-to-ac).

* **Web Analytics** : compte externe **[!UICONTROL Web Analytics (Adobe Analytics)]** permettant de configurer le transfert de données d’Adobe Analytics vers Adobe Campaign. En savoir plus sur l’intégration Adobe Campaign - Adobe Analytics dans [Utilisation de Campaign et Adobe Analytics](../connect/ac-aa.md).

* **Adobe Experience Manager** : compte externe **[!UICONTROL AEM]** permettant de gérer le contenu de vos diffusions e-mail, ainsi que vos formulaires directement dans Adobe Experience Manager. En savoir plus sur l’intégration Adobe Campaign - Adobe Experience Manager dans [Utilisation de Campaign et Adobe Experience Manager](../connect/ac-aem.md).


## Comptes externes du connecteur CRM {#crm-external-accounts}

* **Microsoft Dynamics CRM** : compte externe **[!UICONTROL Microsoft Dynamics CRM]** permettant d’importer et d’exporter des données Microsoft Dynamics vers Adobe Campaign. En savoir plus sur l’intégration Adobe Campaign - Microsoft Dynamics CRM dans [Utilisation de Campaign et Microsoft Dynamics](../connect/ac-ms-dyn.md).

* **Salesforce.com** : compte externe **[!UICONTROL Salesforce CRM]** permettant d’importer et d’exporter des données Salesforce vers Adobe Campaign. En savoir plus sur l’intégration Adobe Campaign - Salesforce.com CRM dans [Utilisation de Campaign et SFDC](../connect/ac-sfdc.md).

## Comptes externes de transfert de données {#transfer-data-external-accounts}

Ces comptes externes peuvent être utilisés pour importer ou exporter des données vers Adobe Campaign à l’aide d’une activité de workflow **[!UICONTROL Transfert de fichier.]** Pour en savoir plus sur le **transfert de fichiers** dans les workflows, consultez [cette page](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=fr){target="_blank"}.

* **FTP et SFTP** : compte externe **FTP** permettant de configurer et de tester l’accès à un serveur en dehors d’Adobe Campaign. Pour configurer des connexions avec des systèmes externes tels que des serveurs SFTP ou FTP utilisés pour les transferts de fichiers, vous pouvez créer vos propres comptes externes.

  Pour ce faire, spécifiez dans ce compte externe l’adresse et les informations d’identification utilisées pour établir la connexion au serveur SFTP ou FTP.

  >[!NOTE]
  >
  >À partir de la version 8.5, vous pouvez désormais vous authentifier en toute sécurité à l’aide d’une clé privée lors de la configuration de votre compte externe SFTP. [En savoir plus sur la gestion des clés](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/key-management.html?lang=fr){target="_blank"}.

* **Amazon Simple Storage Service (S3)** - Le connecteur **AWS S3** peut être utilisé pour importer ou exporter des données vers Adobe Campaign à l’aide d’une activité de workflow **[!UICONTROL Transfert de fichier]**. Lors de la configuration de ce compte externe, vous devez fournir les détails suivants :

  * **[!UICONTROL Serveur du compte AWS S3]** : URL de votre serveur, sous la forme `<S3bucket name>.s3.amazonaws.com/<s3object path>`.

  * **[!UICONTROL ID de la clé d’accès AWS]** : découvrez comment trouver votre ID de clé d’accès AWS dans la [documentation Amazon](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

  * **[!UICONTROL Clé d&#39;accès secrète à AWS]** : apprenez à trouver votre clé d&#39;accès secrète à AWS en consultant la [documentation Amazon](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/){target="_blank"}.

  * **[!UICONTROL Région AWS]** : pour en savoir plus sur les régions AWS, consultez la [documentation Amazon](https://aws.amazon.com/fr/about-aws/global-infrastructure/regions_az/){target="_blank"}.

  * La case à cocher **[!UICONTROL Utiliser le chiffrement côté serveur]** vous permet de stocker votre fichier en mode chiffré dans S3. Apprenez à trouver l&#39;ID de clé d&#39;accès et la clé d&#39;accès secrète en consultant la [documentation Amazon](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

* **Stockage Blob Azure** : compte externe **Azure** pouvant être utilisé pour importer ou exporter des données vers Adobe Campaign à l’aide d’une activité de workflow **[!UICONTROL Transfert de fichier]**. Pour configurer le compte externe **Azure** afin de l&#39;utiliser avec Adobe Campaign, vous devez fournir les informations suivantes :

  * **[!UICONTROL Serveur]** : URL de votre serveur de stockage Azure Blob.

  * **[!UICONTROL Chiffrement]** : type de chiffrement : **[!UICONTROL Aucun]** ou **[!UICONTROL SSL]**.

  * **[!UICONTROL Clé d&#39;accès]** : apprenez à trouver votre **[!UICONTROL clé d&#39;accès]** en consultant la [documentation Microsoft](https://docs.microsoft.com/fr-fr/azure/storage/common/storage-account-keys-manage?tabs=azure-portal){target="_blank"}.

  >[!NOTE]
  >
  >Le stockage Blob Azure filtre les fichiers par préfixe de nom, et non par modèle. Un astérisque de fin (`*`) dans un masque de fichier est supprimé, ainsi `TEST_EXPORT_AZURE_*` correspond à tous les fichiers commençant par `TEST_EXPORT_AZURE_`. Les caractères après l’astérisque, comme dans `TEST_EXPORT_AZURE_*.csv`, ne sont pas pris en charge. [En savoir plus dans la documentation Microsoft](https://learn.microsoft.com/fr-fr/rest/api/storageservices/list-blobs){target="_blank"}.

* **Microsoft Fabric** - Le compte externe **Microsoft Fabric** vous permet d’importer et d’exporter des données entre Microsoft Fabric et Adobe Campaign à l’aide de l’activité de workflow **[!UICONTROL Transfert de fichier]**. Pour configurer cette intégration, fournissez les détails suivants :

  * **[!UICONTROL Serveur]** : URL de votre serveur de stockage Microsoft Fabric.

  * **[!UICONTROL ID de l’application]** : identifiant unique de l’application utilisé pour authentifier les ressources Microsoft Fabric et y accéder.

  * **[!UICONTROL Secret client]** : clé d’authentification ou mot de passe associé à l’application, requis pour se connecter en toute sécurité à Microsoft Fabric.
