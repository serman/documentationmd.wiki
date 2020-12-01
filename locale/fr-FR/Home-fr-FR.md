- [Intro](#intro)
- [À propos de Bulk Load](#--propos-de-bulk-load)
- [Interface](#interface)
- [Cas d’utilisation](#cas-d-utilisation)

# Intro

# À propos de Bulk Load

Bulk Load est une application DHIS2 pour l’interconnexion des fichiers DHIS2 et Excel. Il le fait en deux étapes :

1. Génère des modèles : Création de fichiers Excel pour un ensemble de données ou un programme particulier, prêts à être remplis avec des données.
2. Importe les données de ces modèles.

Plusieurs innovations font de Bulk Load une solution intéressante :

— Excel généré automatiquement : Il n’est pas nécessaire d’effectuer un mapping manuel entre les données DHIS et les colonnes du fichier Excel.
— **Validation** : Les cellules du fichier Excel résultant incluent une validation en fonction du type de données : nombres, jeux d’options, chaînes de caractères, dates, etc.
— Thèmes : Vous pouvez personnaliser la couleur et l’apparence d'Excel résultant, y compris un en-tête personnalisé.
— **Avancé** : Si vous avez besoin de modèles personnalisés, vous pouvez les construire en déployant un effort minimal pour le développement.

# Interface

L’interface de Bulk Load offre quatre sections principales :

— **Télécharger le modèle** crée un fichier Excel avec les champs d’un programme/ensemble de données
— **Import** **data** charge les données d’un fichier Excel
— **Thèmes** concevoir un aspect visuel personnalisé pour le fichier Excel
— **Réglages** configure et définit les options disponibles pour les modèles Bulk Load.

![intro/Untitled.png](intro/Untitled.png)

# Cas d’utilisation

Il existe un certain nombre de situations où vous pourriez avoir besoin d’utiliser Bulk Load :

— Les personnes chargées d’enregistrer les événements ou de saisir des informations pour les ensembles de données ne connaissent pas DHIS2, mais qui sont familiarisées avec les feuilles de calcul Excel.
— Il n’y a pas de moyen facile d’accéder à l’instance DHIS2, par exemple par manque d’infrastructure ou de connectivité. Dans ce cas, les tableurs offrent une solution standard presque aussi efficace que la saisie directe des données dans le DHIS2.
— Vous voulez un seul formulaire pour entrer les données de plusieurs OU à la fois.
— Vous ne voulez pas donner accès aux données existantes dans l’instance DHIS2 pour des raisons de sécurité ou de confidentialité, mais vous devez saisir les données recueillies par un utilisateur.
