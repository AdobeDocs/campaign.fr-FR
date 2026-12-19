---
title: Synchronisation des données des connecteurs CRM
description: Gérer les données entre Campaign et votre gestion de la relation client (CRM)
feature: Salesforce Integration, Microsoft CRM Integration
version: Campaign v8, Campaign Classic v7
role: Admin
level: Beginner
exl-id: 2a7ae88e-d47f-416b-84cd-986ab9be6aef
TQID: 'https://experienceleague.adobe.com/VhceB0hYF1J8cXouqmY3wgqYLkmVoBRFBVaIwa1VNr8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1663'
ht-degree: 83%
---
# Synchronisation des données entre Campaign et votre CRM {#data-synchronization}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment importer des objets de votre CRM avec l’index automatique, exporter des données vers votre CRM par lots et traiter les erreurs afin d’effectuer des exportations plus rapides et de démarrer le processus en toute sécurité en cas d’erreurs.

>[!ENDSHADEBOX]

La synchronisation des données entre Adobe Campaign et votre CRM est gérée par l’activité de workflow **Connecteur CRM**.

Par exemple, pour importer les données Microsoft Dynamics dans Adobe Campaign, créez un workflow du type suivant :

![Workflow d&#39;import MS Dynamics : activités Connecteur CRM, Enrichissement, Déduplication et Mise à jour des données en séquence](assets/ms-dyn-wf.png)

Ce workflow importe les contacts depuis Microsoft Dynamics, les synchronise avec les données Adobe Campaign existantes, déduplique les contacts et met à jour la base de données Adobe Campaign.

L&#39;activité **[!UICONTROL Connecteur CRM]** doit être paramétrée pour synchroniser les données.

![L&#39;activité Connecteur CRM est définie pour Importer depuis le CRM avec le CRM Microsoft Dynamics, l&#39;objet de contact et les champs distants](assets/crm-connector-ms-dyn.png)

Avec cette activité, vous pouvez effectuer les actions suivantes :

* Import depuis le CRM - [En savoir plus](#importing-from-the-crm)
* Export vers le CRM - [En savoir plus](#exporting-to-the-crm)
* Import des objets supprimés dans le CRM - [En savoir plus](#importing-objects-deleted-in-the-crm)
* Suppression d&#39;objets dans le CRM - [En savoir plus](#deleting-objects-in-the-crm)

![Liste des types de connecteurs CRM avec Import depuis le CRM, Export vers le CRM, Import des objets supprimés dans le CRM et Delete des objets](assets/crm-remote-op.png)

Sélectionnez le compte externe correspondant au CRM avec lequel vous souhaitez paramétrer une synchronisation puis choisissez l&#39;objet à synchroniser : comptes, opportunités, leads, contacts, etc.

![Liste d&#39;objets distants du connecteur CRM pour Salesforce CRM avec contact sélectionné](assets/crm-remote-obj.png)

La configuration de cette activité dépend ensuite du traitement à réaliser. Différentes configurations sont présentées ci-dessous.

## Import depuis le CRM {#importing-from-the-crm}

Pour importer des données depuis le CRM dans Adobe Campaign, vous devez réaliser un workflow du type :

![Workflow d&#39;import avec un connecteur CRM Utilisateurs, dossier Select, Mise à jour utilisateur et Enregistre les dernières activités de mise à jour utilisateur](assets/crm-wf-import.png)

1. Sélectionnez une opération de type **[!UICONTROL Import depuis le CRM]**.
1. Dans la liste déroulante **[!UICONTROL Objet distant]**, sélectionnez l’objet à importer. Cet objet correspond à l’une des tables créées dans Adobe Campaign lors de la configuration du connecteur.
1. Dans la section **[!UICONTROL Champs distants]**, indiquez les champs à importer.

   Pour ajouter un champ, cliquez sur le bouton **[!UICONTROL Ajouter]** de la barre d&#39;outils puis sur l&#39;icône **[!UICONTROL Editer l&#39;expression]**.

   Si nécessaire, modifiez le format des données dans la liste déroulante des colonnes **[!UICONTROL Conversion]**. Les types de conversion possibles sont détaillés dans la section [Format des données](#data-format).

   >[!CAUTION]
   >
   >L’identifiant de l’enregistrement dans le CRM est obligatoire pour relier les objets dans le CRM et dans Adobe Campaign. Il est ajouté automatiquement lorsque la zone est approuvée.
   >
   >La date de la dernière modification côté CRM est également requise pour permettre l&#39;import incrémental des données.

1. Vous pouvez filtrer les données à importer selon vos besoins. Pour ce faire, cliquez sur le lien **[!UICONTROL Modifier le filtre..]**.

   Dans l&#39;exemple suivant, Adobe Campaign n&#39;importera que les contact ayant eu une activité après le 1er novembre 2021.

   ![Boîte de dialogue Modifier le filtre avec la condition Dernière activité après le 12/01/2021 pour l&#39;import du connecteur CRM](assets/crm-task-import-filter.png)

   >[!CAUTION]
   >
   >Les limitations relatives aux modes de filtrage des données sont décrites dans [Filtrer les données](#filtering-data).

1. Sélectionnez l&#39;option **[!UICONTROL Utiliser l&#39;index automatique...]** pour gérer automatiquement la synchronisation incrémentale des objets entre le CRM et Adobe Campaign, selon la date de leur dernière modification.

   Pour plus d&#39;informations, consultez la section [Gérer les variables](#variable-management).

### Gérer les variables {#variable-management}

Activez l’option **[!UICONTROL Index automatique]** pour ne collecter que les objets modifiés depuis la dernière exécution de l’import.

![Utilisez la boîte de dialogue d&#39;index automatique avec l&#39;option Index automatique, le nom de l&#39;option et le champ Index LastReferencedate](assets/use-auto-index.png)

La date de la dernière synchronisation est stockée dans l&#39;option indiquée dans la fenêtre de paramétrage, par défaut : **LASTIMPORT_&lt;%=instance.internalName%>_&lt;%=activityName%>**.

>[!NOTE]
>
>Cette note s’applique uniquement à l’activité **[!UICONTROL Connecteur CRM]** générique. Pour les autres activités CRM, le processus est automatique.
>
>Cette option doit être créée et renseignée manuellement sous **[!UICONTROL Administration]** > **[!UICONTROL Plateforme]** > **[!UICONTROL Options]**. Il doit s’agir d’une option de texte et sa valeur doit correspondre au format suivant : **`yyyy/MM/dd hh:mm:ss`**.
> 
>Pour tout autre import, vous devez mettre à jour manuellement cette option.

Vous pouvez indiquer le champ CRM distant à prendre en compte pour identifier les modifications les plus récentes.

Par défaut, les champs suivants sont utilisés (dans l&#39;ordre indiqué) :

* Pour Microsoft Dynamics : **modifiedon**,
* Pour Salesforce.com : **LastModifiedDate**, **SystemModstamp**.

L’activation de l’option **[!UICONTROL Index automatique]** génère trois variables, qui pourront être utilisées dans le workflow de synchronisation, via une activité de type **[!UICONTROL Code JavaScript]**. Ces activités sont les suivantes :

* **vars.crmOptionName** : nom de l&#39;option contenant la date du dernier import.
* **vars.crmStartImport** : date de début (incluse) du dernier import de données.
* **vars.crmEndDate** : date de fin (exclue) du dernier import de données.

  >[!NOTE]
  >
  >Ces dates s’affichent au format suivant : **`yyyy/MM/dd hh:mm:ss`**.

### Filtrage des données {#filtering-data}

Afin d&#39;assurer un bon fonctionnement avec les différents CRM, les filtres doivent être créés selon les règles suivantes :

* Chaque niveau de filtrage ne peut utiliser qu&#39;un seul type d&#39;opérateur.
* L&#39;opérateur AND NOT n&#39;est pas supporté.
* Les comparaisons peuvent uniquement concerner des valeurs nulles (type « is empty »/« is not empty ») ou des nombres. Cela signifie que la valeur (colonne de droite) est évaluée et que le résultat de cette évaluation doit être un nombre. Les comparaisons de type JOIN ne sont donc pas prises en charge.
* Les données de la colonne Valeur sont évaluées en JavaScript.
* Les comparaisons de type JOIN ne sont pas supportées.
* L’expression dans la colonne de gauche doit être un champ. Elle ne peut pas être une combinaison de plusieurs expressions, un nombre, etc.

### Ordre de tri {#order-by}

Sous Microsoft Dynamics et Salesforce.com, vous pouvez trier les champs distants à importer, par ordre descendant ou ascendant.

Pour cela, cliquez sur le lien **[!UICONTROL Ordre de tri]** et ajoutez les colonnes dans la liste.

L&#39;ordre des colonnes dans la liste indique l&#39;ordre de tri :

![Classer par tri des boîtes de dialogue par niveau__c dans l&#39;ordre décroissant puis MailingCity](assets/crm-import-order.png)

### Identification des enregistrements {#record-identification}

Plutôt que d&#39;importer directement des éléments contenus (et éventuellement filtrés) dans votre CRM, vous pouvez utiliser une population calculée en amont dans le workflow.

Pour cela, sélectionnez l&#39;option **[!UICONTROL Utiliser la population calculée en amont]** et indiquez le champ contenant l&#39;identifiant distant.

Sélectionnez ensuite les champs à importer depuis la population entrante, comme dans l&#39;exemple ci-dessous :

![Connecteur CRM avec utiliser la population calculée en amont des champs sélectionnés et distants ID de compte et ID](assets/use-population-calc-upstream.png)

## Export vers le CRM {#exporting-to-the-crm}

Exportez les données Adobe Campaign dans votre CRM pour copier l’intégralité de son contenu dans votre base de données CRM.

Pour exporter des données vers votre CRM, créez un workflow du type suivant :

![Workflow d’exportation CRM : planificateur, requête sur les leads à exporter, connecteur MsCrm du lead exporté et leads de mise à jour](assets/crm-export-diagram.png)

1. Sélectionnez une opération de type **[!UICONTROL Exporter vers le CRM]**.
1. Accédez à la liste déroulante **[!UICONTROL Objet distant]** et sélectionnez l’objet à exporter. Cet objet correspond à l’une des tables créées dans Adobe Campaign lors de la configuration du connecteur.

   >[!CAUTION]
   >
   >La fonction d&#39;export de l&#39;activité **[!UICONTROL Connecteur CRM]** peut insérer ou mettre à jour des champs sur votre CRM. Pour activer les mises à jour des champs dans le CRM, spécifiez la clé primaire de la table distante. Si la clé est manquante, les données sont insérées, au lieu d&#39;être mises à jour.

1. Si vous devez effectuer des exports plus rapides, cochez l’option **[!UICONTROL Exportation par lots]**.

   ![Connecteur CRM défini sur Exporter vers le CRM avec l&#39;option Exporter par lots sélectionnée](assets/crm-export-batch.png)

1. Dans la section **[!UICONTROL Mapping]**, cliquez sur **[!UICONTROL Nouveau]** pour indiquer les champs à exporter et leur mapping dans votre CRM.

   Pour ajouter un champ, cliquez sur le bouton **[!UICONTROL Ajouter]** de la barre d&#39;outils puis sur l&#39;icône **[!UICONTROL Editer l&#39;expression]**.

   >[!NOTE]
   >
   >Si aucune correspondance n’est définie pour un champ, les valeurs ne peuvent pas être mises à jour : elles sont insérées directement dans votre CRM.

   Si nécessaire, modifiez le format des données dans la liste déroulante des colonnes **[!UICONTROL Conversion]**. Les types de conversion possibles sont détaillés dans la section [Format des données](#data-format).

   >[!NOTE]
   >
   >La liste des enregistrements à exporter et le résultat de l&#39;export sont enregistrés dans un fichier temporaire qui reste accessible jusqu&#39;à ce que le workflow soit terminé ou redémarré. Vous pouvez ainsi démarrer le processus en toute sécurité en cas d’erreur.

## Paramétrages additionnels {#additional-configurations}

### Sur le format des données saisies {#data-format}

Vous pouvez convertir à la volée le format des données lors de leur import depuis votre CRM ou lors de leur export vers votre CRM.

Pour cela, sélectionnez la conversion à appliquer dans la colonne correspondante.

![Champ distant CreatedDate avec la liste de conversion : par défaut, date uniquement, sans décalage horaire, copier/coller](assets/crm-task-import.png)

Le mode **[!UICONTROL par défaut]** applique une conversion automatique des données, qui correspond dans la plupart des cas à un copier/coller des données. Toutefois, la gestion des fuseaux horaires est appliquée.

Les autres conversions possibles sont les suivantes :

* **[!UICONTROL Date seulement]** : supprime les heures des champs de type Date + Heure.
* **[!UICONTROL Sans décalage]** : annule la gestion des fuseaux horaires appliquée dans le mode par défaut.
* **[!UICONTROL Copié/collé]** : utilise les données brutes comme des chaînes (pas de conversion).

### Traitement des erreurs {#error-processing}

Dans le cadre d&#39;un import ou d&#39;un export de données, vous pouvez appliquer un traitement spécifique aux erreurs et rejets. Pour ce faire, sélectionnez les options **[!UICONTROL Conserver les rejets dans un fichier]** et **[!UICONTROL Traiter les erreurs]** dans l’onglet **[!UICONTROL Comportement]**.

![Onglet Comportement du connecteur CRM avec Conserver les rejets dans un fichier et Traiter les erreurs sélectionnés](assets/crm-export-options.png)

Ces options ajoutent les transitions sortantes associées.

![Activité Connecteur CRM dans un workflow avec les transitions sortantes Erreur, OK, Refuser et Continuer](assets/crm-export-transitions.png)

Insérez ensuite les activités correspondantes afin de traiter les données. Par exemple, ajoutez une activité **Attente** et planifiez des reprises pour les erreurs.

La transition sortante **[!UICONTROL Rejet]** permet d&#39;accéder au schéma de sortie qui contient les colonnes spécifiques relatives aux codes et messages d&#39;erreur. Pour Salesforce.com, cette colonne est **errorSymbol** (symbole de l&#39;erreur, différent du code de l&#39;erreur), **errorMessage** (description du contexte de l&#39;erreur).

## Import d&#39;objets supprimés dans le CRM {#importing-objects-deleted-in-the-crm}

Vous pouvez importer des objets supprimés dans votre CRM vers Adobe Campaign.

1. Sélectionnez une opération de type **[!UICONTROL Import des objets supprimés dans le CRM]**.
1. Accédez à la liste déroulante **[!UICONTROL Objet distant]** et sélectionnez l’objet concerné par le processus. Cet objet correspond à l’une des tables créées dans Adobe Campaign lors de la configuration du connecteur.
1. Indiquez la période de suppression à prendre en compte dans les champs **[!UICONTROL Date de début]** et **[!UICONTROL Date de fin]** (dates incluses).

   >[!CAUTION]
   >
   >La période de suppression doit correspondre aux limites spécifiques à votre CRM. Par exemple, pour Salesforce.com, les éléments supprimés il y a plus de 30 jours ne peuvent pas être récupérés.

## Suppression d&#39;objets dans le CRM {#deleting-objects-in-the-crm}

Pour supprimer des objets dans votre CRM, vous devez indiquer la clé primaire des éléments distants à effacer.

L’onglet **[!UICONTROL Comportement]** vous permet d’activer le traitement des rejets. Cette option génère une seconde transition de sortie pour l’activité **[!UICONTROL Connecteur CRM]**. Voir à ce sujet la section [Traitement des erreurs](#error-processing).
