---
title: Module complémentaire de sécurité améliorée Campaign
description: Conseils de configuration sécurisée pour le module complémentaire de sécurité renforcée de Campaign
feature: Configuration
role: Developer
level: Experienced
exl-id: 7c586836-82e1-45fb-9c28-18361572e1fa
TQID: 'https://experienceleague.adobe.com/33R4OS8KQrMdktwwbwMUHJe5YG9gZbasiDwrcADS4f4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '837'
ht-degree: 85%
---
# Module complémentaire Campaign de sécurité améliorée {#enhanced-security}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer l&#39;intégration de la clé gérée par le client sécurisée et la création de tunnels pour le réseau privé virtuel sécurisé afin de rendre votre connexion réseau plus sécurisée et d&#39;améliorer la sécurité de vos ressources.

>[!ENDSHADEBOX]

Cette page fait partie des [conseils de configuration sécurisée recommandés](security.md#public-guidance) d’Adobe, accessibles au public, pour Campaign v8.

Pour sécuriser davantage votre connexion réseau et offrir une meilleure sécurité à vos ressources, [!DNL Adobe Campaign] fournit un nouveau module complémentaire de **Sécurité améliorée**.

Ce module complémentaire comprend deux fonctionnalités réseau :

* [Intégration de la clé sécurisée gérée par le client ou la cliente (CMK)](#secure-cmk-integration)

* [Tunnellisation du réseau privé virtuel (VPN) sécurisé](#secure-vpn-tunneling)

Ces fonctionnalités sont décrites ci-dessous.

Quelques mécanismes de sécurisation et limites en lien avec les fonctionnalités de sécurité améliorée sont répertoriés sur cette page. En outre, vous devez vous assurer que tous les cas d’utilisation de l’intégration sécurisée de CMK/de la tunnellisation du VPN sécurisé fonctionnent.

Une fois ces fonctionnalités implémentées, Adobe surveille les éléments suivants :

* La disponibilité de votre instance, et envoie une alerte si la clé n’est pas disponible.

* Les tunnels VPN, et procédez aux alertes en cas de problème.

## Intégration de la clé sécurisée gérée par le client ou la cliente {#secure-cmk-integration}

L’**intégration de la clé sécurisée gérée par le client ou la cliente (CMK)** vous permet de chiffrer des données inactives à l’aide de votre propre clé via votre compte Amazon Web Services (AWS).

Les clés gérées par le client ou la cliente sont des clés de service de gestion des clés (KMS) dans votre compte AWS que vous créez, possédez et gérez. Vous avez un contrôle total sur ces clés KMS et vous pouvez les utiliser pour chiffrer et déchiffrer des données. En vous rendant responsable de la génération et de la gestion des clés de chiffrement, cette fonctionnalité vous permet de mieux les contrôler, en offrant notamment l’option de révoquer une clé.

>[!CAUTION]
>
>Si vous révoquez une clé, vous devez avoir conscience des impacts que cela produit. [En savoir plus](#cmk-callouts)

Pour configurer l’intégration de CMK avec Campaign, procédez comme suit :

1. Connectez-vous à votre compte [Amazon Web Services (AWS)](https://aws.amazon.com/){target="_blank"}.

1. Générez une clé avec la rotation automatique activée à l’aide du service de gestion de clés (KMS) AWS. [Voici comment procéder](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html){target="_blank"}.

1. Appliquez la politique qui vous a été fournie par Adobe dans votre compte AWS, afin d’accorder l’accès à vos ressources. [En savoir plus](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-services.html){target="_blank"}. <!--link TBC-->

1. Partagez votre [Nom de ressource Amazon (clé ARN)](https://docs.aws.amazon.com/kms/latest/developerguide/find-cmk-id-arn.html){target="_blank"} avec [!DNL Adobe Campaign]. Pour ce faire, contactez votre représentant ou représentante Adobe.<!--or Adobe transition manager?-->

1. Créez et testez les règles Amazon EventBridge pour permettre la surveillance de vos clés par Adobe. &#x200B; [En savoir plus](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html){target="_blank"}.


### Mécanismes de sécurisation et limitations {#cmk-callouts}

Les mécanismes de sécurisation et limitations ci-après s’appliquent à l’intégration de CMK à Adobe Campaign v8 :

* Adobe ne fournit pas de compte [Amazon Web Services (AWS)](https://aws.amazon.com/){target="_blank"}. Vous devez disposer de votre propre compte AWS et le configurer pour générer et partager votre clé avec Adobe.

* Seules les clés du [Service de gestion de clés AWS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html){target="_blank"} (KMS) sont prises en charge. Aucune clé générée par le client ou la cliente en dehors du KMS ne peut être utilisée.

* Un temps d’arrêt est prévu lors de la première configuration. &#x200B;La durée du temps d’arrêt dépend de la taille de votre base de données.

* En tant que client ou cliente, vous détenez et devez conserver la clé. Vous devez contacter Adobe en cas de changement de la clé.

* Vous pouvez vérifier votre clé à l’aide d’[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html){target="_blank"} et la révoquer si nécessaire.

* Si vous révoquez, désactivez ou supprimez la clé, vos ressources et votre instance chiffrées deviennent inaccessibles jusqu’à ce que vous annuliez l’action correspondante.

  >[!CAUTION]
  >
  >Si vous désactivez la clé et que vous n’annulez pas cette action dans les 7 jours, votre base de données ne pourra être récupérée qu’à partir de la sauvegarde.
  >
  >Si vous supprimez la clé et que vous n’annulez pas cette action dans les 30 jours, toutes vos données seront définitivement supprimées et seront perdues.

## Tunnelisation du réseau privé virtuel sécurisé {#secure-vpn-tunneling}

La tunnellisation sécurisée de **Réseau privé virtuel (VPN)** est un VPN site à site qui fournit un accès sécurisé à vos données en transit sur un réseau privé, de vos locaux jusqu’à l’instance [!DNL Adobe Campaign].

<!--As it connects two networks together, it is a site-to-site VPN.-->

Afin de garantir une haute disponibilité, cette fonctionnalité utilise deux tunnels pour éviter toute panne en cas de problème sur un tunnel.

Trois cas d’utilisation sont pris en charge :

* Federated Data Access (FDA) via un VPN, pour accéder à votre base de données On-Premise à partir de l’instance Campaign via un VPN

* Connexion à l’instance via un VPN à partir d’un client épais

* Accès SFTP à l’instance via un VPN

>[!CAUTION]
>
>Les bases de données On-premise et Cloud sont prises en charge. [En savoir plus](#vpn-databases)

Pour garantir une utilisation correcte de cette fonctionnalité, suivez les instructions ci-dessous :

* Configurez le VPN de votre côté en fonction de la configuration du VPN côté Adobe.

* Gardez les deux tunnels actifs pour bénéficier d’une haute disponibilité.

* Surveillez le tunnel de votre côté.

* Vous devez être l’initiateur ou l’initiatrice du tunnel et vous aligner pour réinitialiser la connexion si le tunnel cesse de fonctionner.

* Configurez un mécanisme de reconnexion de votre côté en cas de déconnexion accidentelle.

### Bases de données et périphériques pris en charge {#vpn-databases}

Les bases de données On-Premise suivantes sont prises en charge :

* MySQL
* Netezza
* Oracle
* SAP HANA
* SQL Server
* Sybase
* Teradata
* Hadoop via HiveSQL
* PostgreSQL

Les bases de données cloud sont prises en charge. Reportez-vous à la [matrice de compatibilité](../start/compatibility-matrix.md#FederatedDataAccessFDA).

>[!NOTE]
>
>* Les connexions VPN à des tiers ou à des fournisseurs externes ne sont pas prises en charge.
>
>* Les VPN supplémentaires gérés par Adobe et les bases de données privées Cloud ne sont pas inclus.
