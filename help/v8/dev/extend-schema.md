---
title: Extension de schémas Campaign
description: Découvrez comment étendre les schémas Campaign
feature: Schema Extension, Data Model
role: Developer
level: Intermediate, Experienced
exl-id: e4dcb228-0683-437a-88cd-bd7ed33da921
TQID: 'https://experienceleague.adobe.com/KxMO1S6yuFZUJAUIeSaF-J-s-SBLoODGWcOxImPONg0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '401'
ht-degree: 61%
---
# Extension dʼun schéma{#extend-schemas}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un schéma d’extension, mettre à jour la structure de la base de données et adapter le formulaire de saisie afin de pouvoir personnaliser le modèle de données Campaign pour répondre aux besoins de votre implémentation.

>[!ENDSHADEBOX]

En tant qu&#39;utilisateur technique, vous pouvez personnaliser le modèle de données Campaign pour répondre aux besoins de votre implémentation. Vous pouvez notamment ajouter des éléments à un schéma existant, modifier un élément dans un schéma ou supprimer des éléments.

Les étapes clés de personnalisation du modèle de données Campaign sont les suivantes :

1. Création d&#39;un schéma d&#39;extension
1. Mise à jour de la base de données Campaign
1. Adaptation du formulaire de saisie

>[!CAUTION]
>Le schéma natif ne doit pas être modifié directement. Si vous devez adapter un schéma natif, vous devez l’étendre.

Pour une meilleure compréhension des tables intégrées de Campaign et de leur interaction, consultez la section [Prise en main du modèle de données de Campaign](datamodel.md). Consultez également les recommandations lors de la création d’un schéma dans [Créer un schéma dans Campaign](create-schema.md).

Pour étendre un schéma, procédez comme suit :

1. Accédez au dossier **[!UICONTROL Administration > Configuration > Schémas de données]** dans l&#39;Explorateur.
1. Cliquez sur le bouton **Nouveau** et sélectionnez **[!UICONTROL Étendre les données d&#39;une table à l&#39;aide d&#39;un schéma d&#39;extension]**.

   ![Étape de type schéma avec Extension des données de la table à l&#39;aide d&#39;un schéma d&#39;extension sélectionné](assets/extend-schema-option.png)

1. Identifiez le schéma natif à étendre et sélectionnez-le.

   ![La boîte de dialogue de sélection du schéma Source a été filtrée sur le destinataire, avec Destinataires (nms) sélectionnés](assets/extend-schema-select.png)

   Par convention, nommez le schéma d’extension de la même manière que le schéma natif et utilisez un espace de noms personnalisé.  Notez que certains espaces de noms sont internes uniquement. [En savoir plus](schemas.md#reserved-namespaces)

   ![Étape des paramètres de schéma pour le schéma d&#39;extension avec espace de noms cus, destinataire du nom et libellé Destinataires](assets/extend-schema-validate.png)

1. Une fois dans l&#39;éditeur de schémas, ajoutez les éléments dont vous avez besoin à l&#39;aide du menu contextuel, puis enregistrez votre schéma.

   ![Éditeur de schémas avec le menu Insertion ouvert sur Attribut, répertoriant les types Chaîne, Booléen, Entier, Date et autres](assets/extend-schema-edit.png)

   Dans l’exemple ci-dessous, nous ajoutons l’attribut **MembershipYear**, fixons une limite de longueur pour le nom (cette limite remplacera la valeur par défaut) et supprimons la date de naissance du schéma prédéfini.

   ![Schéma d&#39;extension XML ajoutant MembershipYear, une longueur de 50 caractères lastName et supprimant bornDate](assets/extend-schema-sample.png)

   ```xml
   <srcSchema created="YYYY-MM-DD" desc="Recipient table" extendedSchema="nms:recipient"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient" lastModified="YYYY-MM-DD"
           mappingType="sql" name="recipient" namespace="cus" xtkschema="xtk:srcSchema">
    <element desc="Recipient table" img="nms:recipient.png" label="Recipients" labelSingular="Recipient" name="recipient">
       <attribute label="Member since" name="MembershipYear" type="long"/>
       <attribute length="50" name="lastName"/>
       <attribute _operation="delete" name="birthDate"/>
   </element>
   </srcSchema>
   ```

1. Déconnectez-vous et reconnectez-vous à Campaign pour vérifier la mise à jour de la structure du schéma dans l&#39;onglet **[!UICONTROL Structure]**.

   ![Onglet Structure du schéma cus:recipient répertoriant les champs, y compris le nouveau membre depuis le champ](assets/extend-schema-structure.png)

1. Mettez à jour la structure de la base de données pour appliquer vos modifications. [En savoir plus](update-database-structure.md)

1. Une fois les modifications implémentées dans la base de données, vous pouvez adapter le formulaire de saisie du destinataire pour rendre vos modifications visibles. [En savoir plus](forms.md)
