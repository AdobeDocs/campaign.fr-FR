---
title: Gérer les énumérations
description: Découvrir comment utiliser les énumérations
feature: Configuration, Application Settings
role: Developer
version: Campaign v8, Campaign Classic v7
level: Intermediate, Experienced
exl-id: 799978e7-025d-4ab0-b198-0e568e4f8ea9
TQID: 'https://experienceleague.adobe.com/xXZIcDJ92-bWCjCvM0LuPPTxFWEwjG9eD6VS8wqv4Ms'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '909'
ht-degree: 80%
---
# Utiliser les énumérations {#enumerations}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les types d&#39;énumérations et configurer le cleansing des alias afin de normaliser les valeurs de champ, de rendre la saisie des données plus cohérente et de simplifier les requêtes.

>[!ENDSHADEBOX]

Une énumération (également appelée liste détaillée) est une liste prédéfinie de valeurs que vous pouvez utiliser pour renseigner certains champs. Les énumérations permettent de normaliser les valeurs de champ, de rendre la saisie de données plus cohérente et de simplifier les requêtes.

Une fois définies, les valeurs sont affichées dans une liste déroulante. Une valeur peut être sélectionnée directement ou saisie à l’aide d’une entrée prédictive, qui suggère et complète les entrées correspondantes. Certains champs contiennent des énumérations prédéfinies. Des énumérations supplémentaires peuvent être créées si nécessaire.

![Formulaire du destinataire avec le menu déroulant Langue ouvert, répertoriant les valeurs d&#39;énumération Anglais, Français, Italien, Russe et Espagnol](assets/enum_values.png)


## Types d’énumération {#types-of-enum}

Les énumérations sont stockées dans le dossier **[!UICONTROL Administration > Plateforme > Énumérations]** de l’explorateur.

![Accéder aux énumérations](../config/assets/enumerations-menu.png)


Une énumération peut être : **Ouverte**, **Système**, **Émoticône** ou **Fermée**.

* Une énumération **Ouverte** permet aux utilisateurs et utilisatrices d’ajouter des valeurs directement dans les champs à partir de cette énumération.
* Une énumération **Fermée** a une liste fixe de valeurs qui ne peut être modifiée qu’à partir du dossier **[!UICONTROL Administration > Plateforme > Énumérations]** de l’explorateur.
* Une énumération **Émoticône** est utilisée pour mettre à jour la liste des émoticônes. En savoir plus
* Une énumération **Système** est associée aux champs système et est fournie avec un nom interne.

Pour les énumérations **Ouverte** et **Fermée**, des options spécifiques sont disponibles :

* L’**énumération simple** est le type standard.
* L’énumération **Cleansing des alias** est utilisée pour harmoniser les valeurs d’énumération stockées dans la base de données. [En savoir plus](#alias-cleansing)
* **Réservée à la mise en classe** est une option permettant de lier les valeurs d’un cube à cette énumération. [En savoir plus](../reporting/gs-cubes.md)


## Cleansing des alias {#alias-cleansing}

Dans les champs d’énumération, une valeur peut être sélectionnée dans la liste déroulante ou saisie manuellement si elle n’est pas disponible dans la liste. Les valeurs personnalisées peuvent être ajoutées à l&#39;énumération lorsque l&#39;option **[!UICONTROL Ouvrir]** est activée. Ces valeurs peuvent ensuite être normalisées par le biais de la normalisation des alias, qui remplace automatiquement les variations avec le terme correct (par exemple, conversion de `Adob` en `Adobe`).


>[!CAUTION]
>
>La normalisation des données est une opération critique qui affecte les valeurs de la base de données. Adobe Campaign effectue des mises à jour en masse des données, ce qui peut entraîner la suppression de certaines valeurs. Cette opération est réservée à des utilisateurs experts.

Activez l’option **[!UICONTROL Cleansing des alias]** pour utiliser les fonctionnalités de normalisation des données pour une énumération. Lorsque cette option est sélectionnée, l’onglet **[!UICONTROL Alias]** s’affiche au bas de la fenêtre.

Lorsqu’un utilisateur ou une utilisatrice saisit une valeur qui n’existe pas dans une énumération Cleasing des alias, elle est ajoutée à la liste de **valeurs**. Vous pouvez [créer des alias à partir de ces valeurs](#convert-to-alias) ou [créer de nouveaux alias](#create-alias).

### Créer un alias{#create-alias}

Pour créer un alias, procédez comme suit :

1. Cliquez sur le bouton **[!UICONTROL Ajouter]** de l’onglet **[!UICONTROL Alias]**.
1. Saisissez l’alias à convertir et sélectionnez la valeur à appliquer dans la liste déroulante.

   ![Créer un alias](assets/new-alias.png)

1. Cliquez sur **[!UICONTROL Ok]** pour confirmer.

1. Enregistrez vos modifications. Le remplacement des valeurs est effectué par le workflow **Cleansing des alias** exécuté toutes les nuits. Pour plus d’informations, consultez la section [Exécuter le cleansing des données](#running-data-cleansing).

Pour tous les champs basés sur cette énumération, lorsqu’un utilisateur ou une utilisatrice saisit la valeur **Adob** dans un champ « société » (dans la console cliente Adobe Campaign ou dans un formulaire web), cette valeur sera automatiquement remplacée par la valeur **Adobe**.

### Convertir une valeur incorrecte en alias{#convert-to-alias}

Vous pouvez également convertir une valeur d’énumération existante en alias. Procédez comme suit :

1. Dans la liste des valeurs d’une énumération, faites un clic droit et accédez à **[!UICONTROL Actions... > Convertir les valeurs en alias...]**.

   ![Convertir une valeur en alias](assets/convert-into-aliases.png)

1. Sélectionnez les valeurs à convertir en alias et cliquez sur **[!UICONTROL Suivant]**.
1. Cliquez sur **[!UICONTROL Démarrer]** pour lancer la conversion.

   Une fois l’exécution terminée, des alias sont ajoutés à la liste, dans l’onglet **Alias**. Vous pouvez associer une valeur correcte pour remplacer les entrées incorrectes. Procédez comme suit :

1. Sélectionnez une valeur à nettoyer.
1. Cliquez sur le bouton **Détail...**
1. Sélectionnez la nouvelle valeur dans la liste déroulante.

   ![Créer un alias](assets/define-new-alias.png)


>[!NOTE]
>
>Vous pouvez effectuer le suivi des occurrences d’un alias dans la colonne **[!UICONTROL Hits]** du sous-onglet **[!UICONTROL Alias]**. Cette action permet d’afficher le nombre de fois où cette valeur a été saisie.  [En savoir plus](#calculate-entry-occurrences).

### Exécuter le cleansing des données {#running-data-cleansing}

Le cleansing des données est effectué par le workflow technique **[!UICONTROL Cleansing des alias]**. Par défaut, il est exécuté quotidiennement.

Vous pouvez également déclencher le cleansing via le lien **[!UICONTROL Nettoyer les valeurs...]**.

Le lien **[!UICONTROL Paramètres avancés...]** permet de définir la date de prise en compte des valeurs collectées.

Cliquez sur le bouton **[!UICONTROL Démarrer]** pour lancer l&#39;uniformisation des données.

### Surveiller les occurrences {#calculate-entry-occurrences}

Le sous-onglet **[!UICONTROL Alias]** d’une énumération peut afficher le nombre d’occurrences d’un alias parmi toutes les valeurs renseignées. Ces informations sont une estimation qui sera affichée dans la colonne **[!UICONTROL Hits]**.

>[!CAUTION]
>
>Le calcul des occurrences de saisie d’un alias peut prendre beaucoup de temps.
>

Vous pouvez lancer manuellement le calcul des hits via le lien **[!UICONTROL Nettoyer les valeurs…]**. Pour ce faire, cliquez sur le lien **[!UICONTROL Paramètres avancés...]** et sélectionnez une ou plusieurs options.

* **[!UICONTROL Mettre à jour le nombre de hits d’alias]** : permet de mettre à jour les hits déjà calculés, à partir de la date de prise en compte renseignée.
* **[!UICONTROL Recalculer le nombre de hits d’alias depuis le début]** : permet de réinitialiser tout le calcul sur l’ensemble de la plateforme Adobe Campaign.

Vous pouvez également créer un workflow dédié afin que ce calcul s&#39;exécute automatiquement pour une période donnée, par exemple toutes les semaines.

Pour cela, créez une copie du workflow **[!UICONTROL Gestion des alias]**, modifiez le planificateur et utilisez les paramètres suivants dans l&#39;activité **[!UICONTROL Uniformisation des valeurs des énumérations]** :

* **updateHits** pour actualiser le nombre d’apparitions des alias,
* **-updateHits:full** pour recalculer tous les accès aux alias.
