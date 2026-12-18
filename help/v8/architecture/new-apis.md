---
title: Nouvelles API de Campaign v8
description: Nouvelles API de Campaign v8
feature: Architecture, API, FFDA
role: Developer
level: Intermediate
exl-id: dd822f88-b27d-4944-879c-087f68e79825
TQID: 'https://experienceleague.adobe.com/QH0Vnh9hi9bHuaY16UTn26NkuIIsb04dyNMhzkrpVdQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '535'
ht-degree: 57%
---
# API de campagne FFDA spécifiques{#gs-new-api}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les API xtk.session.ingest et xtk.session.ingestExt dans un appel de workflow ou de SOAP pour insérer, mettre à jour ou supprimer des données afin de pouvoir gérer les données entre la base de données locale de Campaign et la base de données cloud dans un déploiement Enterprise (FFDA).

>[!ENDSHADEBOX]

Dans le contexte d’un [déploiement Grands comptes (FFDA)](enterprise-deployment.md), Campaign v8 est fourni avec deux nouvelles API pour gérer les données entre la base de données locale Campaign et la base de données cloud. Les conditions préalables à leur utilisation sont l&#39;activation du mécanisme d&#39;évaluation sur le schéma. [En savoir plus](staging.md)

* API d&#39;ingestion : **xtk.session.ingest**

  Cette API est dédiée uniquement à l&#39;insertion de données. [En savoir plus](#data-insert-api)

* API de mise à jour/suppression des données : **xtk.session.ingestExt**

  Cette API est utilisée pour mettre à jour ou supprimer des données. [En savoir plus](#data-update-api)

Un workflow intégré dédié synchronise les données dans la base de données cloud.

## Insérer les données{#data-insert-api}

L&#39;API **xtk.session.ingest** est réservée à l&#39;insertion de données uniquement. Aucune mise à jour/suppression.

### Insertion sans réconciliation{#insert-no-reconciliation}

**Dans un workflow**

Utilisez le code suivant dans une activité **Code JavaScript** pour insérer des données dans la base de données Cloud sans réconciliation :

```javascript
var xmlStagingSampleTable = <sampleTableStg
                                testcol1="testValue1"
                                testcol2="testValue2"
                                xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Une fois le workflow exécuté, la table d&#39;évaluation est alimentée comme prévu.

**À partir d&#39;un appel SOAP**

1. Obtenez le jeton d&#39;authentification.
1. Déclenchez l&#39;API. La payload est la suivante :

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:Ingest>
           <urn:sessiontoken>___xxxxxxx-xxxx-xxx-xxx-xxxxxxxxxxx</urn:sessiontoken>
           <urn:domDoc>
               <sampleTableStg
                   testcol1="Test Value 1 (from SOAP)"
                   testcol2="Test Value 2 (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:Ingest>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. L’UUID est renvoyé dans la réponse de SOAP :

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string">e1e7c8b3-6f79-44da-a72d-49ed0f73db2c</pstrSUuids>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Par conséquent, la table d&#39;évaluation est alimentée comme prévu.

![Contenu du tableau d&#39;exemple du schéma d&#39;évaluation (Staging) répertoriant quatre enregistrements avec les valeurs Test Col 1 et Test Col 2](assets/no-reconciliation.png)

### Insertion avec réconciliation

**Dans un workflow**

Utilisez le code suivant dans une activité **Code JavaScript** pour insérer des données dans la base de données Cloud avec réconciliation :

```javascript
var xmlStagingSampleTable = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue1"
                              testcol2="testValue2"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;         
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Une fois le workflow exécuté, la table d&#39;évaluation est alimentée comme prévu.

Le contenu de l&#39;exemple de table d&#39;évaluation du schéma d&#39;évaluation ![répertorie désormais six enregistrements, dont ABC12345 et ABDCD321](assets/with-reconciliation.png)


**À partir d&#39;un appel SOAP**

1. Obtenez le jeton d&#39;authentification.
1. Déclenchez l&#39;API. La payload est la suivante :

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
     <urn:Ingest>
        <urn:sessiontoken>___5e71f4bf-d38a-4ba8-ac15-35a958f7f138</urn:sessiontoken>
        <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                testcol1="Test Value 1 (from SOAP)"
                testcol2="Test Value 2 (from SOAP)"
                xtkschema="dem:sampleTableStg">
            </sampleTableStg>
        </urn:domDoc>
     </urn:Ingest>
    </soapenv:Body>
   </soapenv:Envelope>
   ```

1. Dans ce cas, l’UUID n’est pas renvoyé à la réponse, car il a été fourni dans la payload. La réponse est :

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string"/>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Par conséquent, la table d&#39;évaluation est alimentée comme prévu.

## Mise à jour ou suppression de données{#data-update-api}

L&#39;API **xtk.session.IngestExt** est optimisée pour la mise à jour/suppression des données. Pour insérer uniquement, préférez **xtk.session.ingest**. L&#39;insertion fonctionne lorsque la clé d&#39;enregistrement ne se trouve pas dans la table d&#39;évaluation.

### Insertion/mise à jour

**Dans un workflow**

Utilisez le code suivant dans une activité **Code JavaScript** pour mettre à jour les données de la base de données Cloud :

```javascript
var xmlStagingRecipient = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue A (updated)"
                              testcol2="testValue B (updated)"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
xtk.session.IngestExt(xmlStagingRecipient);
```

Une fois le workflow exécuté, la table d&#39;évaluation est mise à jour comme prévu.

![Contenu de la table d&#39;évaluation où l&#39;enregistrement ABC12345 affiche désormais testValue A (mise à jour) et testValue B (mise à jour)](assets/updated-data.png)

**À partir d&#39;un appel SOAP**

1. Obtenez le jeton d&#39;authentification.
1. Déclenchez l&#39;API. La payload est la suivante :

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:IngestExt>
           <urn:sessiontoken>___444cd168-a1e2-4fb6-a2a8-73be9f133489</urn:sessiontoken>
           <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                   testcol1="Test Value E (from SOAP)"
                   testcol2="Test Value F (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:IngestExt>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. La réponse SOAP est la suivante :

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestExtResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default"/>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Par conséquent, la table d&#39;évaluation est mise à jour comme prévu.

## Gestion des abonnements {#sub-apis}

La gestion des abonnements dans Campaign est décrite dans la section [Gérer les abonnements et les désabonnements dans Campaign](../start/subscriptions.md).

L&#39;insertion des données d&#39;abonnement et de désabonnement repose sur le [mécanisme d&#39;évaluation](staging.md) de la base de données locale de Campaign. Les informations sur les abonnés sont temporairement stockées dans des tables intermédiaires de la base de données locale. Le workflow de synchronisation envoie ces données de la base locale vers la base de données cloud. Par conséquent, les processus d&#39;abonnement et de désabonnement sont **asynchrones**. Les demandes d&#39;opt-in et d&#39;opt-out sont traitées toutes les heures par le biais d&#39;un workflow technique spécifique. [En savoir plus](replication.md#workflows)


**Rubriques connexes :**

* [JSAPI Campaign](https://experienceleague.adobe.com/fr/tools/campaign-api){target="_blank"}
