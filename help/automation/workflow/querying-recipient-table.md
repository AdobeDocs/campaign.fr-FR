---
product: campaign
title: Effectuer une requête sur la table des destinataires
description: Découvrez comment effectuer une requête sur la table des destinataires.
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 7f859ce9-7ab8-46e1-8bd6-43aaffe30da2
TQID: 'https://experienceleague.adobe.com/puAVnnwm21KiCWWCR5ZaexXnqysPINAkWAlcnR-gr1g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '624'
ht-degree: 72%
---
# Requête de la table des destinataires {#querying-recipient-table}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment choisir les colonnes de sortie, trier les résultats, combiner les conditions de filtrage et prévisualiser le résultat de la requête dans le requêteur générique afin de récupérer les destinataires qui remplissent plusieurs conditions.

>[!ENDSHADEBOX]

Dans cet exemple, vous allez récupérer les noms et emails des destinataires dont le domaine d&#39;email est &quot;free.fr&quot; et non domiciliés à Paris.

* Quelle table doit-on sélectionner ?

  Table des personnes destinataires (nms:recipient).

* Champs à sélectionner en colonnes de sortie.

  Email, Nom, Ville et Numéro de compte.

* En fonction de quels critères seront filtrés les destinataires ?

  En fonction de la ville de résidence et du domaine d&#39;email.

* Y a-t-il tri ?

  Oui, en fonction du **[!UICONTROL N° de compte]** et du **[!UICONTROL Nom]**.

Pour réaliser cet exemple, les étapes sont les suivantes :

1. Cliquez sur **[!UICONTROL Outils > Requêteur générique…]** et choisissez la table **Personnes destinataires** (**nms:recipient**). Cliquez sur **[!UICONTROL Suivant]**.
1. Sélectionnez : **[!UICONTROL Nom]**, **[!UICONTROL Prénom]**, **[!UICONTROL Email]**, **[!UICONTROL Ville]** et **[!UICONTROL Numéro de compte]**. Ces champs sont alors ajoutés à **[!UICONTROL Colonnes de sortie]**. Cliquez sur **[!UICONTROL Suivant]**.

   ![Données à extraire avec les champs E-mail, Nom, Prénom, Ville et N° de compte dans les colonnes de sortie](assets/query_editor_03.png)

1. Triez les colonnes pour les afficher dans le bon ordre. Ici, triez les numéros de compte dans l’ordre décroissant et les noms par ordre alphabétique. Cliquez sur **[!UICONTROL Suivant]**.

   ![Étape de tri avec le numéro de compte trié par ordre décroissant et le nom trié par ordre croissant](assets/query_editor_04.png)

1. Dans la fenêtre **[!UICONTROL Filtrage des données]**, affinez votre recherche en sélectionnant **[!UICONTROL Critères de filtrage]**. Cliquez sur **[!UICONTROL Suivant]**.
1. La fenêtre **[!UICONTROL Elément de la cible]** sert à renseigner les paramètres de filtrage.

   Définissez la condition de filtrage suivante : les destinataires ont un domaine d’e-mail correspondant à « free.fr ». Pour cela, sélectionnez **Domaine d&#39;e-mail (@email)** dans la colonne **[!UICONTROL Expression]** et choisissez **égal à** dans la colonne **[!UICONTROL Opérateur]**. Enfin, renseignez « free.fr » dans la colonne **[!UICONTROL Valeur]**.

   ![Étape de l&#39;élément cible avec le filtre Domaine de l&#39;e-mail (@domain) égal à orange.co.uk et le résumé de la requête](assets/query_editor_05.png)

1. Si besoin, cliquez sur le bouton **[!UICONTROL Répartition des valeurs]** pour obtenir une répartition en fonction du domaine d’e-mail des prospects. Un pourcentage est disponible pour chaque domaine d’e-mail de la base de données. Les domaines autres que « orange.co.uk » sont affichés jusqu’à ce que le filtre soit appliqué.

   Le résumé de la requête s&#39;affiche au bas de la fenêtre, soit : **Domaine de l&#39;email égal à &#39;free.fr&#39;**.

1. Cliquez sur l&#39;onglet **[!UICONTROL Aperçu]** pour avoir une première idée du résultat de la requête. Seuls les destinataires avec des domaines d&#39;email &quot;free.fr&quot; sont affichés.

   ![Onglet Aperçu de l’élément cible répertoriant uniquement les destinataires avec une adresse e-mail orange.co.uk](assets/query_editor_nveau_17.png)

1. Modifiez la requête pour obtenir des contacts non domiciliés à Paris.

   Sélectionnez **[!UICONTROL Ville (location/@city)]** dans la colonne **[!UICONTROL Expression]**, l&#39;opérateur **[!UICONTROL différent de]** et saisissez **[!UICONTROL Paris]** dans l&#39;autre colonne **[!UICONTROL Valeur]**.

   ![Étape de l&#39;élément cible avec la condition Ville (emplacement/@city) différente de Londres ajoutée au filtre](assets/query_editor_08.png)

1. Vous accédez alors à la fenêtre **[!UICONTROL Formatage des données]**. Vérifiez l’ordre des colonnes. Déplacez la colonne « Ville » pour la remonter après la colonne « Numéro de compte ».

   Décochez la ligne &quot;Prénom&quot; pour ne plus l&#39;afficher en résultat.

   ![Étape de mise en forme des données avec l&#39;ordre des colonnes et la colonne Prénom décochée](assets/query_editor_nveau_15.png)

1. Dans la fenêtre **[!UICONTROL Prévisualisation des données]**, cliquez sur **[!UICONTROL Lancer la prévisualisation des données]**. Cette fonction calcule le résultat de la requête.

   L&#39;onglet **[!UICONTROL Résultat en colonnes]** vous présente le résultat de la requête en colonnes.

   Le résultat affiche l’ensemble des destinataires avec un domaine d’e-mail « orange.co.uk » qui ne vivent pas à Londres. La colonne « Prénom » n’est pas affichée, car elle n’a pas été cochée lors de l’étape précédente. Les numéros de compte sont triés par ordre décroissant.

   ![Aperçu des données avec l’onglet Résultats de colonne indiquant le numéro de compte, la ville, l’adresse e-mail et le nom du résultat de la requête](assets/query_editor_nveau_12.png)

   L&#39;onglet **[!UICONTROL Résultat XML]** montre le résultat au format XML.

   ![Aperçu des données avec l’onglet Résultat XML affichant le résultat de la requête en tant qu’éléments XML du destinataire](assets/query_editor_nveau_13.png)

   L’onglet **[!UICONTROL Requêtes SQL générées]** vous présente le résultat de la requête en langage SQL.

   ![Aperçu des données avec l&#39;onglet Requêtes SQL générées affichant l&#39;instruction SELECT de la requête](assets/query_editor_nveau_14.png)
