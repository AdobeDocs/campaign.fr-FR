---
product: campaign
title: Bonnes pratiques relatives aux interactions Adobe Campaign
description: Recommandations relatives à la gestion du module Interaction dans Adobe Campaign
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: 28f3a5bc-67f5-413e-b2ba-35c341f9ec5f
TQID: 'https://experienceleague.adobe.com/OUP5tiLtOXdnbtE-Q-Y673b2sinBqHj3071zUMc23bc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1306'
ht-degree: 80%
---
# Bonnes pratiques relatives aux interactions {#interaction-best-practices}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment suivre les bonnes pratiques relatives aux règles d&#39;éligibilité et à la table des propositions, et comment configurer des emplacements dans un e-mail, afin d&#39;éviter tout problème et d&#39;améliorer les performances.

>[!ENDSHADEBOX]

## Recommandations générales {#general-recommendations}

Une gestion des offres efficace dans Adobe Campaign requiert une attention toute particulière. Pour éviter tout problème, vous devez trouver le juste milieu entre le nombre de contacts et le nombre de catégories d&#39;offres et le nombre d&#39;offres.

Cette section présente les bonnes pratiques pour gérer le module **nteraction** dans Adobe Campaign, y compris les règles d&#39;éligibilité, les filtres prédéfinis, les activités de workflow et les options de bases de données.

* Lors de l&#39;**implémentation et de la configuration des interactions**, vous devez tenir compte des recommandations suivantes :

  * Pour le moteur par lots (généralement utilisé dans les communications sortantes, telles que les e-mails), le débit est la préoccupation principale, car plusieurs contacts peuvent être gérés en même temps. Le goulot d’étranglement typique est la performance de la base de données.
  * La principale contrainte du moteur unitaire (généralement utilisé dans les communications entrantes, telles qu’une bannière sur un site web) est la latence, car quelqu’un attend une réponse. Le goulot d’étranglement typique est la performance du processeur.
  * La conception du catalogue d&#39;offres a un impact considérable sur la performance d&#39;Adobe Campaign.
  * Lorsque vous travaillez avec un nombre élevé d&#39;offres, il est recommandé de les diviser en plusieurs catalogues d&#39;offres.

* Retrouvez ci-dessous quelques bonnes pratiques relatives à l&#39;utilisation des **règles d&#39;éligibilité** :

  * Simplifiez les règles. La complexité des règles a une incidence sur les performances car elle étend la recherche. Une règle complexe est toute règle qui comporte plus de cinq conditions.
  * Afin d&#39;accroître la performance, les règles peuvent être décomposées en différents filtres prédéfinis partagés entre des offres multiples.
  * Placez les règles de catégorie d’offres les plus restrictives à la position la plus élevée possible dans l’arborescence. De cette manière, elles excluront le plus grand nombre de contacts en premier, réduisant ainsi le nombre de cibles et empêchant leur traitement par d’autres règles.
  * Placez les règles les plus coûteuses en termes de temps ou de traitement en bas de l’arborescence. De cette manière, ces règles seront uniquement exécutées sur l’audience cible restante.
  * Démarrez au niveau d&#39;une catégorie spécifique afin d&#39;éviter d&#39;analyser l&#39;ensemble de l&#39;arbre.
  * Pour gagner du temps de traitement, précalculez les agrégats au lieu de créer des règles complexes avec des jointures. Pour ce faire, essayez de stocker les données clientèle dans une table de référence qui peut faire l’objet de recherches dans des règles d’éligibilité.
  * Utilisez un nombre minimum de poids pour limiter le nombre de requêtes.
  * Il est recommandé de disposer d&#39;un nombre limité d&#39;offres par emplacement d&#39;offre. Cela accélère la récupération des offres dans n’importe quel emplacement donné.
  * Servez-vous d&#39;index, en particulier pour les colonnes de recherche fréquemment utilisées.

* Vous trouverez ci-dessous quelques bonnes pratiques concernant la **table de proposition** :

  * Utilisez un nombre minimum de règles pour que le traitement soit le plus rapide possible.
  * Limitez le nombre d&#39;enregistrements dans la table de propositions : conservez uniquement les enregistrements requis pour contrôler la mise à jour de son statut et ce que requièrent les règles, puis archivez-les dans un autre système.
  * Effectuez une maintenance intensive de la base de données sur la table de proposition, comme reconstruire des index ou recréer la table.
  * Limitez le nombre de propositions demandées par cible. N’en définissez pas plus que ce que vous allez réellement utiliser.
  * Dans la mesure du possible, évitez les jointures dans les critères des règles.

## Conseils pour la gestion des offres {#tips-managing-offers}

Cette section contient des conseils plus détaillés sur la gestion des offres et l&#39;utilisation du module Interaction dans Adobe Campaign.

### Plusieurs emplacements dans un e-mail {#multiple-offer-spaces}

Lorsque vous incluez des offres dans des diffusions, elles sont généralement sélectionnées en amont dans le workflow Campaign par le biais d&#39;une activité de workflow **Enrichissement** (ou d&#39;une autre activité similaire).

Lors de la sélection des offres dans une activité **Enrichissement**, vous pouvez choisir l&#39;emplacement à utiliser. Cependant, quel que soit l&#39;emplacement sélectionné, le menu de personnalisation de la diffusion dépend de l&#39;espace d&#39;offre configuré dans la diffusion.

Dans l&#39;exemple ci-dessous, l&#39;emplacement d&#39;offre sélectionné dans la diffusion est **[!UICONTROL Email (Environnement - Destinataire)]**:

![Section de sélection des offres d&#39;une diffusion avec le champ Emplacement défini sur E-mail (Environnement - Destinataire).](assets/Interaction-best-practices-offer-space-selected.png)

Si l&#39;emplacement d&#39;offre sélectionné dans la diffusion ne dispose pas d&#39;une fonction de rendu HTML configurée, vous ne la verrez pas dans le menu de diffusion et elle ne sera pas disponible pour pouvoir le sélectionner. Cette situation est indépendante de l&#39;emplacement sélectionné dans l&#39;activité **Enrichissement**.

Dans l&#39;exemple ci-dessous, la fonction de rendu HTML est disponible dans la liste déroulante, car l&#39;emplacement d&#39;offre sélectionné dans la diffusion comporte une fonction de rendu :

![Menu de champ Personalization avec propositions, proposition et option de rendu HTML mise en surbrillance.](assets/Interaction-best-practices-HTML-rendering.png)

Cette fonction insère du code tel que : `<%@ include proposition="targetData.proposition" view="rendering/html" %>`.

Lorsque vous sélectionnez la proposition, la valeur de l&#39;attribut **[!UICONTROL vue]** est la suivante :
* &quot;render/html&quot; : rendu HTML. Il utilise la fonction de rendu HTML.
* &quot;offer/view/html&quot; : contenu HTML. Il n&#39;utilise pas la fonction de rendu HTML et n&#39;inclut que le champ HTML.

Lorsque vous incluez plusieurs emplacements d&#39;offre dans une diffusion par email unique alors que seuls certains d&#39;entre eux ont des fonctions de rendu, vous devez vous rappeler des offres et des emplacements d&#39;offre correspondants, et dans ces emplacements, ceux dotés de fonctions de rendu.

Pour éviter tout problème, il est donc recommandé de définir une fonction de rendu HTML pour tous les emplacements d&#39;offre, même si le vôtre ne nécessite que du contenu HTML.

### Définition du rang dans la table du log des propositions {#rank-proposition-log-table}

Les emplacements d&#39;offre permettent de stocker des données dans la table des propositions après génération ou acceptation de propositions :

![Onglet Stockage d&#39;un emplacement avec les expressions Sur proposition et Sur statut d&#39;acceptation et chemin de stockage.](assets/Interaction-best-practices-offer-space-storage.png)

Toutefois, cela ne s&#39;applique qu&#39;aux interactions entrantes.

Il est également possible de stocker des données supplémentaires dans la table des propositions si vous utilisez les interactions sortantes, ou les offres sortantes sans le module Interaction.

Un champ de la table temporaire de workflow dont le nom correspond à celui d’un champ de la table des propositions est copié dans le même champ de la table des propositions.

Par exemple, en cas de sélection manuelle d&#39;une offre (sans le module Interaction) dans une activité de workflow **Enrichissement**, les champs standard sont définis comme suit :

![Colonnes de sortie d&#39;une activité Enrichissement avec les champs standard pour une offre sélectionnée manuellement.](assets/Interaction-best-practices-manual-offer-std-fields.png)

Il est possible d&#39;ajouter d&#39;autres champs, par exemple un champ `@rank` :

![Colonnes de sortie d&#39;une activité Enrichissement avec un champ de classement ajouté pour la proposition.](assets/Interaction-best-practices-manual-offer-add-fields.png)

Puisqu&#39;il existe un champ appelé `@rank` dans la table des propositions, la valeur contenue dans la table temporaire du workflow sera copiée.

Pour plus d&#39;informations sur le stockage de champs supplémentaires dans la table des propositions, consultez la section [Stocker le rang et le poids des offres](interaction-send-offers.md#storing-offer-rankings-and-weights).

Pour les offres sortantes avec le module Interaction, cette possibilité est utile lorsque plusieurs offres sont sélectionnées et que vous souhaitez enregistrer l&#39;ordre dans lequel elles seront affichées dans un email.

Vous pouvez également stocker des métadonnées supplémentaires directement dans la table des propositions, par exemple le niveau de dépense actuel, pour conserver des historiques enregistrés relatifs aux dépenses au moment de la génération des offres.

En cas d&#39;utilisation d&#39;une interaction sortante, il est possible d&#39;ajouter le champ `@rank` comme dans l&#39;exemple ci-dessus. Cependant, sa valeur est automatiquement définie en fonction de l&#39;ordre renvoyé par le module Interaction. Par exemple, si vous utilisez le module Interaction pour sélectionner trois offres, les valeurs 1, 2 et 3 sont renvoyées dans le champ `@rank`.

Lorsque vous utilisez le module Interaction et que vous sélectionnez manuellement des offres, l&#39;utilisateur peut combiner les deux approches. Par exemple, l&#39;utilisateur peut définir manuellement le champ `@rank` sur 1 pour l&#39;offre sélectionnée manuellement et utiliser une expression telle que `"1 + @rank"` pour les offres renvoyées par le module Interaction. En supposant que l&#39;interaction sélectionne trois offres, les offres renvoyées par les deux approches seront classées de 1 à 4 :

![Colonnes de sortie combinant l&#39;interaction d&#39;offre avec une expression de classement + 1 pour définir manuellement le classement.](assets/Interaction-best-practices-manual-offer-combined.png)

### Étendre le schéma nms:offer {#extending-nms-offer-schema}

Lors de l&#39;extension du schéma nms:offer, veillez à suivre la structure prête à l&#39;emploi déjà configurée :
* Définissez un nouveau champ pour le stockage du contenu sous `<element name="view">`.
* Un nouveau champ doit être défini deux fois. Une fois sous forme de champ XML normal, et une autre fois sous forme de champ XML CDATA en ajoutant &quot;_jst&quot; au nom. Par exemple :

  ```xml
  <element label="Price" name="price" type="long" xml="true"/>
  <element advanced="true" label="Script price" name="price_jst" type="CDATA" xml="true"/>
  ```

* Un champ contenant des URL à tracker doit être placé sous `<element name="trackedUrls">`, lequel se trouve sous `<element name="view" >`.
