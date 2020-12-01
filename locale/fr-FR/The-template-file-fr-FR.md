- [Le fichier modèle](#le-fichier-mod-le)
  * [Colonnes communes pour les événements](#colonnes-communes-pour-les--v-nements)
  * [Colonnes communes pour les ensembles de données](#colonnes-communes-pour-les-ensembles-de-donn-es)
  * [Colonnes du modèle de données](#colonnes-du-mod-le-de-donn-es)


# Le fichier modèle

Le fichier modèle est un fichier Excel qui contient les informations de mise en correspondance pour corréler les colonnes de la feuille de calcul avec les métadonnées du système DHIS2.

Le fichier comporte de nombreuses pages ; cependant, seule la page de saisie des données doit être éditée. Les autres pages contiennent des informations internes pour le chargement en vrac.

![thetemplatefile/Untitled.png](thetemplatefile/Untitled.png)

La page « Saisie de données » contient des colonnes qui ne dépendent pas du modèle de données ou les colonnes représentant le modèle de données.

![thetemplatefile/Untitled%201.png](thetemplatefile/Untitled%201.png)

## Colonnes communes pour les événements

— **Unité d’organisation** : Sélectionnez l’une des OU existantes ou entrez une nouvelle OU. Excel se plaindra si vous en ajoutez une nouvelle.
— **Latitude-Longitude** : Utile pour ajouter des informations supplémentaires sur l’OU, en particulier lorsqu’elle n’est pas dans le système.
— **Etablissement déclarant : ** Complétez si les données proviennent d’une institution.
— **Event ID:** En général, ce champ est vide : DHIS2 affectera l’ID de l’événement à l’événement lors de l’importation. Si le modèle est prérempli de données, toutes ces données sont accompagnées d’un Event ID
— **Date de Biossay:** Date de l'événement.

## Colonnes communes pour les ensembles de données

— **Unité d’organisation**
— **Période
— **CO_RA_Data_Sources**

![thetemplatefile/Untitled%202.png](thetemplatefile/Untitled%202.png)

## Colonnes du modèle de données

Le reste des colonnes est propre à chaque modèle de données, et les champs représentant les jeux d’options contiennent des listes déroulantes permettant de sélectionner des éléments.
***
<img align="left » width="32" height="32" src="icons/warning.png">

*La validation pour un *dropdown* dans Excel n’est pas obligatoire. Autrement dit, vous pouvez toujours taper une option non disponible dans la liste déroulante. La cellule affichera une erreur, et vous pouvez toujours enregistrer le fichier ; cependant, il produira une erreur lors de l’importation des données dans DHIS2.*

***

![thetemplatefile/Untitled%203.png](thetemplatefile/Untitled%203.png)
