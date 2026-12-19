---
title: Modification de votre table de destinataires par défaut
description: Découvrez comment utiliser une table de destinataires personnalisée
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '698'
ht-degree: 32%
---
# Utilisation d’une table des destinataires personnalisée{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez quand utiliser une table de destinataires personnalisée afin d’éviter tout flux de mise à jour vers et depuis la base de données Campaign. Découvrez également comment configurer votre instance et quelles recommandations et limites s’appliquent.

>[!ENDSHADEBOX]

Adobe Campaign s’accompagne d’une table des profils native : nmsRecipient **.** Cette table comporte un certain nombre de champs prédéfinis et de tables faciles à étendre. En savoir plus sur cette table dans la [table des profils intégrée](datamodel.md#ootb-profiles).

L’extension de table native offre de la flexibilité, mais elle ne permet pas de supprimer certains champs ou liens inutilisés. Par conséquent, l’utilisation d’une table de destinataires personnalisée est une option qui peut s’avérer pratique lorsque votre modèle de données diffère considérablement de la structure de table de destinataires native Campaign, ou encore si vous disposez d’un grand nombre de profils.  Toutefois, cette méthode nécessite de prendre certaines précautions lors de son implémentation.

L’utilisation d’une table des destinataires personnalisée (ou externe) permet à Campaign de traiter les données d’une base de données externe sous la forme d’un ensemble de profils pour les diffusions. Il permet d’effectuer les opérations suivantes :

* Evitez tout flux de mise à jour vers et depuis la base de données Campaign : les données de cette table peuvent être mises à jour directement via le moteur de base de données qui l&#39;héberge.
* Laissez inchangés les processus qui opèrent sur la base de données existante.
* Utilisez une base de données de profils avec une structure différente de celle proposée en standard et diffusez-la aux profils enregistrés dans différentes tables avec des structures différentes à l’aide d’une seule instance.
* Évitez toute modification ou maintenance lors de la mise à jour de la base de données Campaign.
* Évitez la table des destinataires intégrée lorsque vous n&#39;avez pas besoin de la plupart de ses champs ou lorsque votre modèle de base de données n&#39;est pas centré sur les destinataires. Avec un grand nombre de profils, une table avec peu de champs est également plus efficace.

Pour comprendre le contenu présenté dans cette section, une bonne connaissance des principes de conception d’écrans et de schémas est nécessaire.

## Configurer votre instance {#configure-custom-recipient}

Les pages suivantes décrivent les points clés à connaître pour mapper vos tables dans Campaign, le paramétrage à appliquer pour exécuter des diffusions en fonction de n’importe quelle table et comment fournir aux utilisateurs des interfaces de requête aussi pratiques que celles disponibles avec la table des destinataires intégrée :

* [Caractéristiques du schéma](../configuration/schema-characteristics.md)
* [Mapping de ciblage](../configuration/target-mapping.md)
* [Configuration de l&#39;interface](../configuration/configuring-the-interface.md)
* [Adresses de contrôle](../configuration/seed-addresses.md)
* [Création de filtres](../configuration/creating-filters.md)
* [Création d’une liste de profils avec un workflow](../configuration/creating-a-profile-list-with-a-workflow.md)
* [Gestion des workflows](../configuration/managing-workflows.md)
* [Gérer des rapports](../configuration/managing-reports.md)

## Recommandations et limitations {#recommendations-and-limitations}

L’utilisation d’une table de destinataires personnalisée implique les limitations suivantes :

* Campaign ne prend pas en charge les schémas de destinataires multiples, appelés schémas de ciblage, liés aux mêmes schémas broadlog et/ou trackinglog. Leur prise en charge entraînerait des anomalies dans la réconciliation ultérieure des données.

  Le graphique ci-dessous décrit la structure relationnelle nécessaire pour chaque schéma de destinataire personnalisé :

  ![](assets/custom_recipient_limitation.png)

  Nous vous recommandons de procéder comme suit :

  * Dédier les schémas **[!UICONTROL nms:BroadLogRcp]** et **[!UICONTROL nms:TrackingLogRcp]** aux schémas **[!UICONTROL nms:Recipientschema]** prêts à l’emploi. Ces deux tables de log ne doivent pas être liées à une autre table de destinataires par défaut.
  * Définir des schémas broadlog et trackinglog personnalisés dédiés à chaque nouveau schéma de destinataires personnalisé. Cette opération peut être effectuée automatiquement lorsque vous configurez le mapping de ciblage. Voir [Mapping de ciblage](../configuration/target-mapping.md).

* Il n&#39;est pas possible d&#39;utiliser les **[!UICONTROL Services et Abonnements]** standards proposés dans le produit. L&#39;opération globale détaillée dans [cette section](../start/subscriptions.md) n&#39;est donc pas applicable.

* Le lien avec la table des **[!UICONTROL visiteurs]** n&#39;est pas opérationnel. Pour utiliser le module **[!UICONTROL Marketing des médias sociaux]**, vous devez configurer l’étape de stockage pour référencer la table appropriée. De même, lorsque vous utilisez des fonctions de référencement, vous devez adapter le modèle de transfert de message initial standard.

* Il n&#39;est pas possible d&#39;ajouter manuellement des profils dans une liste. La procédure décrite dans [cette section](../audiences/create-audiences.md) n&#39;est donc pas applicable sans configuration supplémentaire.

  >[!NOTE]
  >
  >Vous pouvez toujours créer des listes de destinataires à l&#39;aide de workflows. Voir [Créer une liste de profils avec un workflow](../configuration/creating-a-profile-list-with-a-workflow.md).

Vérifiez également les valeurs par défaut utilisées dans les différents paramétrages d&#39;usine : plusieurs adaptations doivent être apportées, selon les fonctionnalités utilisées. Par exemple :

* Certains rapports standard, en particulier ceux proposés par **Interaction** et les **Applications mobiles**, doivent être rédéveloppés. Voir [Gérer les rapports](../configuration/managing-reports.md).
* Les configurations par défaut de certaines activités de workflow font référence au tableau des destinataires standard (**[!UICONTROL nms:recipient]**). Modifiez ces configurations lorsque vous utilisez une table de destinataires externe. Voir [Gestion des workflows](../configuration/managing-workflows.md).
* Le bloc de personnalisation du **[!UICONTROL Lien de désinscription]** standard doit être adapté.
* Le mapping de ciblage des modèles de diffusion standard doit être modifié.
* Les formulaires V4 ne sont pas compatibles avec une table de destinataires externe : vous devez utiliser des applications web.