---
title: Réplication des données
description: Workflows techniques et réplication de données
feature: Workflows, FFDA
role: Developer
level: Intermediate
exl-id: 7b145193-d4ae-47d0-b694-398c1e35eee4
TQID: 'https://experienceleague.adobe.com/2twe2j5Hff6hTUPBos45bAKXOYP2YSVFGWyTJlvFuvI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '911'
ht-degree: 90%
---
# Réplication des données {#wf-data-replication}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez le fonctionnement des modes de réplication, des politiques et des workflows techniques pour que la base de données locale de Campaign et la base de données cloud soient synchronisées dans un déploiement Enterprise (FFDA). Découvrez également comment forcer la réplication des données dans vos workflows et comment les files d’attente de réplication atténuent les problèmes de performances.

>[!ENDSHADEBOX]

## Principe

Dans le contexte d’un [déploiement Enterprise (FFDA)](enterprise-deployment.md), la réplication de données garantit que les deux bases de données, la base de données locale Campaign (PostgreSQL) et la base de données cloud ([!DNL Snowflake]), sont opérationnelles en parallèle et restent synchronisées en temps réel.

La base de données cloud ([!DNL Snowflake]) est optimisée pour gérer les lots de données volumineux, comme la mise à jour d’un million d’adresses. En revanche, la base de données locale de Campaign (PostgreSQL) est mieux adaptée aux opérations individuelles ou à petit volume, comme la mise à jour d’une adresse de contrôle unique. La synchronisation s’effectue automatiquement et de manière transparente en arrière-plan, en veillant à ce que les données de la base de données locale de Campaign (PostgreSQL) soient dupliquées dans la base de données cloud ([!DNL Snowflake]) en temps réel, ce qui permet de synchroniser les deux bases de données. La synchronisation des données implique des schémas, des tables et des données.

➡️ [Découvrir le fonctionnement de la réplication de données en vidéo](#video)

## Modes de réplication {#modes}

La réplication de données peut se produire dans différents modes en fonction du cas d’utilisation.

* La **réplication à la volée** gère les cas où la duplication en temps réel est essentielle. Elle repose sur des threads techniques spécifiques pour répliquer immédiatement les données dans des cas d’utilisation tels que la création d’une diffusion ou la mise à jour d’une adresse de contrôle.
* La **réplication planifiée** est utilisée lorsque la synchronisation immédiate n’est pas requise. La réplication planifiée utilise des [workflows techniques](#workflows) spécifiques qui s’exécutent toutes les heures pour synchroniser les données, comme les règles de typologie.

## Politiques de réplication

Les politiques de réplication définissent la quantité de données répliquées à partir d’une table de base de données locale Campaign (PostgreSQL). Ces politiques dépendent de la taille de la table et du cas d’utilisation spécifique. Certaines tables sont mises à jour de manière incrémentielle tandis que d’autres sont entièrement répliquées. Il existe trois principaux types de politiques de réplication :

* **XS** : cette politique est utilisée pour les tables de taille relativement petite. La table entière est répliquée en une seule fois. La réplication incrémentielle évite de répliquer à plusieurs reprises les mêmes données à l’aide d’un pointeur d’horodatage pour ne répliquer que les modifications récentes.
* **SingleRow** : cette politique ne reproduit qu’une ligne à la fois. Elle est généralement utilisée pour la réplication à la volée impliquant les objets Campaign actuels et les objets associés.
* **SomeRows** : cette politique est conçue pour répliquer un sous-ensemble limité de données à l’aide de définitions de requête ou de filtres. Elle est utilisée pour les tables plus volumineuses où une réplication sélective est nécessaire.

## Workflows de réplication {#workflows}

Campaign v8 s’appuie sur des workflows techniques spécifiques pour gérer la réplication planifiée des données. Ces workflows techniques sont disponibles à partir du nœud **[!UICONTROL Administration > Exploitation > Workflows techniques > Réplication FFDA complète]** de l&#39;explorateur Campaign. **Ils ne doivent pas être modifiés.**

Les workflows techniques exécutent des processus ou des traitements planifiés de manière régulière sur le serveur. La liste complète des workflows techniques est détaillée sur [cette page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows.html?lang=fr){target="_blank"}.

Les workflows techniques assurant la réplication des données sont les suivants :

| Workflow technique | Description |
|------|-----------|
| **[!UICONTROL Répliquer les tables de référence]** (ffdaReplicateReferenceTables) | Effectue une réplication automatique des tables intégrées qui doivent être présentes dans la base de données locale de Campaign (PostgreSQL) et la base de données cloud ([!DNL Snowflake]). Il est planifié pour s’exécuter toutes les heures, quotidiennement. Si le champ **lastModified** existe, la réplication se produit de manière incrémentielle. Dans le cas contraire, la table entière est répliquée. |
| **[!UICONTROL Répliquer les données d’évaluation]** (ffdaReplicateStagingData) | Réplique les données d’évaluation pour les appels unitaires. Il est planifié pour s’exécuter toutes les heures, quotidiennement. |
| **[!UICONTROL Déployer immédiatement FFDA]** (ffdaDeploy) | Effectue un déploiement immédiat dans la base de données cloud. |
| **[!UICONTROL Répliquer les données FFDA immédiatement]** (ffdaReplicate) | Réplique les données XS pour un compte externe donné. |

Si nécessaire, vous pouvez lancer manuellement la synchronisation des données. Pour ce faire, cliquez avec le bouton droit de la souris sur l’activité **Planificateur** et sélectionnez **Traitement anticipé de la (des) tâche(s)**.

Outre le workflow technique intégré **Répliquer les tables de référence**, vous pouvez forcer la réplication des données dans vos workflows à l’aide de l’une des méthodes suivantes :

+++Comment forcer la réplication des données

* Ajoutez une activité **Code JavaScript** spécifique avec le code suivant :

  ```javascript
  nms.replicationStrategy.StartReplicateStagingData("dem:sampleTable")
  ```

  ![Activité du code JavaScript avec le script nms.replicationStrategy.StartReplicateStagingData pour dem:sampleTable](assets/jscode.png)

* Ajoutez une activité **nlmodule** spécifique avec la commande suivante :

  ```bash
  nlserver ffdaReplicateStaging -stagingSchema -instance:acc1
  ```

  ![activité du module nlserver avec le paramètre ffdaReplicateStaging -stagingSchema -instance:acc1](assets/nlmodule.png)

+++

<br/>

>[!NOTE]
>
>La réplication à la volée est gérée par des threads techniques spécifiques plutôt que par des workflows. La configuration de ce mode est gérée dans le fichier serverConf.xml. Vous pouvez configurer serverConf.xml pour qu’il corresponde à des cas d’utilisation spécifiques, comme demander que les tables XS soient répliquées de manière incrémentielle plutôt qu’entièrement. Pour plus d’informations, contactez votre représentant ou représentante Adobe.

## API

Les API permettent la réplication des données personnalisées et prêtes à l’emploi de la base de données locale de Campaign (PostgreSQL) vers la base de données cloud ([!DNL Snowflake]). Ces API vous permettent de contourner les workflows prédéfinis et de personnaliser la réplication en fonction d’exigences spécifiques, telles que la réplication de tables personnalisées.

Exemple :

```javascript
var dataSource = "nms:extAccount:ffda";
var xml = xtk.builder.CopyXxlData(
    <params dataSource={dataSource} policy="xs">
        <srcSchema name="cus:recipient"/>
    </params>
);
```

## Files d’attente de réplication

Lorsque des volumes élevés de demandes de réplication se produisent simultanément, des problèmes de performances peuvent survenir dans la base de données cloud ([!DNL Snowflake]) en raison de verrous au niveau de la table lors des opérations de FUSION. Pour pallier ce problème, les workflows de réplication centralisés regroupent les requêtes en files d’attente.

Chaque file d’attente est gérée par un workflow technique, qui gère la réplication pour une table spécifique, exécutant les demandes en attente comme une seule opération de FUSION. Ces workflows sont déclenchés toutes les 20 secondes pour traiter les nouvelles demandes de réplication :

| Workflow technique | Description |
|------|-----------|
| **Répliquer la file d’attente nmsDelivery** (ffdaReplicateQueueDelivery) | File d’attente pour la table `nms:delivery`. |
| **Répliquer la file d’attente nmsDlvExclusion** (ffdaReplicateQueueDlvExclusion) | File d’attente pour la table `nms:dlvExclusion`. |
| **Répliquer la file d’attente nmsDlvMidRemoteIdRel** (ffdaReplicateQueueDlvMidRemoteIdRel) | File d’attente pour la table `nms:dlvRemoteIdRel`. |
| **Répliquer la file d’attente nmsTrackingUrl** (ffdaReplicateQueueTrackingUrl)<br/>**Répliquer la file d’attente nmsTrackingUrl simultanément** (ffdaReplicateQueueTrackingUrl_2) | Files d’attente simultanées pour la table `nms:trackingUrl`, utilisant deux workflows pour améliorer l’efficacité en traitant les requêtes en fonction de priorités différentes. |

## Tutoriel {#video}

Cette vidéo présente les concepts clés concernant les bases de données utilisées par Adobe Campaign v8, les raisons de la réplication des données, les données concernées par cette réplication et le fonctionnement du processus de réplication.

>[!VIDEO](https://video.tv.adobe.com/v/3416865?captions=fre_fr&quality=12)

D’autres tutoriels sur la console cliente Campaign v8 sont disponibles [ici](https://experienceleague.adobe.com/fr/docs/campaign-learn/tutorials/overview).
