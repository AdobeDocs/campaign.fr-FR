---
title: Utilisation des triggers Campaign et Adobe Experience Cloud
description: Découvrez comment utiliser les triggers Campaign et Adobe Experience Cloud
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 46%
---
# Utilisation des triggers Campaign et Experience Cloud

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment passer en revue l’architecture des déclencheurs et les conditions préalables, puis créer un projet OAuth, ajouter ses informations d’identification dans Adobe Campaign et configurer le pipeline afin de pouvoir exécuter des actions marketing peu de temps après une action utilisateur.

>[!ENDSHADEBOX]

>[!NOTE]
>
>En tant qu’utilisateur ou utilisatrice Managed Cloud Services, [contactez Adobe](../start/campaign-faq-comprehensive.md#support) pour implémenter des déclencheurs Experience Cloud dans Campaign. Cette fonctionnalité ne fait pas partie des paramètres d’usine du produit.

Vous pouvez utiliser les triggers Experience Cloud afin de connecter des données entre Adobe Campaign et Adobe Analytics à l&#39;aide du pipeline. Le pipeline récupère les actions ou déclencheurs des utilisateurs de votre site web. Un abandon de panier est un exemple de déclencheur. Les déclencheurs sont traités dans Adobe Campaign pour envoyer des emails en temps quasi réel.

Les Triggers exécutent des actions marketing dans un court laps de temps à la suite de l’action d’un utilisateur. Le temps de réponse habituel est inférieur à une heure. Les Triggers permettent des intégrations plus agiles, puisque la configuration est minimale et qu’un tiers n’est pas impliqué. Ils prennent également en charge des volumes de trafic élevés sans affecter les performances des activités marketing : par exemple, l’intégration peut traiter un million de déclencheurs par heure.

Découvrez comment [créer un déclencheur Experience Cloud](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=fr){target="_blank"} et identifier, définir et surveiller les comportements critiques des consommateurs et consommatrices.

## Architecture de Triggers {#triggers-architecture}

Le processus en pipeline est toujours en cours d’exécution sur le serveur marketing Adobe Campaign. Il se connecte au pipeline, récupère les événements et les traite immédiatement.

![](assets/triggers_2.png)

Le processus en pipeline se connecte au Adobe CX Enterprise à l’aide d’un service d’authentification et envoie une clé privée. Le service d’authentification renvoie un jeton. Le jeton est utilisé pour l’authentification lors de la récupération des événements.

## Conditions préalables {#adobe-io-prerequisites}

Avant de commencer cette implémentation, vérifiez que vous disposez des éléments suivants :

* Un **identifiant d’organisation** valide : l’identifiant de l’organisation est l’identifiant unique dans le Adobe CX Enterprise, utilisé par exemple pour le service d’identification des visiteurs et l’authentification unique (SSO) IMS. [En savoir plus](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=fr){target="_blank"}
* Un **accès développeur** à votre organisation. La personne en charge de l’administration système de l’organisation doit suivre la procédure **Ajouter des développeurs à un profil de produit unique** présentée [dans cette page](https://helpx.adobe.com/fr/enterprise/using/manage-developers.html){target="_blank"} pour fournir aux développeurs l’accès au profil du produit `Analytics - {tenantID}` Adobe Analytics associé à Triggers.

## Étapes dʼimplémentation {#implement}

Pour implémenter Campaign et Experience Cloud Triggers, créez un projet OAuth, ajoutez ses informations d’identification dans Adobe Campaign et configurez le pipeline. Les étapes de configuration sont décrites dans la section [Configurer le pipeline](../integrations/configuring-pipeline.md).
