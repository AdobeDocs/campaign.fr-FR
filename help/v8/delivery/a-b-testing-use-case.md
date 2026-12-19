---
product: campaign
title: Cas dʼutilisation des tests AB
description: Découvrez comment effectuer des tests A/B à lʼaide dʼun cas dʼutilisation spécifique
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4eb139a0-5342-4084-9f6d-d736e05bf1c6
TQID: 'https://experienceleague.adobe.com/rYG71DezWYLaFpxjPKrnCEQJgyDVjFfopNsr6aWtQ1w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '300'
ht-degree: 86%
---
# AB Testing : procéder aux tests AB de ce cas d’utilisation {#ab-testing-use-case}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment comparer deux contenus de diffusion par e-mail avec un workflow de ciblage et une attente de 5 jours afin de pouvoir envoyer le contenu présentant le score le plus élevé à la population qui n&#39;a pas été utilisée comme groupe de test.

>[!ENDSHADEBOX]

Dans ce cas d’utilisation, nous allons comparer deux contenus de diffusion par e-mail via un workflow de ciblage. Le message et le texte sont identiques dans les deux diffusions : seule la mise en page change.

La population ciblée est divisée en trois : deux groupes de test et la population restante. Une version différente de la diffusion est envoyée à chaque groupe de test.

Après la diffusion, une période d’attente de 5 jours est configurée avant de collecter les résultats des meilleurs taux d’ouverture. Le contenu de la diffusion dont le score est le plus élevé est alors récupéré par un script et envoyé à la population qui n’a pas été utilisée comme groupe de test.

Notez que le critère qui doit déterminer la diffusion à retenir peut varier selon vos besoins. Il peut s’agir du taux d’ouverture, du taux de clics, du taux d’inscription, de la réactivité, etc.

De plus, le test détaillé dans ce cas pratique ne concernait que deux diffusions, mais vous pouvez tester autant de versions que nécessaire. Il suffit d’ajouter des activités au workflow.

Les étapes principales pour réaliser ce cas pratique sont les suivantes :

* [Étape 1 : créer un workflow de ciblage](a-b-testing-uc-targeting-workflow.md)
* [Étape 2 : paramétrer les échantillons de population](a-b-testing-uc-population-samples.md)
* [Étape 3 : créer deux modèles de diffusion](a-b-testing-uc-delivery-templates.md)
* [Étape 4 : paramétrer les diffusions dans le workflow](a-b-testing-uc-configuring-deliveries.md)
* [Étape 5 : créer le script](a-b-testing-uc-script.md)
* [Étape 6 : définir la diffusion finale](a-b-testing-uc-final-delivery.md)
* [Étape 7 : lancer le workflow](a-b-testing-uc-start-workflow.md)
* [Étape 8 : analyser le résultat](a-b-testing-uc-analyzing.md)

**Rubriques connexes :**

* [Prise en main des tests A/B](get-started-a-b-testing.md)
* [Configuration des tests AB](configuring-a-b-testing.md)
