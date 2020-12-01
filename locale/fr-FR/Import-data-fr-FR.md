- [Importer des données](#importer-des-donn-es)
  * [Dupliqués et mises à jour](#dupliqu-s-et-mises---jour)
    + [Exemple de détection de doublons (pour les événements)](#exemple-de-d-tection-de-doublons--pour-les--v-nements-)
    
# Importer des données

L’importation de données lit le fichier Excel modèle rempli de données et insère les données dans le modèle de données correspondant dans l’instance.

![import/Untitled.png](import/Untitled.png)

Bulk Load peut être [configuré pour vous permettre de sélectionner l’OU lors de l’importation] (Bulk%20Load%20Configuration.md). Dans ce cas, le menu de sélection des OU apparaît et vous permet de choisir une seule OU à laquelle toutes les données seront affectées.

![import/Untitled%201.png](import/Untitled%201.png)

## Dupliqués et mises à jour

Selon les informations disponibles dans la colonne « event id », les données seront interprétées de différentes manières.

![import/Untitled%202.png](import/Untitled%202.png)

— **L’identifiant de l’événement est vide:** Bulk Load traitera la rangée comme un nouvel événement. Dans ce cas, cependant, l’algorithme de détection des doublons agira (voir ci-dessous).
— **L’ID de l’événement n’est pas vide** : Bulk Load tiendra compte du fait que nous voulons mettre à jour un événement existant avec le même « Event ID ».

### Exemple de détection de doublons (pour les événements)

Vous pouvez configurer la fonction de détection des doublons dans la section des paramètres. Avant d’importer les données, Bulk Load passera en revue chaque élément pour déduire s’ils existent déjà dans le système. Si des éléments en double sont trouvés, l’utilisateur peut décider d’importer seulement les nouveaux enregistrements, tous les enregistrements ou d’annuler le processus.

![import/Untitled%203.png](import/Untitled%203.png)

