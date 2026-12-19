---
product: campaign
title: Gestion des données SQL
description: En savoir plus sur l’activité de workflow de gestion des données SQL
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: a1e08d57-0387-4802-b447-f6d9ad87072a
TQID: 'https://experienceleague.adobe.com/aQKYDkFnBDT-N-fFTRg8ggvxfjKOKBgE9dcuuh7L28k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 78%
---
# Gestion des données SQL{#sql-data-management}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment vérifier les conditions préalables, configurer l&#39;activité Gestion des données SQL et utiliser les exemples de script afin de pouvoir écrire vos propres scripts SQL pour créer et remplir des tables de travail.

>[!ENDSHADEBOX]

L&#39;activité **Gestion des données SQL** permet d&#39;écrire vos requêtes SQL pour créer et remplir les tables de travail.

## Conditions préalables requises {#prerequisites}

Avant de configurer l&#39;activité, vérifiez que les prérequis suivants sont remplis :

* L&#39;activité est disponible uniquement pour les sources de données distantes.
* Le schéma sortant doit exister dans la base de données et être lié à une base de données FDA.

## Remarques importantes {#important-notes}

À partir de la version 8.9.1, les activités de workflow **[!UICONTROL Code SQL]** et **[!UICONTROL Gestion des données SQL]** ont été améliorées afin de mieux protéger les bases de données PostgreSQL et de garantir le bon fonctionnement de vos workflows lorsque le code SQL personnalisé est exécuté à partir de Campaign.

En cas d&#39;erreur, deux solutions sont disponibles :

* Solution 1 — `XtkSecurity_FeatureFlag_SqlSensitive`
* Solution 2 — `XtkSecurity_SqlSensitive_Methods`

Consultez [Code SQL](sql-code-and-javascript-code.md#important-notes) pour plus de détails et de bonnes pratiques.

## Configuration de l&#39;activité Gestion des données SQL {#configuring-the-sql-data-management-activity}

1. Indiquez le **[!UICONTROL Libellé]** de l&#39;activité.
1. Sélectionnez le **[!UICONTROL Compte externe]** à utiliser, puis le **[!UICONTROL Schéma sortant]** associé à ce compte externe.

   >[!CAUTION]
   >
   >Le schéma sortant est fixe et ne peut pas être édité.

1. Ajoutez le script SQL.

   >[!CAUTION]
   >
   >Il incombe à la personne chargée de l’écriture du script SQL de s’assurer que celui-ci est fonctionnel et que ses références (noms de champs, etc.) sont conformes au schéma sortant.

   Si vous souhaitez charger un code SQL existant, sélectionnez l&#39;option **[!UICONTROL Le code SQL est contenu dans une entité stockée dans la base]**. Les scripts SQL doivent être créés et stockés dans le menu **[!UICONTROL Administration]** / **[!UICONTROL Paramétrage]** / **[!UICONTROL Scripts SQL]**.

   Sinon, saisissez ou effectuez un copier-coller du script SQL dans la zone dédiée.

   ![Activité de gestion des données SQL avec des destinataires de schéma sortant et un script SQL utilisant les noms des tables de transition entrantes](assets/sql_datamanagement.png)

   L&#39;activité permet d&#39;utiliser les variables suivantes dans le script :

   * **activity.tableName** : nom SQL de la table de travail sortante.
   * **task.incomingTransitionByName(&#39;name&#39;).tableName** : nom SQL de la table de travail associée à la transition entrante à utiliser (la transition est identifiée par son nom).

     >[!NOTE]
     >
     >La valeur (&#39;nom&#39;) correspond au champ **[!UICONTROL Nom]** des propriétés de la transition.

1. Si le script SQL contient déjà des commandes pour créer une table de travail sortante, désélectionnez l’option **[!UICONTROL Créer automatiquement une table de travail]**. Sinon, une table de travail est automatiquement créée lorsque le workflow est exécuté.
1. Cliquez sur **[!UICONTROL OK]** pour valider la configuration de l&#39;activité.

L’activité est désormais configurée. Elle est prête à être exécutée dans le workflow.

>[!CAUTION]
>
>Une fois l’activité exécutée, le nombre d’enregistrements de la transition sortante est fourni à titre indicatif uniquement. Il peut varier en fonction du niveau de complexité du script SQL.
>  
>Si lactivité est redémarrée, lintégralité du script est exécutée depuis le début, quel que soit le statut dexécution.

## Exemples de script SQL {#sql-script-samples}

>[!NOTE]
>
>Les exemples de script présentés dans cette section sont destinés à être exécutés sous PostgreSQL.

Le script suivant permet de créer une table de travail et d&#39;y insérer des données :

```
CREATE UNLOGGED TABLE <%= activity.tableName %> (
  iRecipientId INTEGER DEFAULT 0,
  sFirstName VARCHAR(100),
  sMiddleName VARCHAR(100),
  sLastName VARCHAR(100),
  sEmail VARCHAR(100)
);

INSERT INTO <%= activity.tableName %>
SELECT iRecipientId, sFirstName, sMiddleName, sLastName, sEmail
FROM nmsRecipient
GROUP BY iRecipientId, sFirstName, sMiddleName, sLastName, sEmail;
```

Le script suivant permet d&#39;effectuer une opération CTAS (CREATE TABLE AS SELECT) et de créer un index de table de travail :

```
CREATE TABLE <%= activity.tableName %>
AS SELECT iRecipientId, sEmail, sFirstName, sLastName, sMiddleName
FROM nmsRecipient
WHERE sEmail IS NOT NULL
GROUP BY iRecipientId, sEmail, sFirstName, sLastName, sMiddleName;

CREATE INDEX ON <%= activity.tableName %> (sEmail);

ANALYZE <%= activity.tableName %> (sEmail);
```

Le script suivant permet de fusionner deux tables de travail :

```
CREATE TABLE <%= activity.tableName %>
AS SELECT i1.sFirstName, i1.sLastName, i2.sEmail
FROM <%= task.incomingTransitionByName('input1').tableName %> i1
JOIN <%= task.incomingTransitionByName('input2').tableName %> i2 ON (i1.id = i2.id)
```
