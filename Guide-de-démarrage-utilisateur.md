# Guide de démarrage utilisateur - Application de gestion et création d'examens
Ce guide vous accompagnera dans l'utilisation du logiciel destiné au SRYEM (Sealand Republic Youth Education Ministry), conçu pour la gestion et la création d'examens au format GIFT.
## Table des matières

[Présentation générale](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#pr%C3%A9sentation-g%C3%A9n%C3%A9rale)

[Fonctionnalités principales](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#fonctionnalit%C3%A9s-principales)

[Comment démarrer](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#comment-d%C3%A9marrer)

[Guide pas à pas des fonctionnalités](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#guide-pas-%C3%A0-pas-des-fonctionnalit%C3%A9s)

[Bonnes pratiques et règles à respecter](https://github.com/ichoupinou/GL02_MetaDi/wiki/Guide-de-d%C3%A9marrage-utilisateur/_edit#bonnes-pratiques-et-r%C3%A8gles-%C3%A0-respecter)

## Présentation générale
Cet outil en ligne de commande permet aux enseignants de :

* Rechercher et visualiser des questions dans la banque nationale
* Composer des examens au format GIFT à partir de ces questions
* Analyser la composition des examens par la diversité des questions
* Simuler la passation d'un test
* Générer des fichiers VCard pour l'identification des enseignants

## Fonctionnalités principales
### 1. Recherche et visualisation de questions

* Accédez à l'ensemble des questions de la banque nationale
* Recherchez par mots-clés (dans les consignes ou les réponses possibles)
* Prévisualisez les questions correspondant à la recherche afin de les sélectionner

### 2. Création d'examens

* Sélectionnez et regroupez les questions choisies
* Génération du fichier GIFT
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


* Comparez avec un autre examen ou le profil moyen de la banque nationale

### 4. Simulation de test

* Interface de test qu'aurait un étudiant
* Passation de l'examen en conditions réelles
* Génération du bilan des réponses à la fin de l'examen

### 5. Gestion des informations enseignant

* Création de fichier VCard (format RFC 6350/6868)
* Stockage sécurisé des informations de contact

## Comment démarrer

### 1 - Ouvrez un terminal
### 2 - Naviguez vers le dossier du projet :
     cd chemin/vers/SRYEM

### 3 - Lancez le programme :
     node main.js


## Guide pas à pas des fonctionnalités
### Rechercher une question

* Dans le menu principal, sélectionnez "1. Rechercher une question" en entrant le chiffre "1"
* Entrez le mot clé de recherche
* Visualisez les questions qui répondent à la recherche

### Ajouter une question à l'examen en cours de création

* Dans le menu principal, sélectionnez "2. Ajouter une question à l'examen" en entrant le chiffre "2"
* Entrez l'ID de la question à rajouter et appuyez sur Entrée

### Créer un examen

* Sélectionnez "5. Créer un examen au format GIFT" en entrant le chiffre "5"
* Le système vérifiera automatiquement :

  * Le nombre total de questions (15-20)
  * L'absence de doublons


* Le fichier GIFT est généré

### Simuler un test

* Sélectionnez "6. Simuler un test"
* Sélectionnez le fichier GIFT dont on veut simuler le test
* Répondez aux questions
   * Entrez le numéro de la réponse lorsqu'il y a une réponse possible
   * Entrez l'ensemble des numéros des réponses lorsque plusieurs réponses sont possibles, sans espaces
* Consultez le bilan final


### Analyser un examen

* Choisissez "7. Visualisez le profil de l'examen"
* Sélectionnez le fichier GIFT à analyser parmi ceux proposés
* Visualisez l'histogramme des types de questions
* Optionnel : comparez avec les statistiques nationales ou les statistiques d'un autre fichier GIFT, qu'il faudra également sélectionner


## Bonnes pratiques et règles à respecter

### Composition des examens

* Minimum 15 questions
* Maximum 20 questions
* Pas de questions en double


### Informations de contact

* Remplissez tous les champs obligatoires du VCard
* Mettez à jour vos coordonnées régulièrement



### En cas de problème ou de question, contactez le support technique du SRYEM