---
product: campaign
title: Workflow de supervision
description: Découvrez comment superviser les workflows de Campaign
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 362b347b-f914-4ebf-84d7-9989aef28a82
TQID: 'https://experienceleague.adobe.com/eISWAIog62CXwFXxOo2C0dMghM4xe7cJ-x9hmnfkcqw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '814'
ht-degree: 78%
---
# Cas d’utilisation : supervision de vos workflows{#supervising-workflows}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un workflow de surveillance avec une requête JavaScript, une activité Test et un modèle de diffusion afin de surveiller les workflows en pause, arrêtés ou en erreur et d&#39;envoyer un message à un superviseur.

>[!ENDSHADEBOX]

Ce cas pratique détaille la création d&#39;un workflow qui permet de surveiller le statut d&#39;un ensemble de workflows dont l&#39;état est &quot;en pause&quot;, &quot;stoppé&quot; ou &quot;en erreur&quot;.

Son objectif est le suivant :

* Utiliser un workflow pour surveiller un groupe de workflows métiers.
* Envoyer un message à un superviseur via une activité &quot;diffusion&quot;.

Pour suveiller le statut d&#39;un ensemble de workflows, vous devez procéder comme suit :

1. Créer le orkflow de su.
1. Ecrire le JavaScript permettant de déterminer les workflows ayant le statut en erreur, en pause ou stoppé.
1. Créer l&#39;activité **[!UICONTROL Test]**.
1. Préparer le modèle de diffusion.

>[!NOTE]
>
>Outre le workflow, la **carte thermique des workflows Campaign** vous permet d’analyser dans le détail les workflows en cours d’exécution. Pour plus de détails, reportez-vous à la [section dédiée](heatmap.md).
>
>Pour plus d&#39;informations sur la **surveillance de l&#39;exécution de vos workflows**, consultez la section [Surveillance de l&#39;exécution des workflows](monitor-workflow-execution.md).

## Etape 1: Création du workflow de surveillance {#step-1--creating-the-monitoring-workflow}

Le dossier de workflows que nous allons surveiller est le dossier **« CustomWorkflows »** stocké dans le nœud : **Administration > Exploitation > Workflows techniques**. Ce dossier contient un ensemble de workflows métiers.

Le **workflow de surveillance** est stocké à la racine du dossier Workflows Techniques. Le libellé utilisé est **&quot;Surveillance&quot;**.

Le schéma suivant montre l&#39;ordonnancement des activités :

![Workflow de supervision avec des activités Début, Code JavaScript, Test, Diffusion et Attente liées par des transitions](assets/uc_monitoring_workflow_overview.png)

Ce workflow se compose de :

* une activité **&quot;Début&quot;**.
* une activité **&quot;Code JavaScript&quot;** responsable de l&#39;analyse du dossier de workflows métiers.
* une activité **&quot;Test&quot;** pour lancer une diffusion vers le superviseur ou relancer le workflow.
* une activité **&quot;Diffusion&quot;** responsable de la mise en forme du message.
* une activité **&quot;Attente&quot;** contrôlant l&#39;intervalle de temps entre les itérations du workflow.

## Etape 2: Ecriture du JavaScript {#step-2--writing-the-javascript}

La première partie du code JavaScript correspond à **une requête (queryDef)** permettant d&#39;identifier les workflows ayant un statut &quot;pause&quot; (@state == 13), &quot;erreur&quot; (@failed == 1) ou &quot;stoppé&quot; (@state == 20).

Le **nom interne** du dossier de workflow à su est donné dans la condition suivante :

```
<condition boolOperator="AND" expr="[folder/@name] = 'Folder20'" internalId="1"/>
```

```
var strError = "";
var strPaused = "";
var strStop = "";

var queryWkfError = xtk.queryDef.create(
  <queryDef schema="xtk:workflow" operation="select">
    <select>
      <node expr="@internalName"/>
      <node expr="@state"/>
      <node expr="@label"/>
      <node expr="@failed"/>
      <node expr="@state"/>   
    </select>
    <where id="12837805386">
      <condition boolOperator="AND" expr="[folder/@name] = 'Folder20'" internalId="1"/>
        <condition boolOperator="AND" internalId="2">
          <condition boolOperator="OR" expr="@state = 20" internalId="3"/>
          <condition expr="@state = 13" internalId="4"/>
        </condition>  
    </where>
  </queryDef>
);
var ndWkfError = queryWkfError.ExecuteQuery(); 
```

La deuxième partie du code JavaScript permet **d&#39;afficher un message pour chaque workflow** en fonction du statut remonté lors de la requête.

>[!NOTE]
>
>Les chaînes créées doivent être chargées dans les variables d&#39;événements du workflow.

```
for each ( var wkf in ndWkfError.workflow ) 
{
  if ( wkf.@state == 13 )  // Status 13 = paused
  {
    if ( wkf.@failed == 1 )
      strError += "<li>Workflow '" + wkf.@internalName + "' with the label '" + wkf.@label + "'</li>";
    else
      strPaused += "<li>Workflow '" + wkf.@internalName + "' with the label '" + wkf.@label + "'</li>";
  }
  
  if ( wkf.@state == 20 )  // Status 20 = stop
    strStop += "<li>Workflow '" + wkf.@internalName + "' with the label '" + wkf.@label + "'</li>";
}

vars.strWorkflowError = strError;
vars.strWorkflowPaused = strPaused;
vars.strWorkflowStop = strStop;
```

## Etape 3: Création de l&#39;activité &#39;Test&#39; {#step-3--creating-the--test--activity}

L&#39;activité &quot;Test&quot; permet de déterminer si une diffusion doit être envoyée ou bien si le workflow de surveillance doit recommencer un cycle en se positionnant sur l&#39;activité &quot;Attente&quot;.

Une diffusion est envoyée au superviseur **si au moins une des trois variables d&#39;événements &quot;vars.strWorkflowError&quot;, &quot;vars.strWorkflowPaused&quot;, &quot;vars.strWorkflowStop&quot; est non nulle.**

![Activité de test avec une condition True vérifiant que les trois longueurs de variable de workflow sont 0 et une valeur False par défaut](assets/uc_monitoring_workflow_test.png)

L&#39;activité &quot;Attente&quot; peut être paramétrée pour relancer le workflow de suveillance à intervalle régulier. Pour ce cas pratique, **la durée d&#39;attente est fixée à une heure**.

![Activité d&#39;attente avec le champ Durée défini sur 1h](assets/uc_monitoring_workflow_attente.png)

## Etape 4: Préparation de la diffusion {#step-4--preparing-the-delivery}

L&#39;activité &quot;Diffusion&quot; est basée sur un **modèle de diffusion** stocké dans le noeud **Ressources > Modèles > Modèles de diffusion**.

Ce modèle doit comporter :

* **l&#39;adresse mail du superviseur**.
* **un contenu HTML** permettant d&#39;insérer du texte personnalisé.

  ![Onglet Variables du modèle de diffusion répertoriant WF_Stop, WF_Error et WF_Paused comme variables de texte](assets/uc_monitoring_workflow_variables_diffusion.png)

  Les trois variables déclarées (WF_Stop, WF_Paused, WF_Error) correspondent aux trois variables d&#39;événements du workflow.

  Ces variables doivent être déclarées dans l&#39;onglet **Variables** des propriétés du modèles de diffusion.

  Afin de récupérer **le contenu des variables d&#39;événements du workflow**, il est nécessaire de déclarer des variables propres à la diffusion qui seront initialisées avec les valeurs retournées par le code JavaScript.

  Le contenu de modèle de diffusion est le suivant :

  ![Contenu HTML du modèle de diffusion avec les en-têtes et variables de workflows en erreur, en pause et arrêtés.Balises WF_](assets/uc_monitoring_workflow_model_diffusion.png)

Une fois le modèle crée et validé, vous devez configurer l&#39;activité **Diffusion** pour:

* lier l&#39;activité &quot;Diffusion&quot; avec le modèle de diffusion précédemment crée.
* lier les variables d&#39;événements du workflow avec les variables propres au modèle de diffusion.

En double cliquant sur l&#39;activité **Diffusion**, choisissez les options suivantes :

* Diffusion : sélectionnez **Nouvelle, créée depuis un modèle**, et sélectionnez le modèle de diffusion créé précédemment.
* Pour les champs **Destinataires et Contenu**, sélectionnez **Spécifiés dans la diffusion**.
* Action à effectuer : sélectionnez **Préparer et démarrer**.
* Décochez l&#39;option **Traiter les erreurs**.

  ![Activité de diffusion avec New, créée à partir d&#39;un modèle, spécifiée dans la diffusion et Préparer et démarrer sélectionnée](assets/uc_monitoring_workflow_optionmodel.png)

* Dans l&#39;onglet **Script** de l&#39;activité **Diffusion**, ajoutez trois variables de type **chaîne de caractères** via le sélecteur de champs de personnalisation

  ![Onglet Script de l&#39;activité Diffusion avec le menu de personnalisation ouvert sur la diffusion et l&#39;option Autre](assets/uc_monitoring_workflow_selectlinkvariables.png)

  ![Fenêtre Champs disponibles avec Variables sélectionnées et le champ Valeur (texte) mis en surbrillance](assets/uc_monitoring_workflow_linkvariables.png)

  Les trois variables déclarées sont :

  ```
  delivery.variables._var[0].stringValue = vars.strWorkflowError;
  delivery.variables._var[1].stringValue = vars.strWorkflowPaused;
  delivery.variables._var[2].stringValue = vars.strWorkflowStop; 
  ```

Une fois lancé, ce workflow de surveillance envoie au destinataire de la diffusion un message récapitulatif.
