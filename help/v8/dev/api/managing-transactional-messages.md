---
title: Gestion des messages transactionnels
description: Découvrez comment gérer les messages transactionnels avec les API.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: 00d39438-a232-49f1-ae5e-1e98c73397e3
TQID: 'https://experienceleague.adobe.com/0JDPFM3PDI61vx3CPPveqw5Cta5AujFIngrbbD6V-tY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '784'
ht-degree: 76%
---
# Gestion des messages transactionnels {#managing-transactional-messages}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment envoyer un événement transactionnel avec l’API des messages transactionnels REST, définir l’en-tête et le corps de la requête et vérifier le statut de l’événement afin de pouvoir intégrer le déclenchement de l’événement dans votre site web.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Pour l’instant, les messages transactionnels à l’aide des API REST sont disponibles pour les canaux e-mail et SMS. Elle n’est disponible que pour les événements transactionnels (les données d’enrichissement ne sont disponibles que via la payload, comme dans Adobe Campaign V8).

Une fois que vous avez créé et publié un événement transactionnel, vous devez intégrer le déclenchement de cet événement dans votre site Web.

Par exemple, vous souhaitez qu’un événement de type « Abandon de panier » soit déclenché lorsque l’un de vos clients quitte votre site Web avant d’avoir acheté les produits de son panier. Pour ce faire, le développeur Web de votre site doit se servir de l’API REST des messages transactionnels.

1. Il exécute une requête selon la méthode POST, qui déclenche l’[envoi de l’événement transactionnel](#sending-a-transactional-event).
1. La réponse à la requête POST contient une clé primaire, qui permet au développeur d’exécuter une ou plusieurs requêtes par le biais d’une requête GET. Vous pouvez ensuite obtenir le [statut de l’événement](#transactional-event-status).

## Envoi d’un événement transactionnel {#sending-a-transactional-event}

L’événement transactionnel est envoyé via une requête POST avec la structure d’URL suivante :

```http
POST https://mc.adobe.io/<ORGANIZATION>/campaign/<transactionalAPI>/<eventID>
```

* **&lt;ORGANIZATION>** : votre ORGANIZATION ID personnel. Pour plus d&#39;informations, consultez la section [À lire absolument](must-read.md).

* **&lt;transactionalAPI>** : les points d’entrée (endPoints) de l’API des messages transactionnels.

  Le nom du point d’entrée de l’API des messages transactionnels dépend de la configuration de votre instance. Il correspond à la valeur &quot;mc&quot; suivie de votre identifiant d’organisation personnel. Prenons l’exemple de la société Geometrixx, dont l’identifiant d’organisation est &quot;geometrixx&quot;. Dans ce cas, la requête POST serait la suivante :

  `POST https://mc.adobe.io/geometrixx/campaign/mcgeometrixx/<eventID>`

* **&lt;eventID>** : type d’événement à envoyer. Cet identifiant est généré lors de la création de la configuration de l’événement

### En-tête de requête POST

La requête doit contenir un en-tête &quot;Content-Type: application/json&quot;.

Vous devez ajouter un jeu de caractères, par exemple **utf-8**. Cette valeur dépend de l’application REST utilisée.

```bash
-X POST \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>' \
-H 'Content-Type: application/json;charset=utf-8' \
-H 'Content-Length:79' \
```

### Corps de requête POST

Les données d’événement sont contenues dans le corps JSON POST. La structure de l’événement dépend de sa définition.

Il est possible d’ajouter les paramètres facultatifs suivants au contenu de l’événement pour gérer l’envoi de messages transactionnels liés à cet événement :

* **expiration** (facultatif) : après cette date, l’envoi de l’événement transactionnel sera annulé.
* **scheduled** (facultatif) : à partir de cette date, l’événement transactionnel sera traité et le message transactionnel sera envoyé.

>[!NOTE]
>
>Les valeurs des paramètres &quot;expiration&quot; et &quot;scheduled&quot; suivent le format ISO 8601. Ce format spécifie l’utilisation de la lettre majuscule &quot;T&quot; pour séparer la date et l’heure. Il peut toutefois être supprimé de l’entrée ou de la sortie pour une meilleure lisibilité.

### Paramètres du canal de communication

Selon le canal à utiliser, la payload doit contenir les paramètres ci-dessous :

* Canal e-mail : « mobilePhone »
* Canal SMS : « e-mail »

Si la payload ne contient que du « mobilePhone », le canal de communication SMS est déclenché. Si la payload ne contient que des « e-mails », le canal de communication par e-mail est déclenché.

L’exemple ci-dessous montre une payload dans laquelle une communication SMS sera déclenchée :

```bash
curl --location 'https://mc.adobe.io/<ORGANIZATION>/campaign/mcAdobe/EVTcartAbandonment' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--header 'Cache-Control: no-cache' \
--header 'X-Api-Key: <API_KEY>' \
--header 'Content-Type: application/json;charset=utf-8' \
--header 'Content-Length: 79' \
--data '
{
  "mobilePhone":"+9999999999",
  "scheduled":"2017-12-01 08:00:00.768Z",
  "expiration":"2017-12-31 08:00:00.768Z",
  "ctx":
  {
    "cartAmount": "$ 125",
    "lastProduct": "Leather motorbike jacket",
    "firstName": "Jack"
  }
}'
```

Si la payload comprend à la fois « email » et « mobilePhone », la méthode de communication par défaut est l’e-mail. Pour envoyer un SMS lorsque les deux champs sont présents, vous devez le spécifier explicitement dans la payload à l’aide du paramètre « wishedChannel ».

### Réponse à la requête POST

La réponse POST renvoie l’état de l’événement transactionnel au moment de sa création. Pour récupérer son état actuel (données de l’événement, statut de l’événement...), utilisez la clé primaire renvoyée par la réponse POST dans une requête GET :

`GET https://mc.adobe.io/<ORGANIZATION>/campaign/<transactionalAPI>/<eventID>/`

<br/>

***Exemple de requête***

Requête POST pour envoyer l’événement.

```bash
-X POST https://mc.adobe.io/<ORGANIZATION>/campaign/mcAdobe/EVTcartAbandonment \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>' \
-H 'Content-Type: application/json;charset=utf-8' \
-H 'Content-Length:79'

{
  "
  
  
  ":"test@example.com",
  "scheduled":"2017-12-01 08:00:00.768Z",
  "expiration":"2017-12-31 08:00:00.768Z",
  "ctx":
  {
    "cartAmount": "$ 125",
    "lastProduct": "Leather motorbike jacket",
    "firstName": "Jack"
  }
}
```

Réponse à la requête POST.

```json
{
  "PKey":"<PKEY>",
  "ctx":
  {
    "cartAmount": "",
    "lastProduct": "",
    "firstName": ""
  }
  "email":"",
  "scheduled":"2017-12-01 08:00:00.768Z",
  "expiration":"2017-12-31 08:00:00.768Z",
  "href": "mcAdobe/EVTcartAbandonment/<PKEY>",
  "serverUrl":" https://myserver.com ",
  "status":"pending",
  "type":""
}
```

### Statut de l’événement transactionnel {#transactional-event-status}

Dans la réponse, le champ &quot;status&quot; vous permet de savoir si l’événement a été traité ou non :

* **pending** : l’événement est en attente ; il se trouve dans cet état lorsqu’il vient d’être déclenché.
* **processing** : l’événement est en attente de diffusion ; il est transformé en message et ce message est envoyé.
* **paused** : le processus d’événement est en pause. L’événement n’est plus traité, mais il est conservé dans une file d’attente, dans la base de données Adobe Campaign.
* **processed** : l’événement a été traité et le message a bien été envoyé.
* **ignored** : l’événement a été ignoré par la diffusion, généralement lorsqu’une adresse est en quarantaine.
* **deliveryFailed** : une erreur de diffusion s’est produite pendant le traitement de l’événement.
* **routageFailed** : la phase de routage a échoué ; cette situation peut se produire, par exemple, lorsque le type d’événement spécifié est introuvable.
* **tooOld** : l’événement a expiré avant d’être traité ; cette situation peut se produire pour diverses raisons, par exemple lorsqu’un envoi échoue à plusieurs reprises (l’événement n’est plus à jour) ou lorsque le serveur ne peut plus traiter les événements après une surcharge.
