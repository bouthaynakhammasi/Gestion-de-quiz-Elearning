# Gestion de Quiz & E-learning

Cette application est une plateforme de gestion d'E-learning et de Quiz développée avec le framework **Symfony**. Elle offre un espace complet pour l'apprentissage en ligne, avec la possibilité de gérer des cours, de passer des quiz, de suivre les résultats et de gérer un panier d'achats.

## 🚀 Fonctionnalités Principales

### 👤 Gestion des Utilisateurs
- Inscription et authentification sécurisée.
- Rôles et autorisations (Administrateurs, Apprenants/Étudiants).

### 📚 Gestion des Cours
- Création, modification et consultation des cours (Entité `Cours`).
- Organisation du contenu pédagogique pour un accès structuré par les apprenants.

### 📝 Gestion des Quiz
- **Quizz complets** : Création de quiz associés aux cours (`Quiz`).
- **Questions & Réponses** : Définition de questions à choix multiples ou autres avec leurs réponses précises (`Question`, `Answer`).
- **Évaluation et Suivi** : Enregistrement des réponses soumises par l'utilisateur (`UserAnswer`) et génération automatique des scores et résultats des quiz (`QuizResult`).

### 🛒 Boutique & Panier (E-commerce intégré)
- Interface de panier d'achat (`Panier`) pour l'acquisition de cours ou de services liés.

### 🔧 Architecture Back-Office / Front-Office
- **Front-Office (`src/Controller/Front`)** : Interface utilisateur conviviale pour l'exploration, l'apprentissage et le passage des quiz.
- **Back-Office Admin (`src/Controller/Admin`)** : Tableau de bord de gestion pour les administrateurs permettant de manipuler toutes les entités de l'application.

## 🛠 Prérequis Techniques

- **PHP** : version 8.0 ou supérieure.
- **Composer** : pour la gestion des dépendances PHP.
- **Symfony CLI** : (recommandé) pour le serveur local.
- **Base de données** : Serveur MySQL (ou MariaDB).

## ⚙️ Installation et Déploiement Local

1. **Accéder au dossier source du projet** :
   ```bash
   cd Gestion-de-quiz-Elearning-main
   ```

2. **Installer les dépendances du projet** :
   Si un fichier `php.bat` défectueux est présent à la racine, supprimez-le avant de lancer cette commande.
   ```bash
   composer install
   ```

3. **Configuration de la base de données** :
   Vérifiez que le fichier `.env` contient la bonne configuration pour votre serveur de base de données.
   Exemple par défaut :
   ```env
   DATABASE_URL="mysql://root:@127.0.0.1:3306/elearning"
   ```

4. **Créer la base de données et générer les tables** :
   ```bash
   php bin/console doctrine:database:create --if-not-exists
   php bin/console doctrine:migrations:migrate --no-interaction
   ```

5. **Lancer le serveur de développement** :
   Si Symfony CLI est installé :
   ```bash
   symfony server:start -d
   ```
   Sinon, avec PHP de base :
   ```bash
   php -S localhost:8000 -t public
   ```

6. **Accéder à l'application** :
   Ouvrez votre navigateur web et rendez-vous sur : [http://localhost:8000](http://localhost:8000)
