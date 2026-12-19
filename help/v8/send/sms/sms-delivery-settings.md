---
title: Paramètres de diffusion SMS
description: Découvrir comment configurer une diffusion SMS
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: c4d500ef-2339-491f-9ae2-9bfaf72088a9
TQID: 'https://experienceleague.adobe.com/SUOihPjlej-JYbpNBWLCIhWhM2NrUpz0pMuO3NAaCWM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '851'
ht-degree: 86%
---
# Paramètres de diffusion SMS {#sms-settings}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer les champs de l&#39;onglet SMS, tels que l&#39;adresse de l&#39;expéditeur, le mode de transmission et le nombre maximal de SMS par message, dans un modèle de diffusion afin d&#39;éviter de répéter les paramètres pour chaque diffusion SMS.

>[!ENDSHADEBOX]

Les paramètres techniques nécessaires à une diffusion par SMS sont les suivants :

* Le compte externe SMPP pour le routage des messages. [En savoir plus](smpp-external-account.md#smpp-connection-settings)
* Configurer l’onglet SMS. [Voici comment procéder](#sms-tab)

Vous pouvez configurer toutes ces options dans un modèle de diffusion afin d’éviter d’avoir à définir les paramètres de chaque création de diffusion SMS.

## Configurer l’onglet SMS {#sms-tab}

![Onglet SMS des propriétés de la diffusion avec les paramètres généraux et la table des paramètres SMPP facultatifs (TLV)](assets/send_settings.png){zoomable="yes"}

Voici les informations dont vous avez besoin pour remplir ce formulaire. Chaque champ est expliqué ci-dessous :

* **[!UICONTROL Adresse d’expédition]**

  Ce champ est facultatif. Il permet d&#39;écraser l&#39;adresse de l&#39;expéditeur (oADC). Le contenu de ce champ est placé dans le champ *source_addr* du PDU SUBMIT_SM.

  Le champ est limité à 21 caractères par la spécification SMPP, mais certains fournisseurs peuvent autoriser des valeurs plus longues. Notez également que des restrictions très strictes peuvent être appliquées dans certains pays (longueur, contenu, caractères autorisés, etc.). Ainsi, vous devrez peut-être vérifier que le contenu que vous placez ici est légal. Faites particulièrement preuve de prudence lorsque vous utilisez des champs personnalisés.

  Si ce champ est laissé vide, la valeur du champ Numéro source défini dans le compte externe sera utilisée. Si les deux valeurs sont vides, le champ *source_addr* est vide.

* **[!UICONTROL Identifiant service ou programme]**

  >[!NOTE]
  >
  >L’utilisation de cette fonctionnalité est déconseillée. Les paramètres SMPP facultatifs offrent une mise en œuvre beaucoup plus flexible.
  >
  >Les deux fonctionnalités ne peuvent pas être utilisées en même temps.

  Associé au paramètre de compte externe correspondant, permet d’envoyer un paramètre facultatif avec chaque MT. Ce champ définit la partie valeur du fichier TLV.

* **[!UICONTROL Mode de transmission]**

  Ce champ indique le type de SMS que vous souhaitez transférer : messages normaux ou flash, stockés sur le mobile ou la carte SIM. Ce paramètre est transmis dans le champ facultatif dest_addr_subunit du PDU SUBMIT_SM.

  * **Flash** définit la valeur sur 1. Cela envoie un message Flash qui s&#39;affiche sur le mobile et n&#39;est pas stocké en mémoire.
  * **Normal** définit la valeur sur 0. Cela envoie un message normal.
  * **Enregistrer sur mobile** définit la valeur sur 2. Cela dit au téléphone de stocker le SMS dans la mémoire interne.
  * **Enregistrer sur le terminal** définit la valeur sur 3. Cela indique au téléphone de stocker le SMS dans la carte SIM.

* **[!UICONTROL Priorité, type de communication]**

  Ces champs sont ignorés par le connecteur SMPP étendu.

* **[!UICONTROL Nombre maximal de SMS par message]**

  Ce paramètre ne fonctionne que si le paramètre Payload du message est désactivé (voir dans les paramètres du compte externe pour plus d’informations). Si le message nécessite plus de SMS que cette valeur, une erreur est déclenchée.

  Le protocole SMS limite les SMS à 255 parties, mais certains téléphones portables ont du mal à assembler de longs messages avec plus de 10 parties environ, la limite dépend du modèle exact. Si vous voulez ne pas prendre de risque, ne dépassez pas 5 parties par message.

  En raison du fonctionnement des messages personnalisés dans Adobe Campaign, la taille des messages peut varier, de sorte qu’un grand nombre de messages très longs peut augmenter considérablement les coûts d’envoi : le définir sur une valeur raisonnable permet de contrôler ces coûts.

  Spécifier 0 désactive la limite.

* **[!UICONTROL Paramètres SMPP facultatifs (TLV)]**
Vous pouvez spécifier des champs supplémentaires à envoyer en tant que paramètres SMPP facultatifs (TLV). Ces champs supplémentaires sont envoyés avec chaque MT et les champs personnalisés permettent d’avoir des valeurs différentes pour chaque MT.
Le tableau répertorie les paramètres facultatifs à envoyer avec chaque message. Les colonnes contiennent les informations suivantes :
  * **Libellé** : il s’agit d’un libellé de forme libre facultatif. Il n’est pas transmis au fournisseur. Vous pouvez fournir une description textuelle du paramètre.
  * **Balise** : valeur de balise, au format décimal (par exemple, 12345) ou hexadécimal avec le préfixe 0x (par exemple, 0x12ab). Les balises peuvent aller entre 0 et 65535. Demandez au fournisseur de services SMPP les balises qu’il prend en charge.
  * **Valeur** : valeur à envoyer dans le paramètre facultatif. Il s’agit d’un champ personnalisé.
  * **Format** : codage utilisé pour le paramètre. Vous pouvez sélectionner n’importe quel codage de texte pris en charge ou les formats binaires les plus courants. Demandez au fournisseur de services SMPP le format requis.
  * **Longueur maximale** : nombre maximal d’octets pour ce paramètre. Ceci est ignoré pour les champs binaires, car les champs binaires ont une taille fixe.

* **[!UICONTROL Utiliser des formats binaires pour TLV]**

  Campaign prend en charge l’envoi de TLV au format binaire. Le fichier binaire se limite à l’envoi de nombres.

  Comme les champs personnalisés génèrent toujours du texte, le champ personnalisé doit contenir une représentation décimale du nombre (toute chaîne est correcte tant qu’elle ne contient que des chiffres). Les valeurs peuvent être signées ou non, le moteur de personnalisation les convertit simplement en la bonne représentation binaire.

  Lors de l’utilisation de formats binaires, les valeurs spéciales «  » (chaîne vide), « null » et « undefined » désactivent complètement le champ sans générer d’erreur. Dans ces 3 cas spéciaux, la balise n’est pas transmise du tout. Cela permet de transmettre un TLV spécifique uniquement pour certains messages lorsque vous utilisez du code JavaScript soigneusement conçu dans le champ de personnalisation.

  >[!NOTE]
  >
  >Les formats binaires sont toujours codés dans un format big-endian.

