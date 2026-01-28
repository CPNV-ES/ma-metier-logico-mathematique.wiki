
# Documentation technique


## 1. Contexte et objectifs

Ce projet vise à concevoir et développer une application éducative de jeux logico-mathématiques destinée aux jeunes élèves. Elle sera utilisée principalement sur tablette et ordinateur, dans un cadre scolaire.
L’application permettra aux élèves de s’entraîner en autonomie grâce à des jeux interactifs. Elle proposera également aux enseignants un espace dédié pour gérer les comptes élèves et accéder aux activités et ressources pédagogiques.

### 1.1 Public cible et cadre d’utilisation

Notre application web sera utilisée par des enseignant-e-s et des élèves de 3h. Pour cela, il faut que notre application reste simple d'utilisation, sans trop de texte, très colorée et imagée.

### 1.2 Périmètre et fonctionnalités visées

Les élèves doivent pouvoir avoir accès à une session individuelle de manière simple, et ensuite pouvoir jouer à des jeux créer par les enseignants classés dans diverses catégories. Les enseignants doivent avoir accès à une session personnelle pour ajouter des classes, des élève, voir les statistiques sur la progression des élèves et pourvoir ajouter de nouveaux exercices.

### 1.3 Contraintes (matériel, école, données, etc.)

Le temps étant assez réduit, il nous faudra nous concentrer sur les pages individuelles des élèves, l'espace enseignant et la création d'exercices pour la catégorie Classification. Nous devrons bien commenter notre code pour qu'il puisse être repris par d'autre développeur ultérieurement.


## 2. Choix technologiques

### 2.1 Critères de sélection

Nous avons choisi d'utiliser Laravel.

### 2.2 Alternatives évaluées

Nous avions hésité à utiliser des dossiers contenant divers fichiers de code.

### 2.3 Justification des choix

Laravel offre de meilleurs possibilités de gestions pour une application web. Les fichiers sont gérés par le logiciel et il est aisé d'éviter la redondance et de simplifier le HTML. Le lien avec la base de données est également plus simple compte tenu qu'elle est directement intégrée et gérée par Laravel.


## 3. Gestion de projet

### 3.1 Rôles et responsabilités, Répartition des tâches

Coline prépare le prototype figma pour pouvoir présenter la maquette aux clientes. Elle s'occupe également du visuel du frontend.
Jean-Christophe s'occupe du MCD et MLD de notre base de données. Il rejoint Coline pour le visuel du frontend.
Julien gère l'équipe, les différents outils de gestion et met en place les environnements de travail. Il s'occupe également du backend et de l'insertion de la base de données sur Laravel.
Camille écrit la documentation et se charge également du backend.

### 3.3 Outils utilisés

#### 3.3.1 Microsoft Teams

Un canal Teams est utilisé pour faciliter la communication entre les membres du groupes et partager divers documents et ressources. Il permet aussi une communication plus simple avec le chef de projet Julien Savary.

#### 3.3.2 GitHub

Nous utilisons GitHub pour travailler sur notre code de manière collaborative et pouvoir gérer les versions.

#### 3.3.3 GitHub Projects

GitHub Projects est utilisé pour gérer les tâches, qui fait quoi et leur avancée. C'est Julien qui se charge majoritairement de la rédaction des issues et user stories.

### 3.4 Planification (jalons, sprints, livrables)

Les sprints ont été planifiés sur une base hebdomadaire. Les revues étaient réalisées en continu afin d’obtenir des retours réguliers et d’optimiser l’apprentissage de nouvelles technologies.


## 4. Développement

### 4.1 Architecture et organisation du code

Grâce à Laravel, nos fichiers sont organisés selon son système. Les pages qui contiennent le HTML et CSS sont dans le dossier views, les fichiers php qui gèrent les éléments précis du routing sont dans le dossier controller, le fichier qui liste les routes dans le dossier route, les validateurs de requêtes dans le dossier Request et les migrations dans le dossier DB. De cette façon, nous avons de nombreux fichiers contenant de fragment de code, arrangés selon leurs caractéristiques pour pouvoir les retrouver facilement.

### 4.2 Fonctionnalités réalisées

L'application permet de :
- S'inscrire et se connecter en tant qu'enseignant.
- Créer des classes, modifier les classes (le nom et le code), et les supprimer.
- Créer des élèves dans les classes, modifier les élèves (nom et prénom), et les supprimer.
- Voir les statistiques et la progression des élèves.
- Se connecter à une classe grâce au code de classe.
- Voir les profils des élèves (avec une image).
- Se connecter en tant qu'élève en cliquant sur son profil.
- Choisir une catégorie de jeu.
- Choisir le niveau selon le type de jeu.

### 4.4 Communication avec la cliente (besoins, retours, décisions)

Lors de notre projet, nous avons eut le cahier des charges des clientes, l'avons analysés, puis avons eut un rendez-vous avec elles. Nous avons longuement discutés et fait des propositions, puis nous avons commencé le travail. Nous avons transmis le lien de notre maquette Figma à nos clientes pour qu'elles puissent nous faire des retours de l'idée et design du site. Grâce à cela, nous avons pu adapter notre site en conséquence.


## 5. Clôture

### 5.1 Livrables et déploiement

Une release sera effectuée le jour du rendu du projet afin de disposer d’une version stable de l’application partiellement implémentée sur la branche main. Cette release correspondra à un tag Git, accompagné d’un changelog (fonctionnalités livrées, limites connues) et sera alignée avec l’état validé en recette.

### 5.2 Bilan (objectifs atteints, limites)

Nos objectifs sont pour la majorité atteint. Nous avons réussi à implémenter presque toutes les fonctionnalités de base, qui prennent en charge les erreurs. Le temps et l'organisation de la semaine nous ont grandement limité dans l'avancée du projet. Nous avons tout de même pu accomplir une bonne partie du travail et en sommes fiers.

### 5.3 Perspectives d’amélioration

Notre projet est encore un chantier à terminer. Il faut toujours s'occuper de la partie création d'exercice, exécution de l'exercice par un élève et permettre le tri des statistiques par catégorie, type et niveau.


## 6. Conclusion

Il aurait fallut plus de temps pour terminer complétement ce projet. Le plus gros problème est clairement la répartition du temps pour les différentes années. A cause de cela il est parfois difficile de travailler efficacement en équipe. Le projet nous a tout de même permis à tous d'apprendre de nouveaux langages, a travailler en groupe et a gérer un projet. Cela nous permet aussi de voir à quoi ressemble un site à faire pour des clients.

