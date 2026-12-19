---
title: Bonnes pratiques de sécurité de Campaign
description: Conseils de configuration sécurisée recommandés pour Campaign
feature: Privacy, PI
role: Developer
level: Beginner
exl-id: 1d593c8e-4b32-4902-93a7-7b18cef27cac
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/u-utzgRutjQjoInyMi2Ow2L2NXyx44P1ru1CLr5Ji5c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
subfeature_v2:
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '3364'
ht-degree: 56%
---
# Bonnes pratiques de sécurité de Campaign {#ac-security}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser la liste de contrôle de sécurité, gérer la confidentialité et le suivi, et appliquer les directives de gestion des accès et de codage afin d&#39;aligner votre configuration avec les valeurs par défaut sécurisées recommandées.

>[!ENDSHADEBOX]

Chez Adobe, nous prenons la sécurité de votre expérience digitale très au sérieux. Les bonnes pratiques de sécurité sont profondément ancrées dans nos processus internes de développement et d&#39;exploitation de logiciels ainsi que dans nos outils. Nos équipes transverses suivent scrupuleusement ces différentes règles afin d&#39;éviter les incidents, mais aussi de pouvoir les détecter et y répondre rapidement.

De plus, notre travail en collaboration avec des partenaires, des chercheurs de premier plan, des instituts de recherche en sécurité et d&#39;autres organisations du secteur nous aide à nous tenir informés des dernières menaces et vulnérabilités. Nous incorporons ainsi régulièrement des techniques de sécurité avancées à nos produits et services.

>[!NOTE]
>
>**Campaign v8 Managed Cloud Services :** l’infrastructure (réseau, serveur, TLS, correctifs) est gérée par Adobe. Cette page porte sur la configuration au niveau du client et de l’application que vous contrôlez : la gestion des accès, l’authentification, les paramètres d’instance, la protection des données, le codage et les pratiques opérationnelles.


## Liste de contrôle de sécurité {#security-checklist}

Utilisez cette liste de contrôle pour aligner votre configuration avec les valeurs par défaut sécurisées recommandées :

* [Gestion des accès](#access-management) : créez des groupes de sécurité, attribuez les droits appropriés, limitez l’utilisation par l’administrateur, un opérateur par utilisateur, vérifiez régulièrement
* [Authentification et session](#authentication-and-session) : utiliser Adobe IMS, politique d’identité forte, délai d’expiration de session
* [Sécurité de l’instance et du réseau](#instance-and-network-security) : place sur la liste autorisée IP, autorisations d’URL, clés GPG via le Panneau de Contrôle
* [Protection des données et des PII](#data-and-pii-protection) : HTTPS, restriction d’affichage des PII, restriction des mots de passe, protection des pages sensibles
* [Instructions de codage](#coding-guidelines) : aucun secret codé en dur, validation de l’entrée, SQL paramétré, captchas
* [Restriction des données](#data-restriction) : restreindre l’accès aux champs de mot de passe et de secret dans les comptes externes
* [Opérationnel et conformité](#operational-and-compliance) : effectuez régulièrement une comparaison avec cette ligne de base et utilisez le journal d’audit

### Où trouver ces conseils ? {#public-guidance}

Actuellement, Adobe Campaign ne fournit pas de conseils de configuration sécurisée recommandés dans un format lisible par machine. Vous pouvez utiliser la documentation suivante pour comparer vos paramètres actuels aux paramètres sécurisés par défaut recommandés :

* **Cette page** - [Bonnes pratiques de sécurité de Campaign](#ac-security) (liste de contrôle et sections détaillées)
* **[Paramètres de Campaign (FAQ)](../start/campaign-faq-comprehensive.md#settings)** - Comparez les paramètres aux paramètres sécurisés par défaut recommandés
* **[Module complémentaire de sécurité amélioré](enhanced-security.md)** - Intégration CMK sécurisée et tunneling VPN sécurisé
* **[Prise en main des autorisations](../start/gs-permissions.md)** - Accès et profils de produits
* **[Limitation de l&#39;affichage des PII](../dev/restrict-pi-view.md)** - Limitation de l&#39;accès aux champs sensibles
* **[Instructions d’implémentation](../start/implement.md)** - Sécurité et confidentialité avant de commencer

## Confidentialité

Pour gérer correctement la confidentialité et les données personnelles, travaillez dans le cadre des législations applicables aux zones géographiques où vous intervenez. Les fonctionnalités d’Adobe Campaign vous aident à vous conformer aux réglementations répertoriées dans la section [Gestion des demandes d’accès à des informations personnelles dans Campaign](../start/privacy.md)

### Confidentialité d&#39;Adobe Experience Cloud {#experience-cloud-privacy}

Adobe Campaign fait partie des solutions Adobe Experience Cloud. La façon dont la confidentialité est gérée dans Campaign obéit aux principes généraux d’Experience Cloud, tels que :

* **Informations collectées lors de l&#39;utilisation d&#39;Adobe Experience Cloud**

  En tant que société utilisant les solutions Adobe Experience Cloud, vous choisissez les informations à collecter et à envoyer à votre compte Adobe Experience Cloud. Parmi les types d&#39;informations pouvant être collectées, citons les activités de navigation sur le Web, les adresses IP, les informations de localisation des appareils mobiles, les taux de succès des campagnes, les articles achetés ou placés dans un panier, etc.

  >[!NOTE]
  >
  >Comme pour tous les produits Adobe, Campaign collecte des informations relatives aux utilisateurs d&#39;applications et de sites web. Pour plus d’informations, consultez la [Politique de confidentialité d&#39;Adobe](https://www.adobe.com/fr/privacy/policy.html).

* **Modalités de collecte des informations dans Adobe Experience Cloud**

  * Les solutions Adobe Experience Cloud utilisent des cookies et des technologies similaires, telles que les balises web (également appelées pixels), pour vous permettre de collecter des informations. Pour plus d’informations sur les cookies et les fonctionnalités de tracking avec Adobe Campaign, consultez [Fonctionnalités de tracking](#tracking-capabilities).
  * Vous pouvez également utiliser les technologies Adobe Experience Cloud dans vos applications mobiles. Pour plus d’informations sur l’envoi de diffusions mobiles avec Campaign, consultez [canal SMS](../send/sms/sms-channel.md) et canal d’application mobile.

* **Choix de confidentialité de vos utilisateurs concernant votre utilisation d’Adobe Experience Cloud**

  Adobe vous demande de fournir les politiques de confidentialité de vos clients, décrivant :

  * Vos pratiques de confidentialité en rapport avec Adobe Experience Cloud
  * La manière dont les utilisateurs peuvent définir leurs préférences pour la collecte ou l&#39;utilisation de leurs informations en rapport avec Adobe Experience Cloud

Pour plus d’informations sur la confidentialité dans Adobe Experience Cloud, consultez [cette page](https://www.adobe.com/fr/privacy/marketing-cloud.html).

## Données personnelles et personnes concernées {#personal-data}

Pour la gestion des informations personnelles, il est important de définir les données à traiter avec soin et par qui.
* **Les données personnelles** sont des informations qui permettent d&#39;identifier directement ou indirectement un individu vivant.
* Les **données personnelles sensibles** sont des informations relatives à l’origine, aux points de vue politiques, aux croyances religieuses, aux antécédents criminels, aux informations génétiques, aux données sur la santé, aux préférences sexuelles, aux renseignements biométriques, ainsi qu’à l’appartenance syndicale.

Lors de l’intégration de Campaign à d’autres solutions [!DNL Adobe CX Enterprise] où les audiences peuvent être transférées d’un système à un autre, comme [Adobe Analytics](../connect/ac-aa.md), [Audiences Experience Cloud](../start/shared-audiences.md), Campaign Standard, ou avec d’autres solutions par l’intermédiaire de [Connecteur CRM](../../automation/workflow/crm-connector.md), vous devez veiller à la protection des données personnelles.

Les [principaux règlements](#privacy-regulations) se réfèrent de la manière suivante aux différentes entités chargées des données :

* Un **contrôleur de données** est l&#39;autorité qui détermine les moyens et les objectifs de la collecte, de l&#39;utilisation et du partage des données personnelles.

* Un **responsable du traitement des données** est un individu ou une partie qui collecte, utilise ou partage des données personnelles selon les instructions du contrôleur de données.

* Un **titulaire de données** est une personne vivante dont les données à caractère personnel sont collectées, utilisées ou partagées et qui peut être identifiée, directement ou indirectement, par référence à ces données à caractère personnel.

Ainsi, en tant qu’entreprise qui collecte et partage des données personnelles, vous êtes le contrôleur de données, vos clients sont les titulaires de données et Adobe Campaign agit comme un responsable du traitement des données lors du traitement des données personnelles des clients selon vos instructions. Notez qu’en tant que contrôleur de données, il vous appartient de gérer les relations avec les titulaires de données, par exemple lors de la gestion des [demandes d’accès à des informations personnelles](#privacy-requests).

### Scénario d’utilisation {#use-case-scenario}

Pour illustrer l’interaction entre les différentes personnes, voici un exemple général de cas d’utilisation d’expérience client de RGPD de haut niveau.

Dans cet exemple, une compagnie aérienne est le client Adobe Campaign. Cette société est le **contrôleur de données** et tous les clients de la compagnie aérienne sont **titulaires de données**. Dans ce cas particulier, Laura est une cliente de la compagnie aérienne.

Voici les différentes personnes utilisées dans cet exemple :

* **Laura** est la **titulaire de données**. Elle reçoit les messages de la compagnie aérienne. Laura voyage peut-être fréquemment, mais elle peut décider à un moment donné de ne pas recevoir de publicité personnalisée ou de messages marketing de la part de la compagnie aérienne. Elle demandera à la compagnie aérienne (selon leur processus) de supprimer son numéro de vol fréquent.

* **Anne** est le **contrôleur de données** de la compagnie aérienne. Elle reçoit la demande de Laura, récupère les identifiants utiles requis pour identifier la personne titulaire de données et soumet la demande dans Adobe Campaign.

* **Adobe Campaign** est le **responsable du traitement des données**.

![Flux de demande d&#39;accès à des informations personnelles : Laura envoie une demande, Anne interroge Adobe Campaign, les résultats sont renvoyés, puis Anne répond à Laura](assets/privacy-gdpr-flow.png)

Voici le flux général de ce cas pratique :

1. La **titulaire de données** (Laura) envoie une demande RGPD au **contrôleur de données**, par le biais d’un e-mail, de l’assistance clientèle ou d’un portail web.

1. Le **contrôleur de données** (Anne) transmet la demande RGPD à Campaign via l’interface ou à l’aide d’une API.

1. Lorsque la personne **responsable du traitement des données** (Adobe Campaign) reçoit les informations, elle traite la demande RGPD et envoie une réponse ou un accusé de réception à la personne en charge du **contrôle des données** (Anne).

1. Le **contrôleur de données** (Anne) examine ensuite les informations et les renvoie au **titulaire de données** (Laura).

## Acquisition de données {#data-acquisition}

Adobe Campaign vous permet de collecter des données, y compris des informations personnelles et sensibles. Il est donc essentiel de recevoir et surveiller le consentement de vos destinataires.

* Demandez toujours aux destinataires d&#39;accepter de recevoir des communications. Pour ce faire, continuez à honorer les demandes d&#39;opt-out le plus rapidement possible et vérifiez le consentement par le biais d&#39;un processus de double opt-in. Pour plus d&#39;informations à ce sujet, voir [Créer un formulaire d&#39;abonnement avec double opt-in](../dev/web/use-cases-web-forms.md).
* N&#39;importez pas de listes frauduleuses et utilisez des adresses de contrôle pour vérifier que votre fichier client n&#39;est pas utilisé de façon frauduleuse. Pour plus d&#39;informations, consultez la section [Adresses de contrôle](../configuration/seed-addresses.md).
* Grâce à la gestion des droits et du consentement, vous pouvez tracker les préférences de vos destinataires et gérer les données correspondantes et les utilisateurs de votre organisation qui peuvent y accéder. Pour plus d’informations, consultez la section [Consentement, conservation des données et rôles](#consent).
* Faciliter et gérer les demandes d&#39;accès à des informations personnelles de vos destinataires. Pour plus d&#39;informations, consultez la section [Demandes d&#39;accès à des informations personnelles](#privacy-requests).

## Gestion de la confidentialité {#privacy-management}

La gestion de la confidentialité fait référence à tous les processus et outils qui peuvent vous aider à vous conformer aux règlements sur la confidentialité (RGPD, CCPA, etc.).

Adobe Campaign vous propose divers ensembles de fonctionnalités dédiées à la gestion de la confidentialité :
* Gestion du consentement, conservation des données et rôles utilisateur. Voir [Consentement, conservation des données et rôles](#consent).
* Demandes d&#39;accès à des informations personnelles (droit d&#39;accès et droit à l&#39;oubli). Voir [Demandes d’accès à des informations personnelles](#privacy-requests).
* Droit d’opposition (opt-out) à la vente des informations personnelles (spécifique au règlement CCPA). Voir [Droit d&#39;opposition (opt-out) à la vente d&#39;informations personnelles (CCPA)](../start/privacy-ccpa.md).

Les cinq principales fonctionnalités proposées par Adobe Campaign pour s&#39;assurer de la préparation aux réglementations de confidentialité sont les suivantes : **Droit d&#39;accès**, **Droit de suppression**, **Gestion du consentement**, **Conservation des données** et **Gestion des droits**.

![Diagramme des cinq principales fonctionnalités de confidentialité d&#39;Adobe Campaign : droit d&#39;accès, droit de suppression, gestion du consentement, conservation des données et gestion des droits.](assets/privacy-gdpr-use-cases.png)

Les principales fonctionnalités de confidentialité de Campaign et un exemple des personnes impliquées sont présentées dans [Données personnelles et personnes](#personal-data).

### Règlements relatifs à la gestion de la confidentialité {#privacy-regulations}

Les fonctionnalités d’Adobe Campaign vous aident à respecter les règlements suivants :

* **Le RGPD** (Règlement général sur la protection des données) est une loi de l’Union européenne (UE) qui concerne la protection de la vie privée. Celui-ci harmonise et modernise les exigences en matière de protection des données pour les pays de l’UE.
* **Le CCPA** (California Consumer Privacy Act) fournit aux résidents de la Californie de nouveaux droits relatifs à leurs informations personnelles et impose des responsabilités en matière de protection des données à certaines entités qui exercent une activité en Californie.
* **Le PDPA** (Personal Data Protection Act) est une nouvelle loi sur la protection de la vie privée qui harmonise et modernise les exigences en matière de protection des données en Thaïlande.
* **La LGPD** (Lei Geral de Proteção de Dados) s’applique à toutes les sociétés qui collectent ou traitent des données personnelles au Brésil.
* **La LCAP** (Loi canadienne anti-pourriel) couvre tous les messages envoyés au Canada ou à l&#39;étranger, mais ne comprend pas les messages acheminés par le Canada.
* **Le VCDPA** (Virginia Consumer Data Protection Act) et le **CPA** (Colorado Privacy Act) s’appliquent à toutes les entreprises qui exercent une activité ou ciblent des résidents dans ces États.

Toutes ces législations s’appliquent aux clientes et aux clients Adobe Campaign qui détiennent des données de titulaires de données résidant dans les régions ou pays respectifs mentionnés ci-dessus.

### Consentement, conservation des données et rôles {#consent}

Depuis l’origine, Adobe Campaign dispose de fonctions importantes, essentielles pour la confidentialité :

* **Gestion du consentement** : grâce au processus de gestion des abonnements, vous pouvez gérer vos préférences de destinataires et déterminer quels destinataires ont choisi quel type d&#39;abonnement. Pour plus d’informations, consultez la section [À propos des abonnements](../../automation/workflow/subscription-services.md).
* **Conservation des données** : toutes les tables de journalisation standard natives comportent des périodes de rétention prédéfinies, limitant généralement le stockage de leurs données à 6 mois maximum. Il est possible de définir des périodes de conservation supplémentaires à l&#39;aide de workflows. Pour en savoir plus, contactez les consultants Adobe ou les administrateurs techniques.

  Vous trouverez ci-dessous les valeurs de conservation par défaut pour les tables natives. La configuration de la rétention est définie par les administrateurs techniques Adobe au cours de l’implémentation et les valeurs peuvent varier pour chaque implémentation, en fonction des besoins du client.

  * **Tracking consolidé** : 1 an
  * **Logs de diffusion** : 6 mois
  * **Logs de tracking** : 1 an
  * **Diffusions supprimées** : 1 semaine
  * **Rejets d&#39;imports** : 6 mois
  * **Profils des visiteurs** : 1 mois
  * **Propositions d&#39;offres** : 1 an
  * **Événements** : 1 mois
  * **Statistiques du traitement des événements** : 1 an
  * **Événements archivés** : 1 an
  * **Événements Pipeline ignorés** : 1 mois
  * **Rapports dynamiques** : 13 mois

  La fonctionnalité de workflow standard vous permet également de configurer des périodes de conservation pour n&#39;importe quelle table personnalisée.
* **Gestion des droits** : Adobe Campaign permet de gérer les droits affectés aux divers opérateurs Campaign par l’intermédiaire de différents rôles préconfigurés ou personnalisés. Vous pouvez ainsi gérer qui, dans votre entreprise, peut accéder à différents types de données, les modifier ou les exporter. Pour plus d&#39;informations, consultez la section [Prise en main des autorisations](../start/gs-permissions.md).

![Gestion des abonnements : les destinataires souscrivent aux abonnements que vous gérez dans Adobe Campaign.](assets/privacy-consent-management.png)

![Gestion des droits : les opérateurs se voient attribuer des rôles préconfigurés ou personnalisés qui contrôlent qui peut accéder aux données, les modifier ou les exporter.](assets/privacy-user-management.png)

### Demandes d&#39;accès à des informations personnelles {#privacy-requests}

Adobe Campaign dispose de fonctionnalités supplémentaires pour vous aider à vous préparer, en tant que contrôleur de données, à certaines demandes d’accès à des informations personnelles :

* Le **droit d’accès** permet au titulaire de données de demander au contrôleur de données si les données personnelles le concernant sont traitées ou non, et lorsqu’elles le sont, où et à quelles fins.

* Le **Droit à l’oubli** (demande de suppression) autorise le titulaire de données à demander au contrôleur de données d’effacer ses données personnelles.

Les demandes d’**accès** et de **suppression** sont présentées dans la section [Gestion des demandes d’accès à des informations personnelles dans Campaign](../start/privacy.md).

Les étapes d’implémentation pour créer ces demandes sont détaillées dans la section [Gestion des demandes d’accès à des informations personnelles dans Campaign](../start/privacy.md).

## Fonctionnalités de tracking {#tracking-capabilities}

### Cookies {#cookies}

Grâce à ses fonctionnalités de suivi, Adobe Campaign vous permet de suivre la navigation de vos destinataires de diffusion en utilisant trois types de cookies : un cookie de session et deux cookies permanents.

* Un cookie de **session** : le cookie **nlid** contient l&#39;identifiant de l&#39;email envoyé au contact (**broadlogId**) et l&#39;identifiant du modèle de message (**deliveryId**). Il est déposé lorsque le contact clique sur une URL contenue dans un e-mail envoyé par Adobe Campaign et permet de suivre son comportement sur le web. Ce cookie de session est effacé automatiquement à la fermeture du navigateur. Le contact a la possibilité d&#39;en interdire le dépôt en adaptant les paramètres de son navigateur.

* Deux cookies **permanents** :
  * Le cookie **UUID** (Universal Unique IDentifier) est partagé entre les solutions [!DNL CX Enterprise]. Il est défini une fois jusqu’à ce qu’il disparaisse du navigateur client lorsqu’une nouvelle valeur est générée. Ce cookie permet d&#39;identifier les utilisateurs qui interagissent avec les solutions [!DNL CX Enterprise] lorsqu&#39;ils visitent un site web. Il peut être déposé par une landing page (pour associer des activités de clients inconnues à un destinataire) ou par une diffusion. La description de ce cookie est disponible dans [cette page](https://experienceleague.adobe.com/docs/core-services/interface/ec-cookies/cookies-mc.html?lang=fr#ec-cookies).
  * Le cookie **nllastdelid** (introduit dans Campaign Classic 20.3) est un cookie permanent qui contient l&#39;identifiant **deliveryId** de la dernière diffusion d&#39;où l&#39;utilisateur a cliqué sur le lien. Ce cookie est utilisé - lorsque le cookie de session est manquant - pour identifier la table de tracking qui sera utilisée.

Des règlements, tels que le Règlement général sur la protection des données (RGPD), imposent aux entreprises d’obtenir l’accord des utilisateurs du site web avant d’installer des cookies.

* Les fenêtres de type pop-up sont à éviter car elles sont souvent bloquées par les navigateurs.

### Tracking des messages {#message-tracking}

Adobe Campaign vous permet de suivre les emails envoyés et le comportement de vos destinataires de diffusion : ouverture, clics sur des liens, désabonnements, etc. Pour plus d&#39;informations, consultez la section [À propos des messages](../start/gs-message.md).

Pour ce faire, ajoutez des liens suivis à vos messages afin de mesurer l’impact de votre diffusion et le comportement de la personne destinataire dans l’onglet Tracking du tableau de bord de diffusion. Les données de suivi sont interprétées dans le rapport des indicateurs de tracking. Pour en savoir plus sur le tracking, consultez [Prise en main du tracking des messages](../send/tracking.md).

### Tracking web {#web-tracking}

>[!AVAILABILITY]
>
>Le tracking web n’est pas disponible dans Campaign v8. En savoir plus sur les fonctionnalités non disponibles dans [Fonctionnalités non disponibles](../start/v7-to-v8.md#gs-unavailable-features).

## Protection des données et des PII {#data-and-pii-protection}

La configuration et le renforcement de la confidentialité sont des éléments clés en matière d&#39;optimisation de la sécurité. Suivez ces bonnes pratiques :

* **Utilisez HTTPS pour tous les points d’entrée** - Assurez-vous que tous les points d’entrée utilisés par Campaign (suivi, page miroir, applications web, API) sont diffusés via HTTPS.
* **Limiter l’affichage des PII** - Utilisez la [restriction d’affichage des PII](../dev/restrict-pi-view.md) afin que seuls les opérateurs autorisés puissent voir les champs sensibles (par exemple, e-mail, téléphone) dans les schémas et les écrans.
* **Restreindre l&#39;accès aux mots de passe chiffrés** - Restreignez l&#39;accès aux champs de mot de passe et de secret dans les comptes externes et autres schémas afin que seuls les administrateurs ou un ensemble minimal d&#39;opérateurs puissent les afficher. Consultez la section [Restriction des données](#data-restriction) ci-dessous.
* **Protéger les pages sensibles** - Restreindre l’accès aux pages miroir, aux applications web et aux landing pages qui affichent ou collectent des informations d’identification personnelles ; utiliser des autorisations d’opérateur et de dossier et, le cas échéant, des captchas et des consentements.

>[!NOTE]
>
>En tant qu’utilisateur ou utilisatrice Managed Cloud Services, Adobe vous accompagne dans l’implémentation de ces configurations dans votre environnement.

## Gestion des accès {#access-management}

La gestion des accès joue un rôle important dans le renforcement de la sécurité. Les bonnes pratiques principales sont les suivantes :

* **Créer suffisamment de groupes de sécurité** - Définissez des groupes d’opérateurs qui correspondent aux rôles et attribuez uniquement les droits dont chaque rôle a besoin.
* **Vérifiez que chaque opérateur dispose des droits d&#39;accès appropriés** - Appliquez le principe de moindre privilège ; évitez d&#39;accorder par défaut des droits d&#39;administration ou d&#39;autres droits étendus.
* **Évitez d&#39;utiliser l&#39;opérateur administrateur et d&#39;avoir trop d&#39;opérateurs dans le groupe administrateur** - Ne partagez pas le compte administrateur intégré ; créez un opérateur par utilisateur physique pour la responsabilité et l&#39;audit.
* **Un opérateur par utilisateur physique** - Ne partagez pas de comptes. Créez un opérateur Campaign (Adobe ID) par personne pour que les journaux d’audit et les logs soient attribuables.
* **Limiter les droits nommés à privilège élevé** - N’accorder **ADMINISTRATION**, **EXÉCUTION DE PROGRAMME** (createProcess) et **SQL** qu’à un petit nombre d’opérateurs de confiance ; documenter qui les possède et pourquoi.
* **Vérifier l’accès régulièrement** - Vérifiez régulièrement les opérateurs, les groupes d’opérateurs et les autorisations de dossier ; supprimez ou réduisez l’accès lorsque les rôles changent ou que des personnes quittent.
* **Utiliser les profils de produit de manière cohérente** - Préférez l’affectation d’utilisateurs aux profils de produit (groupes d’opérateurs) dans Admin Console ; veillez à la cohérence des noms (par exemple, `campaign - <instance> - <group>`). Voir [Prise en main des autorisations](../start/gs-permissions.md).
* **Accès au Panneau de Contrôle** - Dans Campaign v8, les profils de produit ou les droits nommés dont le nom contient « admin » peuvent accorder l’accès au Panneau de Contrôle Campaign. Évitez d’utiliser « admin » dans les noms de profil ou de groupe, sauf si ces utilisateurs doivent disposer d’un accès en Panneau de Contrôle.

En savoir plus sur les autorisations dans [Prise en main des autorisations dans Campaign v8](../start/gs-permissions.md).

## Authentification et session {#authentication-and-session}

* **Utiliser Adobe IMS** - Tous les utilisateurs doivent se connecter avec leur Adobe ID (IMS) ; ne vous fiez pas aux comptes de connexion/mot de passe hérités pour les opérateurs quotidiens.
* **Fiez-vous à une politique d&#39;identité et de mot de passe forte** - Utilisez Admin Console ou votre fournisseur d&#39;identité pour la politique d&#39;authentification multichamp et de mot de passe. Assurez-vous que seuls les utilisateurs autorisés sont affectés aux profils de produits Campaign.
* **Configurer le délai d&#39;expiration de la session** - Lorsqu&#39;il est configurable (par exemple, la console cliente), définissez un délai d&#39;expiration de session raisonnable et verrouillez l&#39;écran lorsque vous quittez la station de travail.

## Sécurité des instances et du réseau {#instance-and-network-security}

En tant qu’administrateur ou administratrice de produit Campaign v8, utilisez [le Panneau de Contrôle Campaign](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=fr){target="_blank"} pour gérer la sécurité au niveau de l’instance :

* **IP** - Gérez la liste autorisée IP pour l&#39;accès aux instances ; limitez-la aux réseaux connus (par exemple bureau, VPN) et évitez autant que possible les plages trop larges.
* **Autorisations d’URL** - Restreignez les autorisations d’URL aux domaines que votre instance doit appeler (API, tracking, services externes) pour réduire le risque d’utilisation abusive des requêtes côté serveur.
* **Clés GPG** - Si vous utilisez le chiffrement pour les transferts de fichiers ou d’autres cas d’utilisation, gérez les clés GPG par Panneau de Contrôle et faites-les pivoter en fonction de votre politique de sécurité.

## Instructions de codage {#coding-guidelines}

Lorsque vous effectuez des tâches de développement dans Adobe Campaign (workflows, Javascript, JSSP, autres), suivez toujours ces instructions :

* **Scripts** - Essayez d&#39;éviter le SQL brut ; utilisez des fonctions paramétrées au lieu de la concaténation de chaîne. Évitez l’injection SQL en ajoutant uniquement les fonctions SQL nécessaires à la liste autorisée de données.
* **Sécuriser le modèle de données** - Utilisez des droits nommés pour limiter les actions des opérateurs et ajouter des filtres système (sysFilter).
* **Ajout de captchas dans les applications web** - Ajoutez des captchas aux pages d’abonnement et aux pages de destination publiques.
* **Ne pas coder en dur les secrets** - Ne codez pas en dur les mots de passe, les clés API ou les jetons dans les workflows, JavaScript ou JSSP ; utilisez des comptes externes ou une configuration sécurisée.
* **Valider et assainir l’entrée** - Validez et assainissez l’entrée utilisateur dans les applications web et les paramètres de workflow pour réduire les risques d’injection et XSS.
* **Utilisez la liste autorisée pour SQL** - Lorsque l’exécution de SQL ou de script est requise, utilisez la liste autorisée pour les fonctions SQL autorisées et évitez de créer des requêtes à partir d’une entrée utilisateur via la concaténation de chaîne.

En savoir plus dans la [documentation d’Adobe Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/security-privacy/scripting-coding-guidelines.html?lang=fr#installing-campaign-classic){target="_blank"}.


## Personnalisation

Lorsque vous ajoutez des liens personnalisés à votre contenu, évitez toujours toute personnalisation dans la partie du nom d&#39;hôte de l&#39;URL afin d&#39;éviter des failles de sécurité potentielles. Les exemples suivants ne doivent jamais être utilisés dans tous les attributs d’URL &lt;`a href="">` ou `<img src="">` :

* `<%= url >`
* `https://<%= url >`
* `https://<%= domain >/path`
* `https://<%= sub-domain >.domain.tld/path`
* `https://sub.domain<%= main domain %>/path`

## Restriction des données {#data-restriction}

Vous devez vous assurer que les mots de passe chiffrés ne sont pas accessibles par une personne authentifiée disposant de privilèges restreints. Pour ce faire, il existe deux méthodes : restreindre l&#39;accès aux champs de mots de passe uniquement ou à l&#39;entité entière.

Cette restriction vous permet de supprimer des champs de mot de passe. Le compte externe reste toutefois accessible par tous les utilisateurs dans l’interface. En savoir plus dans [Limiter l&#39;affichage des PI](../dev/restrict-pi-view.md).

1. Accédez à **[!UICONTROL Administration]** > **[!UICONTROL Configuration]** > **[!UICONTROL Schémas de données]**.

1. Créez une **[!UICONTROL Extension d&#39;un schéma]**.

1. Sélectionnez **[!UICONTROL Compte externe]** (extAccount).

1. Dans le dernier écran, vous pouvez modifier le nouveau srcSchema afin de restreindre l&#39;accès à tous les champs de mots de passe :

   Vous pouvez remplacer l&#39;élément principal (`<element name="extAccount" ... >`) par :

   ```xml
   <element name="extAccount">
       <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
       <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
   
       <element name="s3Account">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="awsSecret"/>
       </element>
       <element name="wapPush">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
       </element>
       <element name="mms">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
       </element>
   </element>
   ```

   Le srcSchema étendu peut ressembler à ceci :

   ```xml
   <...>
       <element name="extAccount">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
   
           <element name="s3Account">
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="awsSecret"/>
           </element>
           <element name="wapPush">
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
           </element>
           <element name="mms">
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
           </element>
       </element>
   <...> 
   ```

   >[!NOTE]
   >
   >Vous pouvez remplacer `$(loginId) = 0 or $(login) = 'admin'` par `hasNamedRight('admin')` pour autoriser tous les utilisateurs disposant du droit admin à voir ces mots de passe.

## Opérationnel et conformité {#operational-and-compliance}

* **Comparer à la ligne de base sécurisée** - Comparez régulièrement vos groupes d’opérateurs, vos droits nommés et vos autorisations de dossiers aux recommandations de cette page (et, le cas échéant, du [module complémentaire de sécurité renforcée](enhanced-security.md)) pour vous aligner sur les valeurs par défaut sécurisées recommandées.
* **Utiliser le journal d’audit** - Utilisez le journal d’audit de Campaign pour apporter des modifications importantes (par exemple, workflows, diffusions, configuration des clés) ; conservez et examinez les journaux comme l’exige votre politique de conformité et de conservation.
