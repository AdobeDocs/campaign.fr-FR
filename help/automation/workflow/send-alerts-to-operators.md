---
product: campaign
title: Envoi d’alertes personnalisées aux opérateurs
description: Découvrez comment envoyer des alertes personnalisées aux opérateurs
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 69%
---
# Envoi d’alertes personnalisées aux opérateurs{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment enregistrer la population de requête dans une variable d&#39;instance, tester le nombre de populations et configurer l&#39;activité Alerte afin d&#39;inclure des champs de la population ciblée dans une alerte envoyée à un opérateur.

>[!ENDSHADEBOX]

Dans cet exemple, nous souhaitons envoyer à un opérateur une alerte qui contiendra le nom des profils qui ont ouvert une newsletter, sans toutefois cliquer sur le lien qu&#39;il contient.

Les champs de prénom et nom des profils sont liés à la dimension de ciblage **[!UICONTROL Destinataires]**, alors que l’activité **[!UICONTROL Alerte]** est liée à la dimension de ciblage **[!UICONTROL Opérateur ou opératrice]**. En conséquence, aucun champ n’est disponible entre les deux dimensions de ciblage pour effectuer une réconciliation, récupérer les champs de prénom et nom, et les afficher dans l’activité Alerte.

Le processus créé un workflow comme ci-dessous :

1. Utilisez une activité **[!UICONTROL Requête]** sur les données de la cible.
1. Ajoutez une activité **[!UICONTROL Code JavaScript]** dans le workflow afin d&#39;enregistrer la population de la requête dans la variable d&#39;instance.
1. Utilisez une activité **[!UICONTROL Test]** pour vérifier la population.
1. Utilisez une activité **[!UICONTROL Alerte]** pour envoyer une alerte à un opérateur, selon le résultat de l&#39;activité **[!UICONTROL Test]**.

![Workflow avec une requête, du code JavaScript et une activité Test ; la branche True mène à une activité Alerte, False à End 2.](assets/uc_operator_1.png)

## Enregistrer la population dans la variable d&#39;instance {#saving-the-population-to-the-instance-variable}

Ajoutez le code ci-dessous dans l&#39;activité **[!UICONTROL Code JavaScript]**.

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

Assurez-vous que le code JavaScript correspond à vos informations de workflow :

* La balise **[!UICONTROL queryDef schema]** devrait correspondre au nom de la dimension de ciblage utilisée dans l’activité de requête.
* Le tag **[!UICONTROL node expr]** devrait correspondre au nom des champs que vous voulez récupérer.

![Script de code JavaScript avec le schéma queryDef temp:query et les nœuds firstName et lastName cibles mis en surbrillance.](assets/uc_operator_3.png)

Pour récupérer ces informations, procédez comme suit :

1. Cliquez avec le bouton droit sur la transition sortante à partir de l’activité **[!UICONTROL Requête]**, puis sélectionnez **[!UICONTROL Afficher la cible]**.

   ![Menu contextuel sur la transition sortante de l&#39;activité Requête avec Afficher la cible sélectionnée.](assets/uc_operator_4.png)

1. Cliquez avec le bouton droit sur la liste, puis sélectionnez **[!UICONTROL Configurer la liste]**.

   ![Enregistrements de la liste cible avec le menu contextuel ouvert et Configurer la liste sélectionnés.](assets/uc_operator_5.png)

1. Les noms des champs et de la dimension de ciblage de la requête s&#39;affichent dans la liste

   ![Onglet Configurer les colonnes de la liste affichant l&#39;élément racine temp de la requête:query en surbrillance et ses champs de dimension de ciblage.](assets/uc_operator_6.png)

## Tester le comptage de la population {#testing-the-population-count}

Ajoutez le code ci-dessous dans l&#39;activité **[!UICONTROL Test]** pour vérifier si la population ciblée contient au moins 1 profil.

```
var.recCount>0
```

![Testez l&#39;activité avec un branchement conditionnel Vrai utilisant la condition vars.recCount>0 et une branche par défaut False.](assets/uc_operator_7.png)

## Configurer l&#39;alerte {#setting-up-the-alert}

Maintenant que la population a été ajoutée dans la variable d&#39;instance avec les champs souhaités, vous pouvez ajouter ces informations dans l&#39;activité **[!UICONTROL Alerte]**.

Pour ce faire, ajoutez le code ci-dessous dans l&#39;onglet **[!UICONTROL Source]** :

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>La commande **[!UICONTROL &lt;%= item.target.recipient.@fieldName %>]** vous permet d’ajouter l’un des champs qui ont été enregistrés dans la variable d’instance via l’activité **[!UICONTROL Code JavaScript]**.\
>Vous pouvez ajouter autant de champs que vous le souhaitez, dès lors qu&#39;ils ont été insérés dans le code JavaScript.

![Activité d&#39;alerte affectée à un opérateur, avec un message qui survole les éléments enregistrés pour répertorier les noms et prénoms.](assets/uc_operator_8.png)
