---
product: campaign
title: Scripts et modèles JavaScript
description: Scripts et modèles JavaScript
feature: Workflows
role: Developer
version: Campaign v8, Campaign Classic v7
exl-id: 14160de5-23d2-4f53-84c6-0f9e3b1dcf21
TQID: 'https://experienceleague.adobe.com/PbWDQXbUkUD125BnpQnw9SbKgUFnIqKeus1EVc-OAEk'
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
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1436'
ht-degree: 86%
---
# Scripts et modèles JavaScript{#javascript-scripts-and-templates}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les objets globaux, les variables d&#39;instance, de tâche et d&#39;événement, ainsi que le script d&#39;initialisation dans Workflow JavaScript afin de pouvoir calculer des valeurs et échanger des données entre différentes tâches du processus.

>[!ENDSHADEBOX]

Les scripts vont permettre de calculer des valeurs, d&#39;échanger des données entre les différentes tâches du processus et d&#39;exécuter des opérations spécifiques à l&#39;aide d&#39;appels SOAP.

Les scripts sont omniprésents dans un diagramme de workflow :

* Toutes les activités comportent des scripts d’initialisation. Un script d’initialisation est exécuté à l’activation de l’activité. Il permet d’initialiser des variables et de modifier les propriétés.
* L&#39;activité &#39;Code JavaScript&#39; a pour seule fonction d&#39;exécuter un script.
* L&#39;activité &#39;Test&#39; évalue des expressions JavaScript pour activer la bonne transition.
* La plupart des champs de texte sont des modèles JavaScript : les expressions JavaScript peuvent être incluses entre &lt;%= et %>. Ces champs contiennent un bouton qui ouvre une liste déroulante pour vous aider à saisir des expressions.

  ![Bouton avec une flèche déroulante à droite d&#39;un champ de texte qui répertorie les propriétés disponibles pour les expressions.](assets/script-button.png)

## Objets exposés {#objects-exposed}

Tout script JavaScript exécuté dans le contexte du workflow accède à une série d&#39;objets globaux supplémentaires.

* **instance** : représente le workflow en cours d’exécution. Le schéma de cet objet est **xtk:workflow**.
* **task** : représente les tâches en cours d’exécution. Le schéma de cet objet est **xtk:workflowTask**.
* **event** : représente les événements qui ont activé la tâche en cours d’exécution. Le schéma de cet objet est **xtk:workflowEvent**. Cet objet n’est pas initialisé pour les activités de type **AND-join** qui ont été activées à partir de plusieurs transitions.
* **events** : représente la liste des événements qui ont activé la tâche active. Le schéma de cet objet est **xtk:workflowEvent**. Ce tableau contient généralement un élément, mais il peut en contenir plusieurs pour les activités de type **AND-join** qui ont été activées en fonction de plusieurs transitions.
* **activity** : représente le modèle de la tâche en cours d’exécution. Le schéma de cet objet dépend du type d’activité. Cet objet peut être modifié par le script d’initialisation ; dans d’autres scripts, les modifications auront des effets indéterminés.

Les propriétés disponibles pour ces objets sont accessibles depuis le menu déroulant du bouton situé à droite de la barre d&#39;outils du script.

>[!CAUTION]
>
>Les propriétés de ces objets sont accessibles en lecture seule à l&#39;exception des sous-propriétés de la propriété vars.
>  
>La plupart de ces propriétés ne sont mises à jour qu’après l’exécution d’une tâche élémentaire ou au moment de la passivation de l’instance. Les valeurs lues ne correspondent pas nécessairement au statut en cours mais au statut précédent.

**Exemple**

Dans cet exemple et pour les exemples suivants, créez un workflow comprenant une activité **Code JavaScript** et une activité **Fin** comme sur le diagramme ci-dessous.

![Workflow avec une activité Code JavaScript connectée par une transition OK vers une activité Fin.](assets/script-1.png)

Double-cliquez sur l&#39;activité **Code JavaScript** et insérez le script suivant :

```
logInfo("Label: " + instance.label)
logInfo("Start date: " + task.creationDate)
```

La fonction **[!UICONTROL logInfo(message)]** ajoute un message dans le log.

Cliquez sur **[!UICONTROL OK]** pour fermer l’assistant de création, puis démarrez le workflow à l’aide des boutons d’action situés en haut à droite de la liste des workflows. À la fin de l’exécution, consultez le log. Vous devez voir deux messages correspondant au script : l’un affiche le libellé du workflow, l’autre affiche la date d’activation du script.

## Variables {#variables}

Les variables sont des propriétés libres des objets **[!UICONTROL instance]**, **[!UICONTROL task]** et **[!UICONTROL event]**. Les types JavaScript autorisés pour ces variables sont **[!UICONTROL string]**,**[!UICONTROL number]** et **[!UICONTROL Date]**.

### Les variables d&#39;instances {#instance-variables}

Les variables d’instance (**[!UICONTROL instance.vars.xxx]**) sont comparables à des variables globales. Elles sont partagées par toutes les activités.

### Les variables de tâches {#task-variables}

Les variables de tâche (**[!UICONTROL task.vars.xxx]**) sont comparables à des variables locales. Elles ne sont utilisées que par la tâche en cours. Ces variables sont utilisées par des activités persistantes pour conserver des données et sont parfois utilisées pour échanger des données entre différents scripts d’une même activité.

### Les variables d&#39;événements {#event-variables}

Les variables d’événement (**[!UICONTROL vars.xxx]**) activent l’échange des données entre les tâches élémentaires d’un processus de workflow. Ces variables sont transmises par la tâche qui a activé la tâche en cours. Il est possible de les modifier et d’en définir de nouvelles. Elles sont ensuite transmises aux activités suivantes.

>[!CAUTION]
>
>Dans le cas d&#39;activités de type [AND-join](and-join.md), les variables sont fusionnées mais si une même variable est définie deux fois, il y a conflit et la valeur est indéterminée.

Les événements sont les variables les plus communément utilisées et doivent être préférées aux variables d&#39;instances.

Certaines variables d’événement sont modifiées ou lues par les différentes activités. Il s’agit de variables de type chaîne. Par exemple, un export définit la variable **[!UICONTROL vars.filename]** avec le nom complet du fichier qui vient d’être exporté. Toutes ces variables lues ou modifiées sont documentées dans [À propos des activités](activities.md), dans les sections **Paramètres d’entrée** et **Paramètres de sortie** des activités.

### Cas pratiques {#example}

>[!NOTE]
>
>D’autres cas d’utilisation de workflows sont disponibles dans [Cas d’utilisation de workflows](workflow-use-cases.md).

**Exemple 1**

Dans cet exemple, une variable d’instance est utilisée pour calculer dynamiquement le pourcentage de partage à appliquer à une population.

1. Créez un workflow et ajoutez une activité Début.

1. Ajoutez et configurez une activité de code JavaScript pour définir une variable d’instance.

   Par exemple: `instance.vars.segmentpercent = 10;`

   ![Activité de code JavaScript avec le script instance.vars.segmentpercent = 10 ; saisie dans le champ Script .](assets/js_ex1.png)

1. Ajoutez une activité Requête et ciblez les destinataires en fonction de vos besoins.

1. Ajoutez une activité Partage et configurez-la pour effectuer un échantillonnage aléatoire de la population entrante. Le pourcentage d’échantillonnage ne dépend que de votre choix. Il est défini sur 50 % dans cet exemple.

   C’est ce pourcentage qui est mis à jour dynamiquement grâce à la variable d’instance définie précédemment.

   ![Onglet Fractionner les sous-ensembles d&#39;activités avec l&#39;option Limiter les enregistrements sélectionnés activée et Échantillonnage aléatoire limité à 50 %.](assets/js_ex2.png)

1. Dans la section Script d’initialisation de l’onglet Avancé de l’activité Partage, définissez une condition JS. La condition JS sélectionne le pourcentage d’échantillonnage aléatoire de la première transition sortant de l’activité Partage et la met à jour vers une valeur définie par la variable d’instance créée précédemment.

   ```
   activity.transitions.extractOutput[0].limiter.percent = instance.vars.segmentpercent;
   ```

   ![Onglet Avancé de la division de l’activité avec le paramètre de script d’initialisation limiter.percent à instance.vars.segmentpercent.](assets/js_ex3.png)

1. Assurez-vous que le complément est généré dans une transition distincte de l’activité Partage et ajoutez les activités Fin après chacune des transitions sortantes.

1. Enregistrez et exécutez le workflow. L’échantillonnage dynamique est appliqué en fonction de la variable d’instance.

   ![Workflow avec code JavaScript, une requête et une division, avec le premier ensemble et le complémentaire transitions vers deux activités de fin.](assets/js_ex4.png)

**Exemple 2**

1. Reprenez le workflow de l&#39;exemple précédent et modifiez le script de l&#39;activité **Code JavaScript** avec le script suivant :

   ```
   instance.vars.foo = "bar1"
   vars.foo = "bar2"
   task.vars.foo = "bar3"
   ```

1. Ajoutez le script suivant au script d&#39;initialisation de l&#39;activité **Fin** :

   ```
   logInfo("instance.vars.foo = " + instance.vars.foo)
   logInfo("vars.foo = " + vars.foo)
   logInfo("task.vars.foo = " + task.vars.foo)
   ```

1. Démarrez le workflow, puis consultez le log.

   ```
   Workflow finished
   task.vars.foo = undefined
   vars.foo = bar2
   instance.vars.foo = bar1
   Starting workflow (operator 'admin')
   ```

Cet exemple montre que l&#39;activité suivant **Code JavaScript** accède aux variables d&#39;instances et aux variables d&#39;événements, mais les variables de tâches ne sont pas accessibles en dehors de celles-ci (&#39;undefined&#39;).

### Appeler une variable d&#39;instance dans une requête {#calling-an-instance-variable-in-a-query}

Lorsque vous avez défini une variable d’instance dans une activité, vous pouvez la réutiliser dans une requête du workflow.

Ainsi, pour appeler la variable **instance.vars.xxx = &quot;yyy&quot;** dans un filtre, saisissez **$(instance/vars/@xxx)**.

Par exemple :

1. Créez une variable d&#39;instance qui définit le nom interne d&#39;une diffusion via l&#39;activité **[!UICONTROL Code JavaScript]** : **instance.vars.deliveryIN = &quot;DM42&quot;**.

   ![Activité de code JavaScript avec le script instance.vars.deliveryIN = &#39;DM42&#39; dans le champ Script.](assets/wkf_js_activity_1.png)

1. Créez une requête dont les dimensions de ciblage et de filtrage sont les destinataires. Dans les conditions, indiquez que vous souhaitez trouver toutes les personnes destinataires auxquelles la diffusion spécifiée par la variable a été envoyée.

   Pour rappel, ces informations sont stockées dans les logs de diffusion.

   Pour faire référence à la variable d&#39;instance dans la colonne **[!UICONTROL Valeur]**, saisissez **$(instance/vars/@deliveryIN)**.

   Le workflow retournera les destinataires à qui la diffusion DM42 a été envoyée.

   ![Filtre de requête sur les logs de diffusion des destinataires où le nom interne de la diffusion est égal à la valeur de instance/vars/deliveryIN.](assets/wkf_var_in_query.png)

## Fonctions avancées {#advanced-functions}

En plus des fonctions JavaScript standard, d&#39;autres fonctions spécifiques sont disponibles pour manipuler les fichiers, lire ou modifier des données dans la base ou encore ajouter des messages dans le log.

### Journal {#journal}

**[!UICONTROL logInfo(message)]** a déjà été présenté dans les exemples précédents. Cette fonction ajoute un message d’information au journal.

**[!UICONTROL logError(message)]** ajoute un message d’erreur au log. Le script interrompt son exécution et le workflow passe au statut d’erreur (par défaut, l’instance sera mise en pause).

## Script d&#39;initialisation {#initialization-script}

Vous pouvez modifier une propriété d&#39;une activité au moment de l&#39;exécution sous certaines conditions.

La plupart des propriétés des activités peuvent être calculées dynamiquement, soit en utilisant un template JavaScript, soit parce que les propriétés du workflow permettent explicitement de calculer la valeur par un script.

Toutefois, pour les autres propriétés, vous devez utiliser le script d’initialisation. Ce script est évalué avant l’exécution de la tâche. La variable **[!UICONTROL activity]** référence l&#39;activité correspondant à la tâche. Les propriétés de cette activité peuvent être modifiées et n&#39;affecteront que cette tâche.

**Rubriques connexes**
[Exemples de code JavaScript dans les workflows](javascript-in-workflows.md)
