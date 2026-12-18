---
product: campaign
title: Création d’un workflow
description: Découvrez comment créer un workflow
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a6003fdb-1035-4b80-8831-73f30a0b4fb2
TQID: https://experienceleague.adobe.com/EzHUErLy7-OcfF0lxH4UHXm1N1HYGt6kP9Io1LIyJi4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1071'
ht-degree: 80%
---
# Création d’un workflow {#build-a-workflow}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un workflow, ajouter et lier des activités, configurer des activités avec des commentaires et dupliquer des workflows afin d’éviter les conflits et erreurs que pourraient entraîner les activités de copier-coller dans les workflows.

>[!ENDSHADEBOX]

## Création dʼun workflow {#create-a-new-workflow}

Le flux de création de workflow dépend du type de workflow. Vous pouvez ainsi :

* Créer des [workflows de ciblage](#targeting-workflows) à partir du nœud **[!UICONTROL Profils et cibles]** > **[!UICONTROL Traitements]** > **[!UICONTROL Workflows de ciblage]** de l’Explorateur ou de l’onglet **[!UICONTROL Profils et cibles]** de la page d’accueil, via le sous-onglet **[!UICONTROL Workflows de ciblage]**.

  ![Liste des workflows de ciblage sur l&#39;onglet Profils et cibles avec le bouton Créer en surbrillance](assets/create-targeting-wf.png)

* Créer des [workflows de campagne](#campaign-workflows) à partir de l&#39;onglet **[!UICONTROL Ciblage et workflows]** d&#39;une campagne.

* Créer des [workflows techniques](#technical-workflows) à partir du nœud **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Workflows techniques]** de l&#39;Explorateur. Il est pratique de créer un dossier de workflow spécifique pour enregistrer vos workflows techniques.

Pour créer un workflow, cliquez sur le bouton **[!UICONTROL Nouveau]** situé au-dessus de la liste des workflows.

![Liste des workflows de ciblage avec le bouton Nouveau en surbrillance au-dessus de la liste](assets/create_a_wf_icon.png)

Saisissez un libellé puis cliquez sur **[!UICONTROL Enregistrer]**.

## Ajout et liaison dʼactivités {#add-and-link-activities}

Vous devez maintenant définir les différentes activités et les relier entre elles dans un diagramme. À ce stade de la configuration, nous pouvons voir le libellé du diagramme et le statut du workflow (Modification en cours). La section inférieure de la fenêtre est utilisée pour modifier le diagramme uniquement. Elle contient une barre d’outils, une palette d’activités (à gauche) et le diagramme lui-même (à droite).

![Éditeur de workflow avec libellé, statut En édition, barre d&#39;outils, palette d&#39;activités et zone de diagramme vide](assets/new-workflow-2.png)

>[!NOTE]
>
>Si la palette n&#39;est pas visible, cliquez sur le premier bouton de la barre d&#39;outils de workflow pour qu&#39;elle s&#39;affiche.

Les activités sont regroupées par catégories sous les onglets de la palette. Les onglets et activités disponibles peuvent varier en fonction du type de workflow (technique, de ciblage ou workflow de campagne).

* Le premier onglet contient les activités de ciblage et de manipulation de données. Ces activités sont détaillées dans la section [Activités de ciblage](targeting-activities.md).
* Le deuxième Onglet contient les activités de planification qui servent principalement à coordonner les autres. Elles sont détaillées dans la section [Activités d&#39;ordonnancement](flow-control-activities.md).
* Le troisième onglet contient les outils et les actions utilisables dans le workflow. Ces activités sont décrites en détail dans la section [Activités d&#39;action](action-activities.md).
* Le quatrième onglet regroupe les activités qui dépendent d&#39;un événement particulier, par exemple la réception d&#39;un email ou l&#39;arrivée d&#39;un fichier sur un serveur. Ces activités sont décrites en détail dans la section [Activités événementielles](event-activities.md).

Pour construire le diagramme

1. Ajoutez une activité en la sélectionnant dans la palette et en la déplaçant jusqu&#39;au diagramme par un glisser-déposer.

   Positionnez une activité de type **Début**, puis une activité de type **Diffusion** sur le diagramme.

   ![Diagramme sur lequel sont déposées une activité Début et une activité Diffusion](assets/new-workflow-3.png)

1. Reliez les deux activités en sélectionnant la transition de l&#39;activité **Début** et en la relâchant sur l&#39;activité **Diffusion**.

   ![Activité Début liée par une transition vers l&#39;activité Diffusion](assets/new-workflow-4.png)

   Vous pouvez relier automatiquement une activité à celle qui la précède en déposant la nouvelle activité directement sur l&#39;extrémité de la transition.

1. Ajoutez les activités dont vous avez besoin et reliez-les entre elles, comme sur le diagramme ci-dessous.

   ![Diagramme de workflow liant le début, la diffusion, la validation, le contrôle de la diffusion et la fin avec des transitions Oui et Non](assets/new-workflow-5.png)

>[!CAUTION]
>
>Vous pouvez copier et coller des activités dans un même workflow. Toutefois, nous vous déconseillons de copier et coller des activités dans différents workflows. Certains paramètres associés à des activités telles que Diffusions et Planificateur peuvent entraîner des conflits et des erreurs lors de l&#39;exécution du workflow de destination. Nous vous recommandons plutôt de **dupliquer** les workflows. Pour plus dʼinformations, consultez la section [Duplication des workflows](#duplicate-workflows).

Lʼaffichage et la mise en page du diagramme peuvent être modifiés à lʼaide des éléments suivants :

* **Utilisation de la barre d’outils**

  La barre d&#39;outils de l&#39;éditeur de diagramme permet d&#39;accéder aux fonctions de mise en page et d&#39;exécution du workflow.

  ![Barre d&#39;outils d&#39;édition de diagrammes surlignée au-dessus d&#39;un workflow avec requêtes, union, déduplication, partage et diffusions](assets/wf-toolbar.png)

  Vous pouvez ainsi adapter la mise en page de l&#39;éditeur : affichage de la palette et de la vue d&#39;ensemble, taille et alignement des objets graphiques.

  ![Groupes de la barre d&#39;outils : affichage et mise en page, suivi et exécution, plus le bouton Propriétés](assets/s_user_segmentation_toolbar.png)

  Les icônes relatives à la progression et l’affichage des logs sont présentées en détail dans les sections suivantes :

  * [Afficher la progression](monitor-workflow-execution.md#displaying-progress)
  * [Afficher les logs](monitor-workflow-execution.md#displaying-logs)

* **Alignement des objets**

  Pour aligner les icônes, sélectionnez-les et cliquez sur l&#39;icône **[!UICONTROL Aligner verticalement]** ou **[!UICONTROL Aligner horizontalement]**.

  Utilisez la touche **CTRL** pour sélectionner plusieurs activités discontinues ou désélectionner une ou plusieurs activités d’une sélection. Cliquez sur l’arrière-plan du diagramme pour tout désélectionner.

* **Gestion des images**

  Vous pouvez personnaliser l’image d’arrière-plan du diagramme et les images associées aux différentes activités. Consultez la section [Modification des images dʼactivité](change-activity-images.md).

## Configuration des activités {#configure-activities}

Double-cliquez sur une activité pour la paramétrer ou cliquez avec le bouton droit et choisissez **[!UICONTROL Ouvrir…]**.

>[!NOTE]
>
>Les activités de workflow de campagne sont présentées dans la section [À propos des activités de workflow](activities.md).

Le premier onglet contient le paramétrage de base. L’onglet **[!UICONTROL Avancé]** contient des paramètres supplémentaires, qui permettent notamment de définir le comportement en cas d’erreur ainsi que la durée d’exécution de l’activité, et de saisir un script d’initialisation.

Pour une meilleure compréhension des activités et une meilleure lisibilité des workflows, vous pouvez saisir des commentaires dans les activités.

![Onglet Avancé de l&#39;activité Requête avec un commentaire saisi dans le champ Commentaire](assets/example1-comment.png)

Ces commentaires s&#39;afficheront automatiquement quand des opérateurs balayeront du curseur l&#39;activité.

![Texte de commentaire affiché dans une info-bulle lorsque le pointeur se trouve sur l&#39;activité Partage dans le diagramme](assets/example2-comment.png)


## Les modèles de workflows {#workflow-templates}

Les modèles de workflows contiennent la configuration globale des propriétés et éventuellement d’un ensemble d’activités concaténées dans un diagramme. Cette configuration peut être réutilisée pour créer des workflows dont certains éléments sont préconfigurés.

Vous pouvez créer de nouveaux modèles de workflows à partir de modèles existants ou transformer directement un workflow en modèle.

Les modèles de workflows sont stockés dans le nœud **[!UICONTROL Ressources > Modèles > Modèles de workflow]** de l&#39;Explorateur.

En plus des propriétés habituelles des workflows, les propriétés du modèle permettent d&#39;indiquer le dossier d&#39;exécution des workflows créés à partir de ce modèle.

![Onglet Général des propriétés du workflow avec le sélecteur Dossier d’exécution ouvert dans le dossier Workflows](assets/wf-template-properties.png)

## Duplication de workflows {#duplicate-workflows}

Vous pouvez dupliquer différents types de workflows. Une fois le workflow dupliqué, ses modifications ne sont pas appliquées à la copie de celui-ci.

Adobe recommande de dupliquer un workflow plutôt que d’effectuer un copier/coller d’activités. Lorsqu’une activité est copiée, tous ses paramètres sont conservés. Pour les activités de canal, l’objet de diffusion associé à l’activité est également copié, ce qui peut entraîner des problèmes majeurs.

1. Cliquez avec le bouton droit de la souris sur un workflow.
1. Cliquez sur **Dupliquer**.

   ![Liste des workflows avec le menu contextuel ouvert et l’option Dupliquer mise en surbrillance](assets/duplicate-workflows.png)

1. Dans la fenêtre du workflow, modifiez le libellé du workflow.
1. Cliquez sur **Enregistrer**.

