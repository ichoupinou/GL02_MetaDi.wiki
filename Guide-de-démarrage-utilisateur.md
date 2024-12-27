# Guide de démarrage utilisateur - SRYEM
Ce guide vous accompagnera dans l'utilisation du logiciel SRYEM (Sealand Republic Youth Education Ministry), conçu pour la gestion et la création d'examens au format GIFT.
## Table des matières

[Présentation générale](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#pr%C3%A9sentation-g%C3%A9n%C3%A9rale)

[Fonctionnalités principales](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#fonctionnalit%C3%A9s-principales)

[Comment démarrer](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#comment-d%C3%A9marrer)

[Guide pas à pas des fonctionnalités](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#guide-pas-%C3%A0-pas-des-fonctionnalit%C3%A9s)

[Bonnes pratiques et règles à respecter](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#bonnes-pratiques-et-r%C3%A8gles-%C3%A0-respecter)

## Présentation générale
SRYEM est un outil en ligne de commande permettant aux enseignants de :

* Rechercher et visualiser des questions dans la banque nationale
* Composer des examens au format GIFT
* Analyser la qualité et la composition des examens
* Simuler la passation d'un test
* Générer des fichiers VCard pour l'identification des enseignants

## Fonctionnalités principales
### 1. Recherche et visualisation de questions

* Accédez à la banque nationale de questions certifiées
* Recherchez par mots-clés ou catégories
* Prévisualisez les questions avant sélection

### 2. Création d'examens

* Sélectionnez et regroupez les questions choisies
* Génération automatique du fichier GIFT
* Vérification automatique des règles de conformité :

  * 15 à 20 questions par examen
  * Pas de questions en double



### 3. Profil d'examen

* Visualisez la répartition des types de questions :

  * Choix multiples
  * Vrai/Faux
  * Correspondance
  * Mot manquant
  * Numérique
  * Question ouverte


* Comparez avec le profil moyen de la banque nationale

### 4. Simulation de test

* Interface de test côté étudiant
* Passation de l'examen en conditions réelles
* Génération du bilan des réponses

### 5. Gestion des informations enseignant

* Création de fichier VCard (format RFC 6350/6868)
* Stockage sécurisé des informations de contact

## Comment démarrer

### 1 - Ouvrez un terminal
### 2 - Naviguez vers le dossier du projet :
     cd chemin/vers/SRYEM

### 3 - Lancez le programme :
     node main


## Guide pas à pas des fonctionnalités
### Rechercher une question

Dans le menu principal, sélectionnez "Rechercher questions"
Entrez vos critères de recherche
Utilisez les flèches pour naviguer dans les résultats
Appuyez sur Entrée pour sélectionner une question

### Créer un examen

* Sélectionnez "Nouveau examen"
* Recherchez et ajoutez des questions une par une
* Le système vérifiera automatiquement :

  * Le nombre total de questions (15-20)
  * L'absence de doublons


* Validez pour générer le fichier GIFT

### Analyser un examen

* Choisissez "Analyser examen"
* Sélectionnez le fichier GIFT à analyser
* Visualisez l'histogramme des types de questions
* Option : comparez avec les statistiques nationales

### Simuler un test

* Sélectionnez "Simulation test"
* Chargez le fichier d'examen
* Répondez aux questions
* Consultez le bilan final

## Bonnes pratiques et règles à respecter

### Composition des examens

* Minimum 15 questions
* Maximum 20 questions
* Pas de questions en double


### Format des questions

* Respectez la syntaxe GIFT
* Vérifiez la clarté des énoncés
* Testez les réponses avant validation


### Informations de contact

* Remplissez tous les champs obligatoires du VCard
* Mettez à jour vos coordonnées régulièrement



### En cas de problème ou de question, contactez le support technique du SRYEM.Test 