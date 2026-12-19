---
product: campaign
title: Compresser et chiffrer des fichiers
description: Découvrez comment compresser et chiffrer les fichiers exportés, ainsi que décompresser et déchiffrer les fichiers importés dans les workflows Campaign
feature: Data Management, Encryption
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4596638c-d75a-4e07-a2d8-5befcaad3430
TQID: 'https://experienceleague.adobe.com/mnkVYu3ibG6yFi1Zd5q1b1-CnzdheG8xvmM8q92-8vQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d0dbac2b-cbd2-42b3-956e-60af02966728
    internal-label: Encryption
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1329'
ht-degree: 77%
---

# Compresser et chiffrer des fichiers {#compress-and-encrypt-files}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment compresser ou chiffrer des fichiers avant de les exporter et les décompresser ou les déchiffrer avant de les importer, de sorte que vous puissiez exporter des données vers un serveur SFTP dans un fichier chiffré et importer des données chiffrées dans un système externe.

>[!ENDSHADEBOX]

Adobe Campaign vous permet d’exporter des fichiers compressés ou chiffrés et d’importer des fichiers compressés ou chiffrés. Vous appliquez un post-traitement au fichier lorsque vous l’exportez, ou un pré-traitement avant de le charger.

## Conditions préalables requises {#prerequisites}

Pour compresser, décompresser, chiffrer ou déchiffrer des fichiers :

1. Utilisez le [Panneau de Contrôle](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=fr){target="_blank"} pour gérer vos clés GPG :

   * Pour **chiffrer** les données exportées, installez une paire de clés GPG pour votre instance. [En savoir plus](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=fr#encrypting-data){target="_blank"}
   * Pour **déchiffrer** les données importées, générez une paire de clés publique/privée. [En savoir plus](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=fr#decrypting-data){target="_blank"}

   >[!NOTE]
   >
   >Le Panneau de Contrôle est accessible uniquement aux utilisateurs administrateurs. Les étapes permettant d&#39;octroyer un accès administrateur à un utilisateur sont présentées sur [cette page](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=fr#discover-control-panel){target="_blank"}. [En savoir plus sur le Panneau de Contrôle](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html?lang=fr){target="_blank"}.

1. Contactez l’[Assistance clientèle d’Adobe](https://helpx.adobe.com/fr/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"} pour que les utilitaires nécessaires (GPG ou GZIP, par exemple) soient installés sur le serveur.

## Compresser ou chiffrer un fichier avant exportation {#zipping-or-encrypting-a-file}

Adobe Campaign vous permet d’exporter des fichiers compressés ou chiffrés. Lors de la définition d’un export par le biais d’une activité **[!UICONTROL Extraction (fichier)]**, vous pouvez définir une étape de post-traitement pour le compresser ou le chiffrer.

Vous pouvez ensuite utiliser des commandes ou du code dans l&#39;onglet **[!UICONTROL Script]** de l&#39;activité ou dans une activité **[!UICONTROL Code JavaScript]**. Le cas pratique ci-dessous présente un exemple.

**Rubriques connexes :**

* [Décompression ou déchiffrement d’un fichier avant importation](#unzipping-or-decrypting-a-file-before-processing)
* [Activité Extraction des données (fichier)](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=fr){target="_blank"}

### Cas d’utilisation : chiffrement et export de données à l’aide d’une clé installée sur le Panneau de contrôle {#use-case-gpg-encrypt}

Dans ce cas pratique, nous allons créer un workflow pour chiffrer et exporter des données à l&#39;aide d&#39;une clé installée sur le Panneau de contrôle.

![](assets/how-to-video.png) [Découvrez cette fonctionnalité en vidéo](#video-encrypt)

Les étapes pour traiter ce cas pratique sont les suivantes :

1. Générez une paire de clés GPG (publique/privée) à l’aide d’un utilitaire GPG, puis installez la clé publique sur le Panneau de contrôle. Les étapes détaillées sont disponibles dans la [documentation du Panneau de contrôle](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=fr#encrypting-data).

1. Dans Campaign, créez un workflow pour exporter les données et les chiffrer à l’aide de la clé privée installée via le Panneau de Contrôle. Pour ce faire, nous allons créer un workflow comme suit :

   ![](assets/gpg-workflow-encrypt.png)

   * Activité **[!UICONTROL Requête]** : dans cet exemple, nous voulons exécuter une requête pour cibler les données de la base de données que nous voulons exporter.
   * Activité **[!UICONTROL Extraction (fichier)]** : extrait les données dans un fichier.
   * Activité **[!UICONTROL Code JavaScript]**  : chiffre les données à extraire.
   * Activité **[!UICONTROL Transfert de fichier]** : envoie les données à une source externe (dans cet exemple, un serveur SFTP).

1. Configurez l&#39;activité **[!UICONTROL Requête]** pour qu&#39;elle cible les données de votre choix dans la base de données. Consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=fr){target="_blank"}.

1. Ouvrez l’activité **[!UICONTROL Extraction des données (fichier)]**, puis configurez-la selon vos besoins. Les concepts généraux de configuration de l’activité sont présentés dans la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=fr){target="_blank"}.

   ![](assets/gpg-data-extraction.png)

1. Ouvrez l&#39;activité **[!UICONTROL Code JavaScript]**, puis copiez-collez la commande ci-dessous pour chiffrer les données à extraire.

   >[!IMPORTANT]
   >
   >Veillez à remplacer la valeur d&#39;**empreinte** de la commande par l&#39;empreinte de la clé publique installée sur le Panneau de contrôle.

   ```
   var cmd='gpg ';
   cmd += ' --trust-model always';
   cmd += ' --batch --yes';
   cmd += ' --recipient fingerprint';
   cmd += ' --encrypt --output ' + vars.filename + '.gpg ' + vars.filename;
   execCommand(cmd,true);
   vars.filename=vars.filename + '.gpg'
   ```

   ![](assets/gpg-script.png)

1. Ouvrez l’activité **[!UICONTROL Transfert de fichier]**, puis spécifiez le serveur SFTP auquel vous souhaitez envoyer le fichier. Les concepts généraux de configuration de l’activité sont présentés dans la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=fr){target="_blank"}.

   ![](assets/gpg-file-transfer.png)

1. Vous pouvez maintenant exécuter le workflow. Une fois exécuté, les données ciblées par la requête sont exportées vers le serveur SFTP dans un fichier .gpg chiffré.

### Tutoriel vidéo {#video-encrypt}

Cette vidéo montre comment chiffrer des données à l’aide d’une clé GPG.

>[!VIDEO](https://video.tv.adobe.com/v/41327?captions=fre_fr&quality=12)

## Décompression ou déchiffrement d’un fichier avant importation {#unzipping-or-decrypting-a-file-before-processing}

Adobe Campaign permet d’importer des fichiers compressés ou chiffrés. Avant qu’un fichier puisse être lu dans une activité [Chargement de données (fichier)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=fr){target="_blank"}, vous pouvez définir une étape de prétraitement pour le décompresser ou le déchiffrer.

>[!IMPORTANT]
>
>Vous ne pouvez pas décompresser les fichiers compressés d’une taille supérieure à 4 Go.

Vous pouvez ensuite utiliser les commandes de prétraitement de votre choix dans vos workflows :

1. Ajoutez et configurez une activité **[!UICONTROL Transfert de fichier]** dans le workflow.
1. Ajoutez une activité **[!UICONTROL Chargement (fichier)]** et définissez le format de fichier.
1. Cochez l&#39;option **[!UICONTROL Inclure un pré-traitement du fichier]**.
1. Sélectionnez la commande de prétraitement à appliquer.
1. Ajoutez d&#39;autres activités pour gérer les données provenant du fichier.
1. Enregistrez et exécutez le workflow.

Le cas pratique ci-dessous présente un exemple.

**Rubriques connexes :**

* [Activité Chargement (fichier)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=fr){target="_blank"}.
* [Compresser ou chiffrer un fichier avant exportation](#zipping-or-encrypting-a-file)

### Cas d’utilisation : import de données chiffrées à l’aide d’une clé générée par le Panneau de contrôle {#use-case-gpg-decrypt}

Dans ce cas d’utilisation, nous allons créer un workflow afin d’importer des données chiffrées dans un système externe, à l’aide d’une clé générée dans le Panneau de contrôle.

![](assets/how-to-video.png) [Découvrez cette fonctionnalité en vidéo](#video-decrypt)

Les étapes pour traiter ce cas pratique sont les suivantes :

1. Utilisez le Panneau de contrôle pour générer une paire de clés (publique/privée). Les étapes détaillées sont disponibles dans la [documentation du Panneau de contrôle](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=fr#decrypting-data).

   * La clé publique sera partagée avec le système externe. Ce dernier l&#39;utilisera pour chiffrer les données à envoyer à Campaign.
   * Campaign utilisera la clé privée pour déchiffrer les données chiffrées entrantes.

   ![](assets/gpg_generate.png)

1. Dans le système externe, utilisez la clé publique téléchargée à partir du Panneau de Contrôle pour chiffrer les données à importer dans Campaign.

1. Dans Campaign, créez un workflow pour importer les données chiffrées et les déchiffrer à l’aide de la clé privée installée via le Panneau de Contrôle. Pour ce faire, nous allons créer un workflow comme suit :

   ![](assets/gpg_import_workflow.png)

   * Activité **[!UICONTROL Transfert de fichier]** : transfère le fichier d’une source externe vers Campaign. Dans cet exemple, nous voulons transférer le fichier depuis un serveur SFTP.
   * Activité **[!UICONTROL Chargement (fichier)]** : charge les données du fichier dans la base de données et le déchiffre à l’aide de la clé privée générée dans le Panneau de contrôle.

1. Ouvrez l’activité **[!UICONTROL Transfert de fichier]**, puis spécifiez le compte externe à partir duquel vous souhaitez importer le fichier .gpg chiffré.

   ![](assets/gpg_key_transfer.png)

   Les concepts généraux de configuration de l’activité sont présentés dans la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=fr){target="_blank"}.


1. Ouvrez l’activité **[!UICONTROL Chargement de données (fichier)]**, puis configurez-la selon vos besoins. Les concepts généraux de configuration de l’activité sont présentés dans la [documentation de Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=fr){target="_blank"}.

   Ajoutez une étape de prétraitement à l’activité pour déchiffrer les données entrantes. Pour ce faire, sélectionnez l’option **[!UICONTROL Inclure un pré-traitement du fichier]**, puis sélectionnez **[!UICONTROL Déchiffrer]** de la liste déroulante **[!UICONTROL Commande]** :

   ![](assets/gpg_load.png)

   >[!NOTE]
   >
   >Si des modifications sont nécessaires au niveau des commandes disponibles, vous pouvez accéder à [l’assistance clientèle d’Adobe](https://helpx.adobe.com/fr/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html) pour ajuster les paramètres preProcessCommand.

1. Cliquez sur **[!UICONTROL OK]** pour valider la configuration de l&#39;activité.

1. Vous pouvez maintenant exécuter le workflow. Une fois exécuté, vous pouvez vérifier dans les logs de workflow que le déchiffrement a été effectué et que les données du fichier ont été importées.

   ![](assets/gpg_run.png)

### Tutoriel vidéo {#video-decrypt}

Cette vidéo montre comment utiliser une clé GPG pour déchiffrer des données.

>[!VIDEO](https://video.tv.adobe.com/v/41358?captions=fre_fr&quality=12)
