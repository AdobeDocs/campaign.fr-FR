---
title: Notes de mise à jour de Campaign v8
description: Dernière version de Campaign v8
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 756c44a41a1e0020f33ea6690189d5b91140e861
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# Dernières versions {#latest-release}

Cette page répertorie les nouvelles fonctionnalités, les améliorations et les correctifs des **dernières versions** de Campaign v8 (console). Pour en savoir plus sur les publications, les versions et les mises à niveau de Campaign, consultez [cette page](upgrades.md). Les autres versions sont répertoriées dans la section Versions précédentes de cette documentation.

## Version 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>La version 8.10.1 est une version à disponibilité limitée (LA).

_26 Novembre 2026_

### Fonctionnalités {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **Filtrage des lectures de schéma lié** : les restrictions de lecture au niveau du schéma s’appliquent désormais également aux données accessibles par le biais de schémas liés, y compris les requêtes de workflow et les enrichissements. Auparavant, ces filtres s’appliquaient uniquement lorsque le schéma protégé était la dimension de requête principale. Cette fonctionnalité est désactivée par défaut. Pour l’activer sur une instance, créez l’option **FeatureFlag_XtkQuery_ApplySysFilterOnLinks** avec la valeur 1. (NEO-86385)

### Améliorations {#improvements-8-10-1}

* L’utilisation de la mémoire pour les chargements Amazon S3 a été réduite. Les données de chargement multipartie sont désormais diffusées directement à partir du disque au lieu d’être mises en mémoire tampon, ce qui empêche l’utilisation de la mémoire d’augmenter avec la taille du fichier exporté. (NEO-96666)
* L’exécution des campagnes a été améliorée. Les diffusions au fil de l’eau déjà lancées, faisant l’objet de reprises, suspendues ou annulées ne sont plus comptabilisées comme des traitements en cours d’exécution, ce qui évite des retards inutiles dans l’exécution de la campagne. (NEO-98699)

### Correctifs {#fixes-8-10-1}

* Correction d’un problème en raison duquel les recouvrements étaient manquants dans le rapport Position des clics pour les liens contenant des références de caractères HTML décimales. Le suivi et le comptage des clics n’ont pas été affectés. (NEO-95898)
