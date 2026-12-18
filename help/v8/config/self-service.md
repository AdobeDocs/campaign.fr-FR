---
title: Panneau de contrôle Campaign
description: Prise en main du Panneau de contrôle Campaign
feature: Control Panel, Monitoring
role: Admin
level: Beginner
exl-id: b8aa89ac-19f4-4df3-9f36-860aca61bea3
TQID: 'https://experienceleague.adobe.com/cAHOzLoUPZ4sRNzKa1MYQg8E5zaBB3XuBdTxrSTBlPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 78%
---
# Panneau de contrôle Campaign {#ac-control-panel}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment accéder au Panneau de Contrôle Campaign et l&#39;utiliser pour gérer le protocole SFTP, surveiller les sous-domaines et les certificats, et gérer les paramètres d&#39;instance afin de pouvoir modifier les paramètres sans contacter Adobe.

>[!ENDSHADEBOX]

Le Panneau de contrôle Campaign accroît votre efficacité en tant qu’administrateur de produit Adobe Campaign, en vous permettant de gérer les paramètres et de suivre l’utilisation de chacune de vos instances. Dans son interface intuitive, vous pouvez facilement surveiller l&#39;utilisation des principales ressources ou effectuer certaines tâches administratives telles que l&#39;ajout d&#39;adresses IP à la liste autorisée, la surveillance de l&#39;espace de stockage SFTP, la gestion des clés, etc.

Principaux avantages :

* Modifiez rapidement et par vous-même les paramètres sans avoir à contacter Adobe.
* Configurez les paramètres en fonction de vos besoins métier à différents instants.
* Renforcez la sécurité en contrôlant les paramètres d&#39;accès au cas par cas.

Vous pouvez également utiliser le Panneau de Contrôle Campaign pour configurer les paramètres de votre instance, tels que les listes autorisées d’adresses IP, les autorisations d’URL et pour récupérer des informations sur votre instance.

En savoir plus dans la [documentation du Panneau de Contrôle Campaign](https://experienceleague.adobe.com/fr/docs/control-panel/using/control-panel-home.html?lang=fr){target="_blank"}.

## Comment accéder au Panneau de contrôle ? {#ac-control-panel-access}

Le Panneau de Contrôle est disponible directement depuis [!DNL Adobe CX Enterprise]. Il est accessible uniquement aux utilisateurs Admin.

>[!IMPORTANT]
>
>Par défaut, le panneau de contrôle est accessible aux administrateurs et administratrices appartenant au profil de produit « Administration ». Selon la configuration de votre organisation, le profil de produit peut être appelé différemment (« admin », « admins », « admin d’approbation », etc.). **Tout profil de produit contenant le mot « admin » dans son nom donne automatiquement accès au panneau de contrôle.**
>
>Examinez attentivement la dénomination de votre profil de produit pour vous assurer que seules les personnes autorisées ont accès au panneau de contrôle.

[Cliquez ici](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/accessing-control-panel.html?lang=fr){target="_blank"} pour plus d&#39;informations.

## FAQ sur le Panneau de contrôle {#ac-control-faq}

[Cliquez ici](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=fr#control-panel){target="_blank"} pour accéder à la FAQ sur le Panneau de contrôle Campaign.

## Gestion SFTP {#ac-control-sftp}

Dans le Panneau de contrôle, vous pouvez interagir avec tous les serveurs SFTP qui sont connectés aux instances Campaign auxquelles vous avez accès. Vous pouvez surveiller leur capacité de stockage, gérer l&#39;ajout des adresses IP à la liste autorisée et les clés SSH publiques. [Cliquez ici](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/about-sftp-management.html?lang=fr#sftp-management){target="_blank"} pour plus d&#39;informations.

## Sous-domaines et certificats {#ac-control-subdomain}

Découvrez comment surveiller vos sous-domaines et leurs certificats.

* [Surveillance de vos sous-domaines](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-subdomains.html?lang=fr){target="_blank"}
* [Configuration d’un nouveau sous-domaine](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=fr){target="_blank"}
* [Surveillance des certificats SSL de vos sous-domaines](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-ssl-certificates.html?lang=fr){target="_blank"}

## Suivi des performances

Le panneau de contrôle propose plusieurs fonctionnalités pour vous aider à surveiller vos instances et à garantir des performances optimales. [Cliquez ici](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/about-performance-monitoring.html?lang=fr){target="_blank"}

Pour Campaign v8 Managed Cloud Services, Adobe surveille également les processus d’infrastructure, de plateforme et logiciels en votre nom. En savoir plus sur la [surveillance gérée par Adobe](../start/monitor.md#adobe-cloud-monitoring).


## Paramètres des instances

Découvrez comment gérer les paramètres de votre instance Campaign dans le Panneau de Contrôle.
* [IP sur la liste autorisée](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/ip-allow-listing-instance-access.html?lang=fr){target="_blank"}
* [Autorisations d’URL](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/url-permissions.html?lang=fr){target="_blank"}
* [Détails de l’instance](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/instance-details.html?lang=fr){target="_blank"}
* [Gestion des clés GPG](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=fr){target="_blank"}
