---
product: campaign
title: Personnaliser la liste des émoticônes
description: Découvrez comment personnaliser la liste des émoticônes avec Adobe Campaign
feature: Email, Push
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 8a714eef-ea72-48f3-86d9-5a98b8ddcc6f
TQID: 'https://experienceleague.adobe.com/sCGiJu4peYEbt4i-NnuvOpfQp0WkG-iho-xz-4HNuvg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 75%
---
# Personnaliser la liste des émoticônes {#customize-emoticons}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter une nouvelle émoticône à l’énumération Liste des émoticônes et choisir son ordre d’affichage afin de rendre d’autres émoticônes disponibles dans la fenêtre Insérer une émoticône de vos diffusions.

>[!ENDSHADEBOX]

La liste des émoticônes affichée dans la fenêtre contextuelle est régie par une énumération. Vous pouvez ainsi afficher les valeurs contenues dans une liste pour limiter les choix de l’utilisateur ou de l’utilisatrice pour un champ donné.
Il est possible de personnaliser l’ordre des émoticônes dans la liste et d’en ajouter d’autres.

Notez que les émoticônes ne sont disponibles que pour les e-mails et les notifications push. Voir à ce propos cette [section](defining-the-email-content.md#inserting-emoticons).


## Ajout d’une nouvelle émoticône {#add-new-emoticon}

>[!CAUTION]
>
>La liste des émoticônes ne peut pas afficher plus de 81 entrées.

1. Sélectionnez la nouvelle émoticône à ajouter dans cette [page](https://unicode.org/emoji/charts/full-emoji-list.html). Notez qu’elle doit être compatible avec les différentes plateformes, telles que le navigateur et le système d’exploitation.

1. Dans l’**[!UICONTROL Explorateur]**, sélectionnez **[!UICONTROL Administration]** > **[!UICONTROL Plateforme]** > **[!UICONTROL Énumérations]**, puis cliquez sur l’énumération d’usine **[!UICONTROL Liste des émoticônes]**.

   >[!NOTE]
   >
   >Les énumérations d’usine ne peuvent être gérées que par un administrateur de votre console Adobe Campaign Classic.

   ![Explorateur avec Administration, Plateforme et Énumérations sélectionnées, et l&#39;énumération Liste d&#39;émoticônes mise en surbrillance](assets/emoticon_1.png)

1. Cliquez sur **[!UICONTROL Ajouter]**.

1. Renseignez les champs :

   * **[!UICONTROL U+]** : code de votre nouvelle émoticône. La liste des codes des émoticônes se trouve dans cette [page](https://unicode.org/emoji/charts/full-emoji-list.html).
     Pour éviter tout problème de compatibilité, nous vous conseillons de choisir des émoticônes qui sont prises en charge sur les navigateurs et sur chaque système d&#39;exploitation.

   * **[!UICONTROL Libellé]** : libellé de la nouvelle émoticône.

   ![Boîte de dialogue de valeur d’énumération avec les champs Code U+ et Libellé pour une nouvelle émoticône](assets/emoticon_5.png)

1. Cliquez sur **[!UICONTROL Ok]**, puis sur **[!UICONTROL Enregistrer]** lorsque la configuration est terminée.
Votre nouvelle émoticône sera automatiquement placée dans le magasin.

1. Pour l’afficher dans la fenêtre **[!UICONTROL Insérer une émoticône]** de vos diffusions, sélectionnez-la en double-cliquant dessus.

1. Dans la liste déroulante **[!UICONTROL Position d’affichage]**, sélectionnez la position dans laquelle votre nouvelle émoticône s’affichera. Si vous sélectionnez une position d’affichage déjà attribuée, l’émoticône existante sera automatiquement déplacée vers le magasin.

   <br>Dans cet exemple, nous avons choisi le numéro de position d’affichage 61. Si une entrée avait déjà cette position, elle serait automatiquement déplacée vers le magasin et la nouvelle entrée prendrait sa place dans la liste d’énumérations.

   ![Boîte de dialogue de valeur d’énumération avec le code U+, le libellé et le champ Ordre d’affichage définis sur 61](assets/emoticon_2.png)

1. La nouvelle émoticône a maintenant été ajoutée à l’énumération d’usine **[!UICONTROL Liste d’émoticônes]**. Vous pouvez modifier la **[!UICONTROL position d’affichage]** à tout moment ou déplacer l’émoticône vers le magasin si vous n’en avez plus besoin.

1. Pour que les modifications soient prises en compte, déconnectez-vous d’Adobe Campaign Classic, puis reconnectez-vous. Si la nouvelle émoticône n’apparaît toujours pas dans la fenêtre pop-up **[!UICONTROL Insérer une émoticône]**, vous devrez peut-être vider le cache. Pour ce faire, utilisez le menu **[!UICONTROL Fichier > Vider le cache local]**.

1. La nouvelle émoticône se trouve maintenant dans vos diffusions, dans la fenêtre pop-up **[!UICONTROL Insérer une émoticône]**, à la 61e position, suite à la configuration effectuée lors des étapes précédentes. Pour plus d&#39;informations sur l&#39;utilisation des émoticônes dans vos diffusions, consultez cette [section](defining-the-email-content.md#inserting-emoticons).

   ![Insérer une fenêtre pop-up d&#39;émoticône avec la nouvelle émoticône ajoutée à la dernière position](assets/emoticon_4.png)

1. Si les émoticônes suivantes apparaissent dans la fenêtre pop-up **[!UICONTROL Insérer une émoticône]**, cela signifie qu’elles n’ont pas été correctement configurées. Vérifiez si le code **[!UICONTROL U+]** ou la **[!UICONTROL position d’affichage]** est correcte dans la **[!UICONTROL liste des émoticônes]**.

   ![Insérer une fenêtre pop-up d&#39;émoticône avec deux icônes croix rouge marquant les émoticônes incorrectement configurées](assets/emoticon_6.png)
