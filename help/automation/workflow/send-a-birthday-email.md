---
product: campaign
title: Envoi d’un e-mail d’anniversaire
description: Découvrez comment envoyer un e-mail d’anniversaire à l’aide d’un workflow
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: c3a80871-e045-454c-b1ca-8f484d2e14e1
TQID: 'https://experienceleague.adobe.com/K6fvJssifUJoE7PYvXlHwmGU6oNQztCvCqAKUYNdomE'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1126'
ht-degree: 76%
---
# Envoi d’un e-mail d’anniversaire{#sending-a-birthday-email}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment identifier les destinataires dont l’anniversaire est la date actuelle, inclure ceux nés le 29 février et créer une diffusion récurrente afin de pouvoir envoyer un e-mail à vos destinataires le jour de leur anniversaire.

>[!ENDSHADEBOX]

Ce cas pratique présente comment planifier l&#39;envoi d&#39;un email récurrent à une liste de destinataires le jour de leur anniversaire.

Pour réaliser ce cas d&#39;utilisation, nous avons créé le workflow de ciblage suivant :

![Workflow d&#39;anniversaire : planificateur, requête, test du 1er mars, branchement avec requête d&#39;année bissextile, union, puis diffusion.](assets/birthday-workflow_usecase_1.png)

Ce workflow, exécuté quotidiennement, sélectionne tous les destinataires dont la date de naissance correspond à la date courante.

Pour cela, créez une campagne et ajoutez un [workflow de campagne](campaign-workflows.md).

Suivez ensuite les étapes décrites ci-dessous.

## Identifier les destinataires dont c&#39;est l&#39;anniversaire {#identifying-recipients-whose-birthday-it-is}

Après avoir paramétré l&#39;activité **[!UICONTROL Planificateur]** pour que le workflow se déclenche quotidiennement, identifiez tous les destinataires dont la date de naissance correspond à la date courante.

Pour cela, les étapes sont les suivantes :

1. Positionnez une activité **[!UICONTROL Requête]** dans le workflow et double-cliquez dessus.
1. Cliquez sur lien **Editer la requête** et sélectionnez **[!UICONTROL Critères de filtrage]**.

   ![Fenêtre Dimension de ciblage et de filtrage avec destinataires sélectionnés et Conditions de filtrage mises en surbrillance.](assets/s_ncs_user_create_exp_exple00.png)

1. Cliquez dans la première cellule de la colonne **[!UICONTROL Expression]** et cliquez sur le bouton **[!UICONTROL Editer l&#39;expression]** pour ouvrir l&#39;éditeur d&#39;expressions.

   ![Éditeur de conditions de filtre avec une cellule d&#39;expression vide et le bouton Modifier l&#39;expression affiché.](assets/s_ncs_user_create_exp_exple.png)

1. Cliquez sur le bouton **[!UICONTROL Sélection avancée]** pour sélectionner le mode de filtrage.

   ![Champ pour sélectionner une fenêtre répertoriant les champs Destinataires, avec le bouton Sélection avancée en surbrillance.](assets/s_ncs_user_create_exp_exple_a.png)

1. Choisissez l&#39;option **[!UICONTROL Editer la formule à partir d&#39;une expression]** et cliquez sur le bouton **[!UICONTROL Suivant]** afin d&#39;afficher l&#39;éditeur d&#39;expressions.
1. Dans la liste des fonctions, double-cliquez sur la fonction **[!UICONTROL Day]** accessible depuis le noeud **[!UICONTROL Date]**. Cette fonction renvoie le nombre représentant le jour de la date transmise en tant que paramètre.

   ![Modifiez la fenêtre d&#39;expression avec Day() dans la zone d&#39;édition et la fonction Day sélectionnée dans la liste des fonctions.](assets/s_ncs_user_create_exp_exple01.png)

1. Dans la liste des champs disponibles, double-cliquez sur la **[!UICONTROL Date de naissance]**. La section supérieure de l’éditeur d’expression affiche alors la formule suivante :

   ```
   Day(@birthDate)
   ```

   Cliquez sur **[!UICONTROL Terminer]** pour valider.

1. Dans le requêteur, dans la première cellule de la colonne **[!UICONTROL Opérateur]**, choisissez **[!UICONTROL égal à]**.

   ![Filtrez les conditions avec le jour de naissance comme expression et la liste déroulante Opérateur s’ouvre avec l’opérateur égal à sélectionné.](assets/s_ncs_user_create_exp_exple02.png)

1. Cliquez ensuite dans la première cellule de la colonne **[!UICONTROL Valeur]** et cliquez sur le bouton **[!UICONTROL Editer l&#39;expression]** pour ouvrir l&#39;éditeur d&#39;expressions.
1. Dans la liste des fonctions, double-cliquez sur la fonction **[!UICONTROL Day]** accessible depuis le noeud **[!UICONTROL Date]**.
1. Double-cliquez ensuite la fonction **[!UICONTROL GetDate]** pour récupérer la date courante.

   ![Modifiez la fenêtre d&#39;expression affichant Day(GetDate()) avec les fonctions Day et GetDate en surbrillance dans la liste des fonctions.](assets/s_ncs_user_create_exp_exple04.png)

   La section supérieure de l&#39;éditeur d&#39;expression affiche alors la formule suivante :

   ```
   Day(GetDate())
   ```

   Cliquez sur **[!UICONTROL Terminer]** pour valider.

1. Répétez l&#39;opération pour récupérer le mois de naissance correspondant au mois courant. Pour cela, cliquez sur le bouton **[!UICONTROL Ajouter]** et répétez les étapes 3 à 10, en remplaçant la fonction **[!UICONTROL Day]** par la fonction **[!UICONTROL Month]**.

   La requête complète est la suivante :

   ![Requête complète : jour de naissance égal au jour de la date actuelle et mois de naissance égal au mois de la date actuelle.](assets/s_ncs_user_create_exp_exple03.png)

Reliez le résultat de l&#39;activité **[!UICONTROL Requête]** à une activité **[!UICONTROL Diffusion e-mail]** pour envoyer un email à la liste de tous vos destinataires le jour de leur anniversaire.

## Inclure les destinataires nés un 29 février (facultatif) {#including-recipients-born-on-february-29th--optional-}

Si vous souhaitez inclure tous les destinataires nés un 29 février, ce cas pratique présente comment planifier l&#39;envoi d&#39;un email récurrent à une liste de destinataires le jour de leur anniversaire, qu&#39;il s&#39;agisse d&#39;une année bissextile ou non.

Les étapes principales de mise en oeuvre de ce cas pratique sont les suivantes :

* Sélection des destinataires
* Sélection en cas d&#39;année non bissextile
* Sélection des destinataires nés le 29 février

Pour réaliser ce cas d&#39;utilisation, nous avons créé le workflow de ciblage suivant :



Si l’année en cours **n’est pas une année bissextile** et que le workflow est exécuté le 1er mars, nous devons sélectionner toutes les personnes destinataires dont l’anniversaire était la veille (le 29 février) et les ajouter à la liste des personnes destinataires. Dans tous les autres cas, aucune action supplémentaire n’est requise.

### Étape 1 : sélectionner les destinataires {#step-1--selecting-the-recipients}

Après avoir paramétré l&#39;activité **[!UICONTROL Planificateur]** pour que le workflow se déclenche quotidiennement, identifiez tous les destinataires dont l&#39;anniversaire correspond à la date courante.

>[!NOTE]
>
>Si l&#39;année en cours est bissextile, tous les destinataires nés le 29 février sont automatiquement inclus.

![Filtre d&#39;activité de requête nommé Mois+jour de naissance égal à la date actuelle, correspondant au mois et au jour de naissance à aujourd&#39;hui.](assets/birthday-workflow_usecase_2.png)

La sélection des destinataires dont l’anniversaire correspond à la date actuelle est présentée dans la section [Identification des destinataires dont c’est l’anniversaire](#identifying-recipients-whose-birthday-it-is).

### Etape 2 : sélection en cas d&#39;année non bissextile {#step-2--select-whether-or-not-it-is-a-leap-year}

L&#39;activité **[!UICONTROL Test]** permet de vérifier si l&#39;année est bissextile ou non et si la date courante est le 1er mars.

Si le test est vérifié (l&#39;année n&#39;est pas bissextile - il n&#39;y a pas de 29 février - et la date courante est bien le 1er mars), la transition **[!UICONTROL Vrai]** est activée et les destinataires nés un 29 février sont ajoutés à la diffusion du 1er mars. Dans les autres cas, la transition **[!UICONTROL Faux]** est activée et seuls les destinataires nés à la date courante recevront la diffusion.

Copiez et collez le code ci-dessous dans la section **[!UICONTROL Script d&#39;initialisation]** de l&#39;onglet **[!UICONTROL Avancé]**.

```
function isLeapYear(iYear)
{
    if(iYear/4 == Math.floor(iYear/4))
    {
        if(iYear/100 != Math.floor(iYear/100))
        {
            // Divisible by 4 only -> Leap Year
            return 1;
        }
        else
        {
            if(iYear/400 == Math.floor(iYear/400))
            {
                // Divisible by 4, 100 and 400 -> Leap year
                return 1;
            }
        }
    }
    // all others: no leap year
    return 0;
}

// Return today's date and time
var currentTime = new Date()
// returns the month (from 0 to 11)
var month = currentTime.getMonth() + 1
// returns the day of the month (from 1 to 31)
var day = currentTime.getDate()
// returns the year (four digits)
var year = currentTime.getFullYear()

// is current year a leap year?
vars.currentIsALeapYear = isLeapYear(year);

// is current date the first of march?
if(month == 3 && day == 1) {
  // today is 1st of march
vars.firstOfMarch = 1;
}
```

![Onglet Avancé de l&#39;activité de test avec un script d&#39;initialisation définissant la fonction isLeapYear.](assets/birthday-workflow_usecase_3.png)

Ajoutez la condition suivante dans la section **[!UICONTROL Branchements conditionnels]** :

```
vars.currentIsALeapYear == 0 && vars.firstOfMarch == 1
```

![Onglet Test le 1er mars et PAS une année bissextile, avec la condition True vars.currentIsALeapYear == 0 &amp;&amp; vars.firstOfMarch == 1.](assets/birthday-workflow_usecase_4.png)

### Etape 3 : sélection des destinataires nés le 29 février {#step-3--select-any-recipients-born-on-february-29th}

Créez une activité **[!UICONTROL Branchement]** et reliez l&#39;une des transitions sortantes à une activité **[!UICONTROL Requête]**.

Dans cette requête, sélectionnez tous les destinataires dont la date de naissance est le 29 février.

![Requête sélectionnant les destinataires nés le 29 février : mois de naissance égal à 2 et jour de naissance égal à 29.](assets/birthday-workflow_usecase_5.png)

Combinez les résultats par une activité **[!UICONTROL Union]**.

Reliez les résultats des deux branches de l&#39;activité **[!UICONTROL Test]** à une activité **[!UICONTROL Diffusion e-mail]** pour envoyer un email à la liste de tous vos destinataires le jour de leur anniversaire, même ceux qui sont nés un 29 février en cas d&#39;année non bissextile.

## Créer une diffusion récurrente {#creating-a-recurring-delivery-in-a-targeting-workflow}

Ajoutez une activité de type **Diffusion récurrente** basée sur le modèle de mail d&#39;anniversaire que vous souhaitez envoyer.

>[!CAUTION]
>
>Pour que les workflows s’exécutent, les workflows techniques liés au kit de campagne doivent être démarrés. Voir à ce sujet la section [Liste des workflows techniques](technical-workflows.md).
>
>Si les étapes d&#39;approbation sont activées pour la campagne, les diffusions ne sont envoyées qu&#39;une fois ces étapes confirmées. Pour plus d&#39;informations, reportez-vous à .

![Workflow d&#39;anniversaire : planificateur, requête, test du 1er mars, branchement avec requête d&#39;année bissextile, union, puis diffusion.](assets/birthday-workflow_usecase_1.png)
