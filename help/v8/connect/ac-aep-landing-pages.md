---
title: Mettre à jour les profils Adobe Experience Platform à partir des landing pages Adobe Campaign
description: Découvrez comment synchroniser les landing pages Adobe Campaign et les attributs de profil Adobe Experience Platform.
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 565a1c8b-1930-4b43-bc11-ae517df077d6
TQID: 'https://experienceleague.adobe.com/LWOsfmxhIhhcbbXp6SXq2MLpejPdfipyOllm0SBmVAo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1235'
ht-degree: 78%
---
# Mettre à jour les profils Adobe Experience Platform à partir des landing pages Adobe Campaign {#ac-aep-lp}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer une connexion OAuth, une connexion Source d’API HTTP, des options d’authentification, des codes JavaScript et le workflow de page de destination afin de synchroniser facilement les données de profil entre les pages de destination et Adobe Experience Platform.

>[!ENDSHADEBOX]

L’intégration entre Adobe Campaign et Adobe Experience Platform permet de synchroniser facilement les données de profils entre vos landing pages Adobe Campaign et Adobe Experience Platform. Avec cette intégration, vous pouvez effectuer les actions suivantes :

* Récupérer les attributs de profil Adobe Experience Platform pour afficher les informations mises à jour sur les landing pages Adobe Campaign.
* Renvoyer à Adobe Experience Platform les attributs de profil mis à jour afin de mettre à jour les attributs correspondants en fonction des données renseignées et envoyées sur les landing pages.

Les principales étapes de configuration de cette intégration sont les suivantes :

<table>
<tr>
<td><img src="../assets/do-not-localize/icon-connection.svg" width="60px"><p><a href="#oauth">Configurer une connexion OAuth</a></p></td>
<td><img src="../assets/do-not-localize/icon-source.svg" width="60px"><p><a href="#source">Créer une connexion source d’API HTTP</a></p></td>
<td><img src="../assets/do-not-localize/icon-options.svg" width="60px"><p><a href="#xtk">Ajouter des options d’authentification dans Campaign</a></p></td>
<td><img src="../assets/do-not-localize/icon-javascript.svg" width="60px"><p><a href="#javascript">Ajouter des codes JavaScript dans Campaign</a></p></td>
<td><img src="../assets/do-not-localize/icon-workflow.svg" width="60px"><p><a href="#script">Configurer le workflow de la page de destination</a></p></td>
</table>

## Configurer une connexion OAuth {#oauth}

Les API Adobe Cloud Platform utilisent le protocole OAuth 2.0 pour l’authentification et l’autorisation. Pour connecter Adobe Experience Platform à Adobe Campaign à l’aide d’appels API, vous devez générer un jeton d’accès à l’aide de l’intégration OAuth créée dans Adobe Developer Console.

Pour ce faire, procédez comme suit :

1. Accédez à Adobe Developer Console.
1. Créez une nouvelle connexion API à l’aide du produit API Adobe Experience Platform. Les étapes détaillées pour obtenir un jeton d’accès OAuth 2.0 sont disponibles dans la section [Documentation Adobe Developer Console](https://developer.adobe.com/developer-console/docs/guides/authentication/Tools/OAuthPlayground/).
1. Une fois la connexion créée, accédez au menu **[!UICONTROL OAuth serveur à serveur]** et copiez les détails ci-dessous, qui sont requis dans Campaign pour l’authentification :

   * `CLIENT ID`
   * `CLIENT SECRET`
   * `ORGANIZATION ID`

   ![Projet Adobe Developer Console avec API Experience Platform et informations d’identification de serveur à serveur OAuth](assets/ac-lp-oauth.png){width="70%"}

Maintenant que votre connexion OAuth est configurée, créez et configurez une nouvelle connexion Source **[!UICONTROL API HTTP]** pour lier Adobe Campaign à Adobe Experience Platform.

## Créer une connexion source d’API HTTP {#source}

Une fois la connexion OAuth en place, l’étape suivante consiste à créer une connexion source d’**[!UICONTROL API HTTP]** dans Adobe Experience Platform. Cette connexion vous permet de diffuser des données vers Adobe Experience Platform à l’aide d’API. Procédez comme suit :

1. Accédez aux **[!UICONTROL Sources]** Adobe Experience Platform, recherchez la source **[!UICONTROL API HTTP]**, puis cliquez sur **[!UICONTROL Ajouter des données]**.

   ![Le catalogue des sources Experience Platform a recherché le http avec le bouton Ajouter des données de la source de l’API HTTP](assets/ac-lp-source.png){width="70%"}

1. Configurez la connexion selon vos besoins. Des informations détaillées sur la configuration d’une connexion API HTTP sont disponibles dans la section [Documentation sur les sources Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/streaming/http.html?lang=fr){target="_blank"}.

   À l’étape **[!UICONTROL Authentification]**, activez l’option **[!UICONTROL Activer l’authentification]** pour vous authentifier à l’aide du jeton d’accès généré précédemment via l’intégration OAuth.

   ![Étape Connecter le compte d’API HTTP avec le bouton (bascule) Activer l’authentification activé](assets/ac-lp-source-authentication.png){width="70%"}

1. Une fois la connexion source configurée, le point d’entrée en streaming s’affiche. Ce point d’entrée est requis pour ingérer des données dans Adobe Experience Platform.

   ![Page des détails de la source d’API HTTP avec le champ Point d’entrée de diffusion en continu en surbrillance](assets/ac-lp-endpoint.png){width="70%"}

   Vous pouvez également accéder à un exemple du format de données ingéré dans Adobe Experience Platform en ouvrant le nouveau flux de données créé à partir de l’onglet **[!UICONTROL Flux de données]**.

   ![Page du flux de données de l’API HTTP avec l’option Copier la payload du schéma mise en surbrillance](assets/ac-lp-schema.png){width="70%"}

Maintenant que la connexion à la source de l’API HTTP est configurée, vous devez ajouter des options spécifiques à Adobe Campaign pour activer la connexion à Adobe Experience Platform.

## Ajouter des options d’authentification à Adobe Campaign {#xtk}

Une fois la connexion à la source de l’API HTTP configurée, vous devez ajouter des options spécifiques à Adobe Campaign pour activer la connexion à Adobe Experience Platform. Vous pouvez le faire dans le menu Administration de Campaign ou lors de l’exécution de votre workflow de page de destination en ajoutant une activité **[!UICONTROL Code JavaScript]** spécifique.

Parcourez les onglets ci-dessous pour découvrir les deux méthodes :

>[!BEGINTABS]

>[!TAB Ajouter des options dans le menu Administration]

1. Accédez au menu **[!UICONTROL Administration]** > **[!UICONTROL Plateforme]** > **[!UICONTROL Options]**.
1. Ajoutez les options suivantes avec les valeurs correspondantes dans la console Adobe Developer Console :

   * IMS_CLIENT_ID = cryptString(CLIENT ID)
   * IMS_CLIENT_SECRET = cryptString(CLIENT SECRET)
   * IMS_ORG_ID = ORGANIZATION ID
   * IMS_CLIENT_API_KEY = cryptString(CLIENT ID)

   ![Liste des options de Campaign avec IMS_CLIENT_API_KEY, IMS_CLIENT_ID, IMS_CLIENT_SECRET et IMS_ORG_ID sélectionnés](assets/ac-lp-xtk.png){width="70%"}

   >[!NOTE]
   >
   >La fonction cryptString() est utilisée pour chiffrer vos données d’authentification.

>[!TAB Ajouter des options à l’aide d’une activité de code JavaScript]

Pour configurer automatiquement ces options lors de l’exécution de votre workflow de landing pages, ajoutez une activité de **[!UICONTROL code JavaScript]** à votre workflow avec le code ci-dessous. [Découvrez comment configurer une activité de code JavaScript](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/wf-activities/action-activities/sql-code-and-javascript-code#JavaScript-code){target="_blank"}.

Lors de l’exécution du workflow, les options sont automatiquement créées dans la console Campaign avec les valeurs fournies.

```javascript
loadLibrary("xtk:shared/nl.js");
loadLibrary("xtk:shared/xtk.js");
loadLibrary("xtk:shared/json2.js");
loadLibrary("xtk:common.js");

function setAuthCredentials()
{
setOption("IMS_CLIENT_ID", cryptString('CLIENT ID'));
setOption("IMS_CLIENT_SECRET", cryptString('CLIENT SECRET'));
setOption("IMS_ORG_ID", cryptString('ORGANIZATION ID'));
setOption("IMS_CLIENT_API_KEY", cryptString('CLIENT ID'));
}
```

>[!ENDTABS]

Maintenant que les options d’authentification sont configurées dans Campaign, vous devez créer des codes JavaScript personnalisés pour permettre la synchronisation des données entre Campaign et Adobe Experience Platform depuis votre page de destination.

## Ajouter des options à l’exécution du workflow {#javascript}

Pour permettre la synchronisation des données entre les landing pages et Adobe Experience Platform, des codes JavaScript personnalisés doivent être ajoutés à Adobe Campaign. Procédez comme suit :

1. Accédez au menu **[!UICONTROL Administration]** > **[!UICONTROL Configuration]** > **[!UICONTROL Codes JavaScript]**.
1. Créez de nouveaux codes JavaScript et copiez-collez les fragments de code ci-dessous.

   >[!NOTE]
   >
   >Le jeton d’accès et les données d’authentification sont automatiquement récupérés à partir des options configurées précédemment.

   ![Liste des codes JavaScript de Campaign avec le code AEPAPI personnalisé qui met à jour un profil dans AEP](assets/ac-lp-script.png){width="70%"}

   +++  Script 1 - Charger des attributs de profil depuis Experience Platform

   Ce code vérifie si le profil existe dans Adobe Experience Platform avant de charger la page de destination. Il récupère les attributs de profil et les affiche dans les champs correspondants de la page de destination.

   ```javascript
   // API implementation to read profile from AEP
   function getProfileInfo(email)
   {
   var accessToken = getAccessToken();
   var request = new HttpClientRequest(('https://platform-stage.adobe.io/data/core/ups/access/entities?schema.name=_xdm.context.profile&entityId=' + email + '&entityIdNS=email&fields=identities,consents.marketing'));
   request.method = 'GET';
   request.header["Content-Type"] = "application/json";
   request.header["sandbox-name"] = "prod";
   request.header["x-gw-ims-org-id"] = getOption('IMS_ORG_ID');
   request.header["x-api-key"] = getOption('IMS_CLIENT_API_KEY');
   request.header["Authorization"] = "Bearer " + accessToken;
   request.execute();
   return request.response;
   }
   ```

   +++

   +++ Script 2 - Mettre à jour les attributs de profil Experience Platform

   Ce code met à jour les attributs de profil dans Adobe Experience Platform avec les valeurs envoyées dans la page de destination.

   ```javascript
   // API implementation to update profile in AEP
   loadLibrary("xtk:shared/nl.js");
   loadLibrary("xtk:shared/xtk.js");
   loadLibrary("xtk:shared/json2.js");
   loadLibrary("xtk:common.js");
   
   function updateProfileInAEP(profileUpdatePayload)
   {
   var accessToken = getAccessToken();
   var request = new HttpClientRequest('https://dcs-stg.adobedc.net/collection/64a300b84d61c0bcea4f0cd4ecaaa224a19477026d14f7e08b5408ffaf5e6162?syncValidation=false');
   request.method = 'POST';
   request.header["Content-Type"] = "application/json";
   request.header["sandbox-name"] = "prod";
   request.header["Authorization"] = "Bearer " + accessToken;
   var body = '{"header":{"schemaRef":{"id":"https://ns.adobe.com/campdev/schemas/35d8e567772e1a1093ed6cf9e41d2c1fec22eeb3a89583e1","contentType":"application/vnd.adobe.xed-full+json;version=1.0"},"imsOrgId":"A1F66F0D5C47D1950A494133@AdobeOrg","datasetId":"63c7fa2a20cce11b98cccb41","source":{"name":"testHTTPSourcesVinay - 03/06/2023 5:43 PM"}},"body":{"xdmMeta":{"schemaRef":{"id":"https://ns.adobe.com/campdev/schemas/35d8e567772e1a1093ed6cf9e41d2c1fec22eeb3a89583e1","contentType":"application/vnd.adobe.xed-full+json;version=1.0"}},"xdmEntity":' + profileUpdatePayload +'}}';
   request.body = body;
   request.execute();
   return request.response;
   }
   
   
   // Get Access token from OAuth-Server-to-server API call
   function getAccessToken() {
   var clientId = decryptString(getOption('IMS_CLIENT_ID'));
   var clientSecret = decryptString(getOption('IMS_CLIENT_SECRET'));
   var request = new HttpClientRequest(('https://ims-na1-stg1.adobelogin.com/ims/token/v2?grant_type=client_credentials' + '&client_id=' + clientId + '&client_secret=' + clientSecret + '&scope=openid,session,AdobeID,read_organizations,additional_info.projectedProductContext'));
   request.method = 'POST';
   request.execute();
   var response = request.response;
   if(response.code != 200){
   logError('GetAccessToken failed,', response.code, response.body);
   return;
   }
   var body = ''+response.body;
   var parsedResponse = JSON.parse(body);
   var accessToken = parsedResponse.access_token;
   logInfo("Access token generated successfully");
   return accessToken;
   }
   ```

   +++

Maintenant que les codes JavaScript personnalisés sont créés dans Adobe Campaign, vous pouvez configurer le workflow contenant votre page de destination afin d’utiliser ces codes JavaScript pour la synchronisation des données.

## Configurer le workflow de la page de destination {#script}

Les codes JavaScript étant ajoutés à Adobe Campaign, vous pouvez les exploiter dans votre workflow de page de destination à l’aide des activités de **[!UICONTROL code JavaScript]** :

* Pour charger des données à partir d’Experience Platform avant de charger la page de destination, ajoutez une activité de **[!UICONTROL code JavaScript]** avant l’activité de page de destination et copiez-collez le script 1.

  +++ Script 1 - Charger des attributs de profil depuis Experience Platform

  ```javascript
  // Script code to read profile from AEP.
  
  logInfo("Loading profile from AEP");
  loadLibrary("cus:aepAPI");
  var recipient=ctx.recipient;
  var email = recipient.@email;
  var response = getProfileInfo(email);
  ctx.isAEPProfileExists = 1;
  
  if(response.code == 404){
  ctx.isAEPProfileExists = 0
  logInfo("Profile with email" + email + " not found in AEP, ignoring the update activity");
  }
  else if(response.code == 200){
  var body = ''+response.body;
  var parsedResponse = JSON.parse(body);
  for (var key in parsedResponse) {
      var value =  parsedResponse[key];
      var marketing = value.entity.consents.marketing;
      logInfo("User Consent Details: " + JSON.stringify(marketing));   
      if(marketing.hasOwnProperty('email')&&marketing.email.hasOwnProperty('val')&&marketing.email.val=='n'){
      ctx.recipient.@blackListEmail = 1;
      }
      if(marketing.hasOwnProperty('sms')&&marketing.sms.hasOwnProperty('val')&&marketing.sms.val=='n'){
      ctx.recipient.@blackListMobile = 1;
      }
      if(marketing.hasOwnProperty('push')&&marketing.push.hasOwnProperty('val')&&marketing.push.val=='n'){
      ctx.recipient.@blackListPostalMail = 1;
      }
  } 
  }
  ```

  +++

* Pour mettre à jour les attributs de profil Experience Platform avec les données envoyées dans la page de destination, ajoutez une activité de **[!UICONTROL code JavaScript]** après l’activité de page de destination et copiez-collez le script 2.

  +++ Script 2 - Mettre à jour les attributs de profil Experience Platform

  ```javascript
  // Script code to update profile in AEP and ACC.
  
  logInfo("Executing script to update AEP profile.");
  
  // Loading aepAPI library JS code
  loadLibrary("cus:aepAPI");
  
  var recipient=ctx.recipient
  
  // Update profile only if it exists in AEP
  if(ctx.isAEPProfileExists==1){
  
  var email = recipient.@email
  logInfo(email);
  logInfo(recipient.@blackListEmail);
  logInfo(recipient.@blackListMobile);
  logInfo(recipient.@blackListPostalMail);
  
  var optOutPayload = new Array();
  
  if(recipient.@blackListEmail==1){
      optOutPayload.push('"email":{"val":"n"}');
  }
  else
      optOutPayload.push('"email":{"val":"y"}');
  
  if(recipient.@blackListMobile==1){
      optOutPayload.push('"sms":{"val":"n"}');
  }
  else
      optOutPayload.push('"sms":{"val":"y"}');
  
  if(recipient.@blackListPostalMail==1){
      optOutPayload.push('"push":{"val":"n"}');
  }
  else
      optOutPayload.push('"push":{"val":"y"}');
  
  var profileUpdatePayload = '{'+ '"personalEmail":{"address":' + '\"' + email + '\"' + '},' +'"consents":{"marketing":{' + optOutPayload.toString() + '}}}';
  
  var response = updateProfileInAEP(profileUpdatePayload);
  if(response.code == 200){
  var body = '' + response.body;
  logInfo("AEP Profile Updated successfully, Response " + body);
  // Update ACC profile 
  recipient.@xtkschema = "nms:recipient";
  recipient.@_operation = "update";
  recipient.@_key="@id";
  xtk.session.Write(recipient);
  logInfo("ACC Profile Updated successfully");
  }
  else{
      logError('Server Error: ', response.code, response.body);
  } 
  }
  else {
  logInfo("Ignoring AEP profile update as profile doesn't exists.");
  
  // Update ACC profile   
  recipient.@xtkschema = "nms:recipient";
  recipient.@_operation = "update";
  recipient.@_key="@id";  
  xtk.session.Write(recipient);
  logInfo("ACC Profile Updated successfully");
  }
  ```

  +++

>[!CAUTION]
>
>Veillez à personnaliser la payload dans chaque script en fonction de vos besoins spécifiques.
>
>Si vous n’ajoutez aucun script avant l’activité de la page de destination, aucune vérification de l’existence du profil ne sera effectuée dans Adobe Experience Platform. Lorsque la page de destination est envoyée et que le profil n’existe pas, il est créé dans Adobe Experience Platform avec les attributs de la page de destination.

Voici un exemple de workflow utilisant les activités de code JavaScript avant et après une page de destination :

![Workflow de la page de destination : préchargement, chargement des détails du profil depuis AEP, page web d’opt-out/d’opt-in, mise à jour du profil, fin](assets/ac-lp-wkf.png){width="70%"}

Voici un exemple d’une page de destination et d’une activité de code JavaScript configurées pour mettre à jour les attributs de profil dans Adobe Experience Platform :

![Aperçu de la page de destination avec désinscription des cases à cocher des e-mails, SMS et notifications push et un bouton Envoyer](assets/ac-lp-example.png){width="70%"}

![Mettez à jour l&#39;activité de script de profil avec le code qui envoie les valeurs d&#39;opt-out de profil à Experience Platform](assets/ac-lp-code.png){width="70%" zoomable="yes"}

### Informations supplémentaires

* [Configurer une activité de code JavaScript](../../automation/workflow/sql-code-and-javascript-code.md#javascript-code)
* [Créer une landing page](../dev/web/creating-a-landing-page.md)
* [Gérer les abonnements et les désabonnements](../start/subscriptions.md)
