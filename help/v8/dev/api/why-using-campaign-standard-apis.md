---
title: Pourquoi utiliser les API de Campaign Standard ?
description: Découvrez les API de Campaign Standard et pourquoi les utiliser.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: ef045e5d-cd02-44a0-9a1e-d468483a38d9
TQID: 'https://experienceleague.adobe.com/LQcvDU0T852Mq-1DtFQSsQ-Wpg5eQfh5I7--MsfNBqU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 67%
---
# Pourquoi utiliser les API de Campaign Standard ? {#why-using-campaign-standard-apis}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment les API Campaign Standard permettent aux systèmes existants de s’intégrer à la plateforme Campaign afin que vous puissiez résoudre des problèmes concrets en temps réel. Apprenez également comment importer des requêtes d’API préconçues dans Postman.

>[!ENDSHADEBOX]

Adobe Campaign Standard fournit des API qui permettent aux systèmes existants de s’intégrer à la plateforme Campaign pour résoudre des problèmes concrets en temps réel.

Les sites web publics, comme les pages d’opt-in ou d&#39;opt-out, doivent se connecter aux systèmes principaux pour stocker les informations de profil. Les systèmes principaux tels qu’Adobe Campaign offrent la souplesse et la puissance nécessaires pour ingérer les données de profil et leur appliquer des opérations personnalisées.

Voici quelques exemples :

* Inscription en ligne de prospects.
* Gestion des profils de clients existants et des préférences en matière de communication marketing.
  <!--* Event based transactional communication triggering – order confirmation, booking Itinerary, password reset, etc.-->
* Communication par email en cas d’abandon d’un panier d’achat.

Les landing pages d’inscription permettent aux clients ou aux prospects d’enregistrer leur nom et leur adresse email. Une fois que Campaign Standard a capturé les informations de profil et les préférences, il peut envoyer des messages personnalisés en fonction des centres d’intérêt de la personne.

Ces messages sont élaborés à l’aide des éléments suivants :

1. Formulaire d’enregistrement avec des écouteurs (listeners) d’API Campaign.

   ![texte alternatif](assets/apis_uc1.png)

1. Actions personnalisées à effectuer en fonction des cases à cocher. Un client sélectionnant « Offres spéciales par e-mail » recevrait un e-mail personnalisé différent avec un bon cadeau par rapport au processus d’enregistrement normal.

   ![texte alternatif](assets/apis_uc2.png)

1. Un profil peut modifier ses détails après avoir cliqué sur le lien « Mettre à jour les détails » dans l’e-mail. Le profil est alors sur la page « Mettre à jour votre profil et les détails de vos préférences ». Pour effectuer l’opération, les informations de profil (Pkey) sont transmises au serveur Campaign et le profil est récupéré et représenté. Une fois que le profil clique sur le bouton « Mettre à jour », les informations sont mises à jour dans le système (via une commande PATCH).

   ![texte alternatif](assets/apis_uc3.png)

Un ensemble de requêtes est disponible pour mieux vous familiariser avec les requêtes d’API Campaign Standard. Cet ensemble au format JSON met à votre disposition des requêtes d’API prédéfinies représentant des cas pratiques courants.

Les étapes ci-dessous décrivent un cas pratique détaillé pour importer et utiliser la collection pour créer un profil dans la base de données Campaign Standard.

>[!NOTE]
>
>Notre exemple utilise Postman. Cependant, n’hésitez pas à utiliser votre client REST préféré.

1. Téléchargez la collection JSON en cliquant [ici](https://helpx.adobe.com/content/dam/help/en/campaign/kb/working-with-acs-api/_jcr_content/main-pars/download_section/download-1/KB_postman_collection.json.zip).

1. Ouvrez Postman, puis sélectionnez le menu **Fichier** / **Importer** .

1. Faites glisser et déposez le fichier téléchargé dans la fenêtre. Les requêtes d’API prédéfinies s’affichent, prêtes à être utilisées.

   ![texte alternatif](assets/postman_collection.png)

1. Sélectionnez la requête **Créer un profil**, puis mettez à jour la requête POST et l’onglet **En-têtes** avec vos propres informations (&lt;ORGANIZATION>, &lt;API_KEY>, &lt;ACCESS_TOKEN>). Voir à ce sujet la section [Configuration de l&#39;accès à l&#39;API](setting-up-api-access.md).

   ![texte alternatif](assets/postman_uc1.png)

1. Renseignez l’onglet **Corps** avec les informations que vous souhaitez ajouter au nouveau profil, puis cliquez sur le bouton **Envoyer** pour exécuter la requête.

   ![texte alternatif](assets/postman_uc2.png)

1. Une fois un objet créé, une clé primaire (PKey) lui est associée. Elle est visible dans la réponse à la requête, ainsi que d’autres attributs.

   ![texte alternatif](assets/postman_uc3.png)

1. Ouvrez votre instance Campaign Standard, puis vérifiez que le profil est créé, avec toutes les informations issues de la payload.

   ![Texte alternatif](assets/postman_uc4.png)
